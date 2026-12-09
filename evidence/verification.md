# Kết quả kiểm tra thực tế

Kiểm thử local trong lượt triển khai ngày 09/12/2026.

| Kiểm tra | Kết quả thực tế |
|---|---|
| Schema Kubernetes | `kubeconform v0.7.0 -strict -summary -kubernetes-version 1.32.0` trên cả ba manifest xác nhận 8 resource hợp lệ, 0 không hợp lệ, 0 lỗi, 0 bỏ qua |
| Liên kết Service | Đọc bằng PyYAML và kiểm tra selector cùng targetPort của các Service khớp Deployment |
| API Node.js | Health v1 trả 200, danh sách trả 200 với 3 bản ghi và đường dẫn thiếu trả 404 |
| HTTP qua Nginx 1.28.3 | Trích HTML, server config và API từ ConfigMap. Đổi đường dẫn tĩnh và địa chỉ/cổng sang loopback trong bản sao tạm để chạy Nginx Windows. `nginx -t` thành công. Trang `/` trả 200 với HTML, `/api/students` qua proxy trả 200 và 3 bản ghi UTF-8, `/api/health` trả 200 với v2, và `/api/missing` trả 404 |

Các kết quả local xác minh HTTP qua reverse proxy. Phần NodePort, readiness của Pod, self-healing, scale, rolling update và rollback còn cần Minikube.
