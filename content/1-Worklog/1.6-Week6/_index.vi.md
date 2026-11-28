---
title: "Tuần 6 - Kiến trúc độ sẵn sàng cao & Tự động mở rộng (ELB & ASG)"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nắm vững nguyên lý xây dựng hệ thống chịu lỗi (Fault-tolerant) và độ sẵn sàng cao (High Availability).
* Cấu hình Application Load Balancer (ALB) phân phối tải traffic người dùng.
* Thiết lập Auto Scaling Group (ASG) tự động co giãn số lượng máy chủ theo tải CPU thực tế.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu nguyên lý Elastic Load Balancing: So sánh ALB (Layer 7), NLB (Layer 4), CLB<br>- Phân tích cơ chế Health Check, Target Group, Routing Rules dựa trên URL path / host header | 19/10/2026 | 19/10/2026 | AWS ELB Documentation |
| 3   | - Tạo Application Load Balancer đặt tại 2 Public Subnet<br>- Tạo Target Group liên kết với 2 EC2 Web instances và kiểm tra tính năng cân bằng tải round-robin | 20/10/2026 | 20/10/2026 | AWS Scaling Workshop |
| 4   | - Tìm hiểu Auto Scaling Groups (ASG) và Launch Templates<br>- Tạo Launch Template chứa script User Data tự động cài đặt web server khi máy chủ mới khởi động | 21/10/2026 | 21/10/2026 | EC2 Auto Scaling Guide |
| 5   | - Tạo Auto Scaling Group với quy mô Min=2, Desired=2, Max=5 gắn vào Target Group của ALB<br>- Cấu hình Target Tracking Scaling Policy dựa trên chỉ số Average CPU Utilization (ngưỡng 50%) | 22/10/2026 | 22/10/2026 | AWS Performance Optimization |
| 6   | - Thực hành kiểm thử tải (Stress test bằng công cụ `stress` trên Linux)<br>- Quan sát ASG tự động launch thêm instance mới khi CPU tăng vọt và tự động terminate khi tải giảm<br>- Viết báo cáo tuần 6 | 23/10/2026 | 23/10/2026 | FCAJ Lab Report Week 6 |

### Kết quả đạt được tuần 6:

* Hiểu sâu sắc kiến trúc High Availability và Zero Single Point of Failure (SPOF).
* Cấu hình thành thạo Application Load Balancer với kiểm tra sức khỏe hệ thống liên tục.
* Thiết lập thành công quy trình tự động mở rộng (Auto Scaling) đối phó linh hoạt với biến động lưu lượng.
* Tối ưu hóa chi phí vận hành máy chủ nhờ chỉ trả tiền cho số lượng instance thực sự cần thiết.
