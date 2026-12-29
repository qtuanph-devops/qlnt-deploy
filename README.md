# QuanLyPhongTro Deploy

Repo deploy chỉ chứa:

```text
qlnt-deploy/
├── argocd/
│   ├── applicationset.yaml # ApplicationSet quét helm-charts/* cho Argo CD
│   └── README.md           # hướng dẫn chuyển đổi zero-downtime
├── helm-charts/
│   ├── gateway/          # Go API gateway (9090)
│   ├── bff/              # Go BFF aggregation (8085)
│   ├── identity/         # Go auth & identity (8082)
│   ├── property/         # Go property & occupancy (8080)
│   ├── billing/          # Go billing & payments (8081)
│   ├── notification/     # Go notification & outbox consumer (8084)
│   ├── reporting/        # Go reporting & XLSX export (8083)
│   └── web/              # React + nginx (80 -> 8080)
└── secrets/
    └── README.md         # danh sách Secret và ConfigMap cần khai báo trong Rancher
```

Không có manifest hạ tầng, không có secret thật.

## Yêu cầu

- Cluster Kubernetes quản lý bằng Rancher.
- Đã cài ingress-nginx hoặc ingress controller tương đương.
- Đã tạo namespace, ví dụ `qlnt-stage`.
- Đã tạo PostgreSQL 17 (4 DB riêng + chạy SQL thủ công từ `qlnt-docs/database/`) và Redis 7 (dùng cho cả 7 Go service: bắt buộc ở `identity`, fail-open ở 6 service còn lại).
- Đã tạo các Secret (`qlnt-shared-secrets` + 4 DB secrets) theo [secrets/README.md](secrets/README.md).
- Nếu triển khai qua Argo CD, xem [argocd/README.md](argocd/README.md) để áp dụng `ApplicationSet` (chỉ cần chạy `kubectl apply` 1 lần duy nhất).

## Cài đặt chart

Dùng tên release trùng tên chart để DNS nội bộ khớp mặc định (`http://identity:8082`, `http://property:8080`, `http://billing:8081`, ...):

```bash
for svc in identity property billing notification bff reporting gateway web; do
  helm upgrade --install "$svc" "./helm-charts/$svc" -n qlnt-stage
done
```

## Kiểm tra chart

```bash
for svc in gateway bff identity property billing notification reporting web; do
  helm lint "./helm-charts/$svc"
  helm template "$svc" "./helm-charts/$svc" -n qlnt-stage > /dev/null
done
```

## Liên hệ với `qlnt-platform`

- Branch `deploy/development` nhận tag image `staging-<12-char-sha>` từ branch `staging` của `qlnt-platform`.
- Branch `deploy/production` nhận tag image `production-<12-char-sha>` từ branch `main` của `qlnt-platform`.
- CI tự động cập nhật `image.tag` cho từng chart bị thay đổi trong `helm-charts/<service>/values.yaml` qua PR tự động.
