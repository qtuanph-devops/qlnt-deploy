# Cấu hình runtime trên Kubernetes

Tài liệu này liệt kê mọi biến môi trường cần khai báo khi deploy
QuanLyPhongTro lên Kubernetes/Rancher, và khai báo chúng ở đâu.

Ba nhóm, không trộn lẫn:

| Nhóm | Nơi khai báo | Commit vào repo? |
|---|---|---|
| Bí mật (password, token, signing key) | Kubernetes Secret `qlnt-runtime-secrets` | Không |
| Cấu hình không bí mật | Helm `values.yaml` (`env:`) hoặc ConfigMap | Có |
| Build-time public của frontend | Biến build CI (`REACT_APP_*`) | Không cần, mặc định rỗng |

Nguyên tắc: biến nào lộ ra cũng không sao thì để ConfigMap/values; biến nào lộ
là mất an toàn thì để Secret. `REACT_APP_*` **không bao giờ** là secret vì CRA
nhúng thẳng giá trị vào file JS mà trình duyệt tải về.

## 1. Secret `qlnt-runtime-secrets`

Chart `core` nạp toàn bộ key của Secret này vào container qua
`envFrom.secretRef`. Tạo một Secret cho mỗi namespace (`qlnt-stage`,
`qlnt-prod`). Không commit giá trị thật.

### Bắt buộc

| Key | Dùng bởi | Mô tả |
|---|---|---|
| `APP_JWT_SECRET` | core | Khóa ký JWT, Base64; sau decode tối thiểu 32 bytes (HS256). Không có fallback: thiếu là pod không start. |
| `APP_ADMIN_PASSWORD` | core | Mật khẩu admin tạo lần đầu. Không có fallback: thiếu là pod không start. Đổi sau đó không đổi password đã tạo. |
| `SPRING_DATASOURCE_USERNAME` | core | User PostgreSQL (role riêng, không dùng `postgres`). |
| `SPRING_DATASOURCE_PASSWORD` | core | Password của role đó. |

### Cần khi dùng email OTP

| Key | Dùng bởi | Mô tả |
|---|---|---|
| `SPRING_MAIL_USERNAME` | core | Tài khoản SMTP. |
| `SPRING_MAIL_PASSWORD` | core | App password / SMTP password. |

Thiếu hai key này app vẫn start nhưng gửi OTP/thông báo sẽ lỗi.

### Chưa dùng — chỉ thêm khi bật tính năng

| Key | Trạng thái |
|---|---|
| `SPRING_DATA_REDIS_PASSWORD` | Cấu hình Redis trong `application.properties` đang comment; dependency có nhưng chưa bật. |
| `SEPAY_WEBHOOK_SECRET` | Code SePay đang comment; chưa có config class. |
| `SEPAY_API_TOKEN` | Như trên. |

Đừng thêm các key này "cho đủ": hiện chưa có code đọc chúng, thêm vào chỉ tăng
bề mặt rò rỉ.

### Tạo Secret

Tạo một lần với đủ key bắt buộc:

```bash
kubectl -n qlnt-stage create secret generic qlnt-runtime-secrets \
  --from-literal=APP_JWT_SECRET="$(openssl rand -base64 48)" \
  --from-literal=APP_ADMIN_PASSWORD='<mat-khau-manh>' \
  --from-literal=SPRING_DATASOURCE_USERNAME='<postgres-user>' \
  --from-literal=SPRING_DATASOURCE_PASSWORD='<postgres-password>' \
  --from-literal=SPRING_MAIL_USERNAME='<email>' \
  --from-literal=SPRING_MAIL_PASSWORD='<app-password>'
```

Thêm/sửa một key mà không tạo lại toàn bộ Secret:

```bash
kubectl -n qlnt-stage create secret generic qlnt-runtime-secrets \
  --from-literal=SEPAY_API_TOKEN='...' \
  --dry-run=client -o yaml | kubectl apply -f -
```

Sau khi đổi Secret phải restart deployment để pod nhận giá trị mới:

```bash
kubectl -n qlnt-stage rollout restart deployment/core
```

## 2. ConfigMap / Helm values (không bí mật)

Chart `core` hỗ trợ cấu hình không bí mật qua `env:` hoặc `envFromConfigMap`.
Khi đặt `envFromConfigMap`, chart nạp ConfigMap đó và bỏ qua `env:` để các giá
trị ví dụ trong Helm không ghi đè cấu hình của cluster.

