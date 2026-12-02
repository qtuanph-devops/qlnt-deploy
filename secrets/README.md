# qlnt-runtime-secrets — runtime Secret reference

Các service của QuanLyPhongTro đọc credential và connection string từ một
Kubernetes Secret tên `qlnt-runtime-secrets` thông qua `envFrom.secretRef`.

Không commit credential thật vào repo này, không bake secret vào Helm chart.
Secret được tạo trong Rancher/Kubernetes, mỗi namespace một Secret:

```text
qlnt-stage
qlnt-prod
```

## Secret keys

| Key | Dùng bởi | Mô tả |
|---|---|---|
| `SPRING_DATASOURCE_USERNAME` | core, billing | MySQL username |
| `SPRING_DATASOURCE_PASSWORD` | core, billing | MySQL password |
| `SPRING_MAIL_USERNAME` | core, notification | Email gửi OTP/thông báo |
| `SPRING_MAIL_PASSWORD` | core, notification | Gmail app password hoặc SMTP password |
| `APP_JWT_SECRET` | core, identity | JWT signing secret, tối thiểu 32 bytes |
| `APP_ADMIN_PASSWORD` | core | Mật khẩu admin khởi tạo lần đầu |
| `SPRING_DATA_REDIS_PASSWORD` | core, identity | Redis password, nếu Redis bật auth |
| `SEPAY_WEBHOOK_SECRET` | billing | HMAC secret xác thực webhook SePay |
| `SEPAY_API_TOKEN` | billing | API token gọi SePay, nếu dùng |

## Config không phải secret

Các giá trị này nên nằm trong Helm `values.yaml`, ConfigMap hoặc biến môi trường
của Rancher, không đặt trong Secret:

| Key | Ví dụ | Ghi chú |
|---|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://mysql:3306/bluemoon_db?...` | Không chứa password |
| `SPRING_MAIL_HOST` | `smtp.gmail.com` | |
| `SPRING_MAIL_PORT` | `587` | |
| `APP_CORS_ALLOWED_ORIGINS` | `https://app.example.com` | |
| `APP_JWT_EXPIRATION` | `36000000` | milliseconds |
| `REACT_APP_API_BASE_URL` | `https://app.example.com` | Public build-time config của frontend |

`REACT_APP_*` là public, không phải secret.

## Tạo Secret trong Rancher

Trong Rancher:

```text
Cluster → Namespace qlnt-stage → Storage → Secrets → Create → Opaque
```

Tên Secret:

```text
qlnt-runtime-secrets
```

Thêm các key ở bảng trên. Hoặc dùng `kubectl`:

```bash
kubectl -n qlnt-stage create secret generic qlnt-runtime-secrets \
  --from-literal=SPRING_DATASOURCE_USERNAME='root' \
  --from-literal=SPRING_DATASOURCE_PASSWORD='change-me' \
  --from-literal=SPRING_MAIL_USERNAME='your-email@gmail.com' \
  --from-literal=SPRING_MAIL_PASSWORD='your-app-password' \
  --from-literal=APP_JWT_SECRET="$(openssl rand -base64 48)" \
  --from-literal=APP_ADMIN_PASSWORD='change-me'
```

Các key optional có thể thêm sau:

```bash
kubectl -n qlnt-stage create secret generic qlnt-runtime-secrets \
  --from-literal=SPRING_DATA_REDIS_PASSWORD='redis-password' \
  --from-literal=SEPAY_WEBHOOK_SECRET="$(openssl rand -hex 32)" \
  --from-literal=SEPAY_API_TOKEN='sepay-token'
```

Nếu Secret đã tồn tại, dùng `kubectl edit secret` hoặc xóa rồi tạo lại.

## Production

Không giữ credential dài hạn trong Secret tạo tay. Dùng một trong các cách:

1. **External Secrets Operator** — sync từ Vault/AWS Secrets Manager/GCP Secret Manager.
2. **Sealed Secrets** — mã hóa Secret và commit bản sealed.
3. **Vault Agent Injector** — inject secret vào file trong pod.

Chart vẫn đọc Secret tên `qlnt-runtime-secrets`, nên không cần sửa chart khi
đổi backend quản lý secret.

## Rotate secret

- `APP_JWT_SECRET`: đổi trong Rancher, rolling restart `core`/`identity`.
  Toàn bộ token cũ sẽ invalid.
- `SPRING_DATASOURCE_PASSWORD`: đổi password MySQL, cập nhật Secret, restart
  `core`/`billing`.
- `SPRING_MAIL_PASSWORD`: tạo app password mới, cập nhật Secret, restart service.
- `APP_ADMIN_PASSWORD`: chỉ dùng lần tạo admin đầu tiên. Nếu user admin đã tồn
  tại, đổi trong Secret không tự đổi password cũ.
