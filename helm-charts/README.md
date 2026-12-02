# Helm charts

| Chart | Mô tả | Port |
|---|---|---|
| `core` | Spring Boot API hiện tại | 9090 |
| `web` | React + nginx | 80 → 8080 |
| `sample-service` | Chart mẫu do `helm create` sinh ra | 80 |

## Quy ước

- Tên chart trùng tên service.
- Image mặc định nằm ở `ghcr.io/qtuanph-devops/qlnt-<service>`.
- Secret runtime dùng chung tên `qlnt-runtime-secrets`.
- Không đặt password/token trong `values.yaml`.
- Ingress mặc định tắt; bật khi đã có ingress controller và domain.

## Tạo chart mới

```bash
helm create identity
```

Sửa tối thiểu:

```yaml
image:
  repository: ghcr.io/qtuanph-devops/qlnt-identity

service:
  port: 8080

containerPort: 8080

envFromSecret: qlnt-runtime-secrets
```

Sau đó:

```bash
helm lint identity
helm template identity ./identity -n qlnt-stage
```
