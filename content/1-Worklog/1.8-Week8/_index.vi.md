---
title: "Tuần 8 - Đóng gói ứng dụng với Containers (Docker & Amazon ECS)"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu lợi ích của công nghệ Container hóa so với máy ảo truyền thống.
* Thực hành viết Dockerfile, build Docker Image và đẩy lên Amazon Elastic Container Registry (ECR).
* Triển khai và quản lý ứng dụng container trên Amazon Elastic Container Service (ECS) sử dụng AWS Fargate.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu kiến trúc Docker: Image, Container, Dockerfile, multi-stage builds<br>- Đóng gói 1 ứng dụng web Flask/FastAPI thành Docker image tối ưu dung lượng | 02/11/2026 | 02/11/2026 | Docker Official Guide |
| 3   | - Tìm hiểu Amazon Elastic Container Registry (ECR)<br>- Tạo repository trên ECR, xác thực Docker client với AWS CLI và push image lên ECR | 03/11/2026 | 03/11/2026 | Amazon ECR User Guide |
| 4   | - Tìm hiểu kiến trúc Amazon ECS: Cluster, Task Definitions, Services, Launch Types (EC2 vs Fargate)<br>- Viết Task Definition khai báo CPU, Memory, Container Port và Environment Variables | 04/11/2026 | 04/11/2026 | Amazon ECS Developer Guide |
| 5   | - Khởi tạo ECS Cluster và triển khai ECS Service với AWS Fargate (Serverless container)<br>- Tích hợp ECS Service vào Application Load Balancer để tiếp nhận traffic bên ngoài | 05/11/2026 | 05/11/2026 | AWS Modern Apps Workshop |
| 6   | - Kiểm thử rolling update: Cập nhật phiên bản image mới trên ECR và kiểm tra cơ chế zero-downtime deployment của ECS<br>- Báo cáo tuần 8 | 06/11/2026 | 06/11/2026 | ECS Deployment Best Practices |

### Kết quả đạt được tuần 8:

* Làm chủ quy trình đóng gói và chuẩn hóa môi trường chạy ứng dụng với Docker.
* Quản lý an toàn kho ảnh chứa container trên dịch vụ bảo mật Amazon ECR.
* Triển khai ứng dụng container hóa thành công trên AWS Fargate mà không cần bận tâm quản lý OS hay phần cứng.
* Đạt được năng lực phát hành phiên bản mới không gián đoạn dịch vụ (Zero-Downtime Deployment).
