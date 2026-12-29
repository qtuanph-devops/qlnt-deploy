# Cấu hình runtime trên Kubernetes

Tài liệu này liệt kê toàn bộ biến cần tạo trong Kubernetes **Secret** và **ConfigMap / Helm values** khi triển khai 7 Go microservices + `web` lên Kubernetes/Rancher.

## 1. Secrets cần tạo trong namespace (ví dụ `qlnt-stage`)

### 1.1. `qlnt-shared-secrets` (dùng chung giữa các microservice)

| Key | Service sử dụng | Mô tả |
|---|---|---|
| `APP_JWT_SECRET` | `identity`, `property`, `billing`, `notification`, `bff`, `reporting` | Base64 key >= 32 bytes (giống nhau ở cả 6 service). |
| `APP_ADMIN_PASSWORD` | *(không còn bắt buộc)* | `identity` không còn tự tạo user `admin` lúc khởi động; tài khoản admin được tạo thủ công qua SQL (`qlnt-docs/database/05-seed-sample-data.sql`). |
| `REDIS_URL` | `identity` | `redis://:<password>@<redis-host>:6379/0` |
| `IDENTITY_INTERNAL_TOKEN` | `identity`, `bff`, `notification`, `reporting` | Token nội bộ `X-Internal-Token` gọi `identity`. |
| `PROPERTY_INTERNAL_TOKEN` | `property`, `bff`, `billing`, `notification`, `reporting` | Token nội bộ gọi `property`. |
| `BILLING_INTERNAL_TOKEN` | `billing`, `bff`, `notification`, `reporting` | Token nội bộ gọi `billing`. |
| `NOTIFICATION_INTERNAL_TOKEN` | `notification` | Token nội bộ bảo vệ `/internal/v1/notifications`. |
| `SMTP_USERNAME` *(tùy chọn)* | `identity` | Tài khoản SMTP gửi OTP email. |
| `SMTP_PASSWORD` *(tùy chọn)* | `identity` | App password SMTP. |

### 1.2. 4 Database Secrets riêng (mỗi DB service 1 Secret)

| Secret | Service | Key & giá trị mẫu |
|---|---|---|
| `qlnt-identity-db-secret` | `identity` | `DATABASE_URL=postgres://qlnt_identity:<PASS>@<PG_HOST>:5432/qlnt_identity?sslmode=require` |
| `qlnt-property-db-secret` | `property` | `DATABASE_URL=postgres://qlnt_property:<PASS>@<PG_HOST>:5432/qlnt_property?sslmode=require` |
| `qlnt-billing-db-secret` | `billing` | `DATABASE_URL=postgres://qlnt_billing:<PASS>@<PG_HOST>:5432/qlnt_billing?sslmode=require` |
| `qlnt-notification-db-secret` | `notification` | `DATABASE_URL=postgres://qlnt_notification:<PASS>@<PG_HOST>:5432/qlnt_notification?sslmode=require` |

> `gateway`, `bff`, `reporting`, `web` **không dùng database**. Nhớ chạy thủ công SQL tạo bảng trong `qlnt-docs/database/` trước khi cài chart.

## 2. ConfigMap / Helm `values.yaml` (`env:`)

Mỗi chart đã khai báo sẵn `env:` mặc định trỏ DNS K8s nội bộ (`http://identity:8082`, `http://property:8080`, `http://billing:8081`, `http://notification:8084`, `http://bff:8085`, `http://reporting:8083`). Nếu muốn quản lý tập trung qua 1 ConfigMap `qlnt-shared-config`, đặt `envFromConfigMap: qlnt-shared-config` trong `values.yaml`. Chi tiết toàn bộ biến xem thêm tại `qlnt-docs/configuration-security.md`.
