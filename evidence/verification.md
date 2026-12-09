# Kết quả kiểm tra thực tế

Kiểm thử local trong lượt triển khai ngày 09/12/2026.

| Kiểm tra | Kết quả thực tế |
|---|---|
| Schema Kubernetes | `kubeconform v0.7.0 -strict -summary -kubernetes-version 1.32.0` trên cả ba manifest xác nhận 8 resource hợp lệ, 0 không hợp lệ, 0 lỗi, 0 bỏ qua |
| Liên kết Service | Đọc bằng PyYAML và kiểm tra selector cùng targetPort của các Service khớp Deployment |
| API Node.js | Health v1 trả 200, danh sách trả 200 với 3 bản ghi và đường dẫn thiếu trả 404 |
| HTTP qua Nginx 1.28.3 | Trích HTML, server config và API từ ConfigMap. Đổi đường dẫn tĩnh và địa chỉ/cổng sang loopback trong bản sao tạm để chạy Nginx Windows. `nginx -t` thành công. Trang `/` trả 200 với HTML, `/api/students` qua proxy trả 200 và 3 bản ghi UTF-8, `/api/health` trả 200 với v2, và `/api/missing` trả 404 |

## Minikube trên GitHub Actions

[Lượt chạy 48345837699](https://github.com/Hieeeeeeee/DevOps-Lab09/actions/runs/48345837699) tại commit `d6ba81c` thành công. Runner dùng Minikube 1.37.0 với driver Docker và Kubernetes 1.32.0.

| Tiêu chí | Kết quả thực tế |
|---|---|
| Cluster và workload | Node hoạt động. Cả ba Deployment rollout thành công |
| NodePort và microservices | NodePort 30080 phục vụ trang Nginx. NodePort 30081 phục vụ HTML và chuyển tiếp được đến API ClusterIP. API qua frontend trả đúng ba bản ghi |
| Self-healing | Đã xóa một Pod của `nginx-demo`. Xác minh tên Pod thay thế và đủ ba replica ở trạng thái Ready |
| Scale, update, rollback | API mở rộng từ 2 lên 5 replica Ready rồi về 2. Rolling update và rollback cho kết quả health v1 → v2 → v1 |
| Debug và dọn dẹp | Các lệnh `logs`, `describe`, `exec` chạy thành công. Profile Minikube của lượt chạy đã được xóa |
| Ôn tập | README có sơ đồ pipeline, bảng công cụ và câu trả lời theo đề |

## LoadBalancer và giao diện trình duyệt

[Lượt chạy bổ sung 48348699182](https://github.com/Hieeeeeeee/DevOps-Lab09/actions/runs/48348699182) tại commit `e834d7e` thành công trên runner Ubuntu tiêu chuẩn.

| Kiểm tra | Kết quả thực tế |
|---|---|
| Chrome headless | Google Chrome `158.0.8127.88` mở frontend qua NodePort và render đúng ba dòng `SV001`, `SV002`, `SV003` cùng tên và lớp. Script xác nhận nội dung trong `tbody#students` sau khi JavaScript tải API |
| LoadBalancer | Service `nginx-lb` nhận ingress `10.106.112.247` qua `minikube tunnel`. Runner gọi ingress tại cổng 8080 và nhận trang Nginx |
| Dọn tài nguyên | Workflow đã xóa profile Minikube `devops-lab09-extra` |

Log của lượt chạy chứa các dòng DOM đã render và kết quả truy cập LoadBalancer.
