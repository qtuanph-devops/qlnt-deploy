# Helm charts

| Chart | Mô tả | Image mặc định | Port | Probes |
|---|---|---|---|---|
| `gateway` | Go/Gin API gateway | `ghcr.io/qtuanph-devops/qlnt-gateway` | `9090` | `/healthz`, `/readyz` |
| `bff` | Go/Gin BFF aggregation | `ghcr.io/qtuanph-devops/qlnt-bff` | `8085` | `/healthz`, `/readyz` |
| `identity` | Go/Gin auth, OTP & users | `ghcr.io/qtuanph-devops/qlnt-identity` | `8082` | `/healthz`, `/readyz` |
| `property` | Go/Gin apartments & occupancy | `ghcr.io/qtuanph-devops/qlnt-property` | `8080` | `/healthz`, `/readyz` |
| `billing` | Go/Gin bills, fee-units & payments | `ghcr.io/qtuanph-devops/qlnt-billing` | `8081` | `/healthz`, `/readyz` |
| `notification` | Go/Gin notifications & outbox consumer | `ghcr.io/qtuanph-devops/qlnt-notification` | `8084` | `/healthz`, `/readyz` |
| `reporting` | Go/Gin reports & XLSX export | `ghcr.io/qtuanph-devops/qlnt-reporting` | `8083` | `/healthz`, `/readyz` |
| `web` | React + nginx unprivileged | `ghcr.io/qtuanph-devops/qlnt-web` | `80 -> 8080` | `/` |

## Quy ước

- Tên chart & release trùng tên service (`identity`, `property`, `billing`, `notification`, `bff`, `reporting`, `gateway`, `web`).
- Không đặt password/token/DSN có mật khẩu trong `values.yaml`.
- Mỗi `values.yaml` hỗ trợ `envFromSecrets` (list), `envFromSecret` (string), `envFromConfigMap` (string) và fallback `env:`.
- Ingress mặc định tắt (`ingress.enabled: false`); chỉ bật cho `web` (`/`) và `gateway` (`/api`, `/admin`).
