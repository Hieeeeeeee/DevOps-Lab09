# Kết quả kiểm tra thực tế

Kiểm thử local trong lượt triển khai ngày 09/12/2026.

PyYAML đọc đủ 8 resources, selector và targetPort của Service khớp Deployment. Node API loopback trả health 200 (v1), danh sách 200 với 3 bản ghi và 404 cho đường dẫn thiếu. Script frontend parse được và dùng cùng origin với Nginx proxy. Chưa chạy Minikube.
