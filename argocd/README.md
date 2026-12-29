# Argo CD ApplicationSet (GitOps)

Thư mục này chứa file bootstrap duy nhất [applicationset.yaml](applicationset.yaml) dùng **Git Directory Generator** quét tự động `helm-charts/*` trên nhánh `deploy/development`.

## Cách hoạt động
- Tự sinh & quản lý đủ 8 `Application`: `qlnt-bff`, `qlnt-billing`, `qlnt-gateway`, `qlnt-identity`, `qlnt-notification`, `qlnt-property`, `qlnt-reporting`, `qlnt-web`.
- Bật sẵn `syncPolicy.automated` (`prune: true`, `selfHeal: true`), `CreateNamespace=false` và retry tự động.
- Đặt `preserveResourcesOnDeletion: true` để tránh xóa nhầm Deployment/Service đang chạy khi xóa `ApplicationSet`.
- Khi thêm/xóa service trong `helm-charts/*` hoặc chỉnh `syncPolicy`, chỉ cần PR/merge vào `qlnt-deploy` — không cần `kubectl apply` rời từng app nữa.

## Chuyển đổi không downtime (chạy 1 lần duy nhất trên EC2 bastion)

1. Kiểm tra quyền tạo `ApplicationSet` trong namespace `qtuanph-ns` (`apps-in-any-namespace`):
   ```bash
   kubectl auth can-i create applicationsets.argoproj.io -n qtuanph-ns
   ```
   *(Nếu trả `no`, đổi `metadata.namespace` và `template.metadata.namespace` sang `argocd` hoặc dùng mô hình App-of-Apps.)*

2. Gỡ 8 `Application` cũ **nhưng giữ nguyên toàn bộ Pods/Services đang chạy** (`--cascade=orphan`):
   ```bash
   kubectl delete application -n qtuanph-ns \
     qlnt-bff qlnt-billing qlnt-gateway qlnt-identity \
     qlnt-notification qlnt-property qlnt-reporting qlnt-web \
     --cascade=orphan
   ```

3. Apply duy nhất file `ApplicationSet` (kéo trực tiếp từ nhánh `deploy/development`):
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/qtuanph-devops/qlnt-deploy/deploy/development/argocd/applicationset.yaml
   ```

Sau bước 3, Argo CD sẽ nhận quản lý lại toàn bộ 8 app **Synced & Healthy** mà không làm gián đoạn dịch vụ.
