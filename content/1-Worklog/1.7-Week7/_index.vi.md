---
title: "Tuần 7 - Điện toán không máy chủ & Kiến trúc hướng sự kiện (Serverless)"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Nắm vững triết lý Serverless Computing: Không quản lý hạ tầng, tự động mở rộng, Pay-per-use.
* Thực hành viết và triển khai AWS Lambda functions bằng Python runtime.
* Tích hợp Amazon API Gateway, AWS Lambda và DynamoDB để tạo hệ thống RESTful API hoàn chỉnh.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu kiến trúc Serverless trên AWS: Lambda execution environment, cold start, concurrency, timeout, memory allocation<br>- So sánh chi phí giữa EC2 vs Serverless | 26/10/2026 | 26/10/2026 | AWS Lambda Documentation |
| 3   | - Tạo Lambda Function đầu tiên bằng Python<br>- Thiết lập IAM Execution Role cấp quyền ghi log vào CloudWatch Logs và truy cập DynamoDB | 27/10/2026 | 27/10/2026 | AWS Serverless Workshop |
| 4   | - Tìm hiểu Amazon API Gateway: HTTP API vs REST API, Methods, Resources, CORS configuration<br>- Tạo API Gateway làm entrypoint gọi vào Lambda Function | 28/10/2026 | 28/10/2026 | Amazon API Gateway Guide |
| 5   | - Xây dựng bộ REST API hoàn chỉnh cho bài toán Quản lý công việc (CRUD Todos) với API Gateway + Lambda + DynamoDB<br>- Kiểm thử API bằng Postman và kiểm tra CORS | 29/10/2026 | 29/10/2026 | Serverless CRUD Tutorial |
| 6   | - Tìm hiểu kiến trúc Event-Driven: Amazon SNS (Publish/Subscribe), Amazon SQS (Message Queuing)<br>- Cấu hình SQS làm trigger kích hoạt Lambda xử lý bất đồng bộ<br>- Báo cáo tuần 7 | 30/10/2026 | 30/10/2026 | AWS Event-Driven Guide |

### Kết quả đạt được tuần 7:

* Làm chủ quy trình phát triển và kiểm thử ứng dụng Serverless bằng AWS Lambda.
* Triển khai thành công hệ thống Serverless REST API đầy đủ tính năng CRUD không cần quản lý máy chủ.
* Hiểu sâu về kiến trúc khớp nối lỏng (Loosely Coupled Architecture) với hàng đợi SQS và SNS.
* Giảm thiểu 100% chi phí máy chủ nhàn rỗi nhờ mô hình tính phí theo lượt gọi.
