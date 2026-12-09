# Lab 09 — Kubernetes và microservices

Quy trình chạy gồm Nginx demo 3 replicas, API sinh viên 2 replicas và frontend Nginx 2 replicas. Trình duyệt gọi `/api/students` trên cùng origin. Nginx chuyển yêu cầu cho ClusterIP `api-svc:3000` bên trong cluster. Vì vậy trình duyệt dùng được NodePort mà không phải phân giải DNS nội bộ Kubernetes.

## Khởi động

Chuẩn bị Docker, Minikube và kubectl trên máy có ảo hóa hoạt động. Chạy mỗi lab nặng riêng trên laptop. Dùng profile và namespace riêng cho lab.

```powershell
minikube start -p devops-lab09 --driver=docker --cpus=2 --memory=2200
kubectl config current-context
kubectl --context devops-lab09 get nodes
kubectl --context devops-lab09 create namespace lab09
kubectl --context devops-lab09 -n lab09 apply -f deployment-nginx.yaml -f student-api.yaml -f student-frontend.yaml
kubectl --context devops-lab09 -n lab09 rollout status deployment/nginx-demo --timeout=120s
kubectl --context devops-lab09 -n lab09 rollout status deployment/student-api --timeout=120s
kubectl --context devops-lab09 -n lab09 rollout status deployment/student-frontend --timeout=120s
kubectl --context devops-lab09 -n lab09 get deployments,pods,services
minikube -p devops-lab09 -n lab09 service frontend-svc --url
```

Mở URL được lệnh cuối in ra và giữ terminal đang mở nếu Minikube tạo tunnel trên Windows. Trang hiển thị 3 sinh viên. Kiểm tra `/api/health` trên chính URL đó. API dùng ClusterIP `api-svc` để giao tiếp nội bộ. Dịch vụ `frontend-svc` dùng NodePort 30081 và `nginx-service` dùng NodePort 30080.

Để so sánh với LoadBalancer trong **profile Minikube local**, tạo một Service riêng cho Nginx demo. Giữ terminal chạy `minikube tunnel -p devops-lab09`, đọc `EXTERNAL-IP` và kiểm tra Nginx qua địa chỉ đó.

```powershell
kubectl --context devops-lab09 -n lab09 expose deployment nginx-demo --name nginx-lb --type LoadBalancer --port 80 --target-port http
kubectl --context devops-lab09 -n lab09 get service nginx-lb
```

## Kiểm chứng điều phối

Chạy các lệnh sau với context `devops-lab09` và namespace `lab09`.

1. **Self-healing.** Lấy danh sách Pods với selector `app=nginx-demo`. Xóa một Pod demo, rồi so tên và trạng thái để thấy Deployment đưa số lượng trở lại 3.
2. **Scale.** Chạy `kubectl --context devops-lab09 -n lab09 scale deployment/student-api --replicas=5`. Theo dõi đủ 5 Pods Ready rồi đổi về 2.
3. **Rolling update.** Chạy `kubectl --context devops-lab09 -n lab09 set env deployment/student-api APP_VERSION=v2`. Dùng `rollout status deployment/student-api` và gọi `/api/health` qua frontend để thấy phiên bản mới. Chiến lược tối đa thêm 1 Pod và giữ số Pod Ready trong lúc chuyển.
4. **Rollback.** Chạy `kubectl --context devops-lab09 -n lab09 rollout undo deployment/student-api`. Đối chiếu `rollout history`, `rollout status` và health trả về v1.
5. **Debug.** Dùng `kubectl --context devops-lab09 -n lab09 logs deployment/student-api` để đọc log, `describe deployment student-api` để xem sự kiện và `exec deployment/student-frontend -- wget -qO- http://api-svc:3000/api/health` để kiểm tra mạng nội bộ.

Khi cập nhật ConfigMap chứa nguồn, khởi động lại Deployment tương ứng để Pods nạp nội dung mới. Sau khi hoàn thành, dừng profile bằng `minikube stop -p devops-lab09`. Chỉ xóa profile khi đã lưu minh chứng và không cần tái sử dụng cluster.

## Ôn tập

```mermaid
flowchart LR
  Plan --> Code --> Build --> Test --> Deploy --> Operate --> Monitor --> Plan
```

| Bài | Công cụ | Vai trò |
| --- | --- | --- |
| 01 | GitHub Actions, Pages | Pipeline từ commit đến website tĩnh |
| 02 | VS Code, Git, Docker | Tự động hóa môi trường, áp dụng CALMS |
| 03 | Terraform, AWS | Khai báo và cấp phát hạ tầng |
| 04 | Ansible | Đồng bộ cấu hình trên nhiều host |
| 05 | Git, GitHub | Nhánh tính năng, Pull Request, phản hồi review |
| 06 | Postman, SonarQube | Kiểm thử API và chất lượng mã |
| 07 | Jenkins, Maven, Nexus | Build, kiểm thử và lưu artifact |
| 08 | Docker, Jenkins | Đóng gói và phát hành image |
| 09 | Kubernetes, Minikube | Điều phối, tự hồi phục và rollback |

1. Terraform quản lý vòng đời tài nguyên hạ tầng. Ansible cấu hình phần mềm và dịch vụ trên máy đã có.
2. CI tích hợp thay đổi bằng build và test thường xuyên. CD đưa bản đạt kiểm tra đến trạng thái có thể phát hành hoặc tự động triển khai.
3. SAST phân tích mã/cấu trúc tĩnh. DAST quan sát ứng dụng đang chạy từ giao diện bên ngoài.
4. Docker đóng gói và chạy container. Kubernetes điều phối nhiều bản sao, mạng dịch vụ, tự hồi phục và cập nhật.
5. Pipeline nối Plan, Code, Build, Test, Deploy, Operate và Monitor. Kết quả giám sát phản hồi lại việc lập kế hoạch.

ZIP theo đề chứa ba manifest, bảy ảnh minh chứng thật và file họ tên/MSSV. Ảnh Minikube và browser cần được lấy trong phiên chạy cluster.