| Key | Giá trị mặc định | Ghi chú |
|---|---|---|
| `SPRING_DATASOURCE_URL` | Tùy hạ tầng | Dùng Service DNS nếu PostgreSQL ở trong cluster; với DB bên ngoài, dùng host truy cập được từ Pod và bật SSL theo cấu hình DB. |
| `APP_CORS_ALLOWED_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` | Danh sách origin, cách nhau dấu phẩy. Set domain thật khi deploy. |
| `SPRING_MAIL_HOST` | `smtp.gmail.com` | |
| `SPRING_MAIL_PORT` | `587` | |
| `APP_JWT_EXPIRATION` | `36000000` | Milliseconds (10 giờ). |
| `SERVER_PORT` | `9090` | Chỉ override nếu đổi `containerPort`/Service. |

Các biến đã có default trong `application.properties` nên không bắt buộc khai
báo; chỉ khai báo khi muốn đổi giá trị. Riêng `SPRING_DATASOURCE_URL` và
`APP_CORS_ALLOWED_ORIGINS` nên set rõ theo từng môi trường.

Với ConfigMap `qlnt-core-config`, đặt `envFromConfigMap: qlnt-core-config` trong
Helm values. ConfigMap cần chứa URL JDBC và CORS origin của domain web.

Core công khai riêng các endpoint Actuator `/actuator/health/liveness` và
`/actuator/health/readiness` (chỉ trả trạng thái, không trả chi tiết). Chart
dùng chúng cho Kubernetes probes; ALB health check cũng cần trỏ tới endpoint
readiness.

### Tạo database PostgreSQL

`bluemoon_db` trong JDBC URL là tên **database**, không phải schema. Tạo một lần
bằng user admin:

```sql
CREATE ROLE qlnt LOGIN PASSWORD '<password>';
CREATE DATABASE bluemoon_db OWNER qlnt ENCODING 'UTF8' TEMPLATE template0;
```

Schema mặc định là `public`, không cần tạo. Hibernate `ddl-auto=update` tạo bảng
khi core start; `ApartmentConfig` và `AdminUserInitializer` seed dữ liệu mẫu khi
bảng rỗng. App không tự tạo database, nên bước `CREATE DATABASE` là bắt buộc.

## 3. Frontend (web)

Web là file tĩnh do nginx phục vụ. Container **không đọc** biến runtime, nên
chart `web` để `env: {}` và **không cần Secret**.

| Biến | Giá trị | Ghi chú |
|---|---|---|
| `REACT_APP_API_BASE_URL` | rỗng | CRA nhúng lúc build. Rỗng = gọi `/api` cùng origin, một image dùng được cho mọi domain. |

Nếu API nằm ở origin khác, set URL tuyệt đối lúc build. Đây là public config:
ai mở web cũng đọc được trong bundle, nên tuyệt đối không đặt secret ở đây.

## 4. Checklist trước khi `helm install`

- [ ] Namespace tồn tại và đã chọn đúng trong Argo CD Application.
- [ ] Secret `qlnt-runtime-secrets` có đủ 4 key bắt buộc (+ mail nếu dùng OTP).
- [ ] ConfigMap/Helm values đặt đúng `SPRING_DATASOURCE_URL` theo vị trí DB.
- [ ] `APP_CORS_ALLOWED_ORIGINS` là domain thật của web.
- [ ] Ingress bật và trỏ đúng host; `/` → web, `/api` → core.
- [ ] Image GHCR pull được (public, hoặc có `imagePullSecrets`).
- [ ] `image.tag` là tag môi trường (`staging-...` / `production-...`), không dùng `latest`.

## 5. Production

Không giữ credential dài hạn trong Secret tạo tay. Dùng một trong các cách:

1. **External Secrets Operator** — sync từ Vault/AWS Secrets Manager/GCP Secret Manager.
2. **Sealed Secrets** — mã hóa Secret và commit bản sealed.
3. **Vault Agent Injector** — inject secret vào file trong pod.

Chart vẫn đọc Secret tên `qlnt-runtime-secrets`, nên không cần sửa chart khi
đổi backend quản lý secret.

## 6. Rotate secret

- `APP_JWT_SECRET`: đổi trong Rancher, rolling restart `core`. Toàn bộ token cũ
  sẽ invalid.
- `SPRING_DATASOURCE_PASSWORD`: đổi password PostgreSQL, cập nhật Secret, restart
  `core`.
- `SPRING_MAIL_PASSWORD`: tạo app password mới, cập nhật Secret, restart `core`.
- `APP_ADMIN_PASSWORD`: chỉ dùng lần tạo admin đầu tiên. Nếu user admin đã tồn
  tại, đổi trong Secret không tự đổi password cũ.
