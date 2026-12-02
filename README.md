# QuanLyPhongTro Deploy

Repo deploy chỉ chứa:

```text
qlnt-deploy/
├── helm-charts/
│   ├── core/             # Spring Boot API
│   ├── web/              # React + nginx
│   └── sample-service/   # chart mẫu để tạo service mới
└── secrets/
    └── README.md         # danh sách biến cần khai báo trong Rancher
```

Không có ArgoCD, không có manifest hạ tầng, không có secret thật.

## Yêu cầu

- Cluster Kubernetes quản lý bằng Rancher.
- Đã cài ingress-nginx hoặc ingress controller tương đương.
- Đã tạo namespace, ví dụ `qlnt-stage`.
- Đã tạo Secret `qlnt-runtime-secrets` trong namespace đó.

## Cài chart

```bash
helm upgrade --install core ./helm-charts/core \
  -n qlnt-stage \
  --set image.tag=sha-<commit>

helm upgrade --install web ./helm-charts/web \
  -n qlnt-stage \
  --set image.tag=sha-<commit>
```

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

MySQL, Redis, ingress controller, monitoring không nằm trong repo này.
Chúng được quản lý trực tiếp trong Rancher hoặc một repo platform/infra riêng
khi cần mở rộng.

## Liên hệ với platform repo

- Branch `deploy/development` nhận tag image từ branch `staging` của
  `qlnt-platform`.
- Branch `deploy/production` nhận tag image từ branch `main`.
- CI cập nhật `image.tag` cho cả chart `core` và `web` qua PR tự động.
- Các tag được pin theo commit: `sha-<commit>`, không dùng `latest` để deploy.
- Workflow ghi cross-repository cần secret `DEPLOY_REPO_TOKEN` được lưu trong
  repo `qlnt-platform`, với quyền `Contents` và `Pull requests` read/write
  chỉ trên repo này.
- Không commit credential vào `values.yaml`.
