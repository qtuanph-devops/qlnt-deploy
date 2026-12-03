# QuanLyPhongTro Deploy

Repo deploy chỉ chứa:

```text
qlnt-deploy/
├── helm-charts/
│   ├── core/             # Spring Boot API
│   └── web/              # React + nginx
└── secrets/
    └── README.md         # danh sách biến cần khai báo trong Rancher
```

Không có ArgoCD, không có manifest hạ tầng, không có secret thật.

## Yêu cầu

- Cluster Kubernetes quản lý bằng Rancher.
- Đã cài ingress-nginx hoặc ingress controller tương đương.
- Đã tạo namespace, ví dụ `qlnt-stage`.
- Đã tạo Secret `qlnt-runtime-secrets` trong namespace đó.

## Cấu hình

Xem [secrets/README.md](secrets/README.md) để biết biến nào đưa vào Secret, biến
nào để ConfigMap/values, cách tạo database PostgreSQL, và checklist trước khi
cài chart.

## Cài chart

```bash
helm upgrade --install core ./helm-charts/core \
  -n qlnt-stage \
  --set image.tag=<environment-tag>
```

Use `staging-<12-char-sha>` for development or
`production-<12-char-sha>` for production.

Image mặc định:

```text
ghcr.io/qtuanph-devops/qlnt-core
ghcr.io/qtuanph-devops/qlnt-web
```

Nếu package GHCR để private, tạo image pull secret và khai báo:

```yaml
imagePullSecrets:
  - name: ghcr-pull-secret
```

## Kiểm tra chart

```bash
helm lint ./helm-charts/core
helm lint ./helm-charts/web
helm template core ./helm-charts/core -n qlnt-stage
helm template web ./helm-charts/web -n qlnt-stage
```

## Thêm service mới

```bash
cd helm-charts
helm create identity
```

Sau đó sửa `values.yaml`:

- `image.repository`
- `service.port`
- `containerPort`
- `envFromSecret` nếu service cần secret
- `env` cho cấu hình không phải secret
- `ingress` nếu service cần public

## Hạ tầng

PostgreSQL, Redis, ingress controller, monitoring không nằm trong repo này.
Chúng được quản lý trực tiếp trong Rancher hoặc một repo platform/infra riêng
khi cần mở rộng.

## Liên hệ với platform repo

- Branch `deploy/development` nhận tag image từ branch `staging` của
  `qlnt-platform`.
- Branch `deploy/production` nhận tag image được build riêng từ branch `main`
  của `qlnt-platform`.
- CI cập nhật `image.tag` cho service thay đổi qua PR tự động.
- Staging và production build/push image riêng, lần lượt dùng tag
  `staging-<12-char-sha>` và `production-<12-char-sha>`.
- Không dùng `latest` để deploy. Các tag `sha-<12-char-sha>` chỉ dành cho build
  CI-local của pull request và `dev`.
- Workflow dùng GitHub App cài trên `qlnt-deploy`, có quyền repository
  `Contents` và `Pull requests` read/write. Trong `qlnt-platform`, cấu hình
  `DEPLOY_APP_CLIENT_ID` dưới dạng repository variable và
  `DEPLOY_APP_PRIVATE_KEY` dưới dạng repository secret.
- Không commit credential vào `values.yaml`.
