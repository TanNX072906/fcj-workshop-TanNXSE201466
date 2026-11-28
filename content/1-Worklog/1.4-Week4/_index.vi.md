---
title: "Tuần 4 - Giải pháp lưu trữ dữ liệu (Amazon S3, EBS, EFS)"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hiểu sâu về các dịch vụ lưu trữ chính của AWS: Object Storage (S3), Block Storage (EBS), File Storage (EFS).
* Thực hành cấu hình Amazon S3: Bucket Policies, Static Website Hosting, Lifecycle Rules, Versioning.
* Triển khai hệ thống file chia sẻ đồng thời cho nhiều EC2 instances với Amazon EFS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu các tầng lưu trữ Amazon S3 Storage Classes (Standard, Intelligent-Tiering, Glacier, Deep Archive)<br>- So sánh chi phí và SLA phục hồi dữ liệu | 05/10/2026 | 05/10/2026 | AWS S3 Documentation |
| 3   | - Thực hành tạo S3 Bucket, cấu hình Versioning và S3 Lifecycle Policy tự động chuyển tier sau 30 ngày<br>- Bật tính năng S3 Server-Side Encryption (SSE-S3 và SSE-KMS) | 06/10/2026 | 06/10/2026 | S3 Storage Optimization Guide |
| 4   | - Cấu hình Amazon S3 Static Website Hosting để deploy trang web tĩnh cá nhân<br>- Cấu hình S3 Bucket Policy cho phép public read access an toàn theo chuẩn mới của AWS | 07/10/2026 | 07/10/2026 | AWS Static Web Hosting Tutorial |
| 5   | - Tìm hiểu Amazon Elastic File System (EFS): Cấu trúc phân tán, Mount Targets theo Availability Zone<br>- Tạo EFS File System và gắn đồng thời lên 2 EC2 instances nằm ở 2 subnet khác nhau | 08/10/2026 | 08/10/2026 | Amazon EFS User Guide |
| 6   | - Thực hiện bài lab so sánh hiệu năng và kịch bản sử dụng giữa EBS vs EFS vs S3<br>- Viết bài nháp blog kỹ thuật về S3 Lifecycle Rules | 09/10/2026 | 09/10/2026 | AWS Cloud Journey Blog draft |

### Kết quả đạt được tuần 4:

* Làm chủ toàn diện dịch vụ lưu trữ đám mây đối tượng Amazon S3 và chiến lược tối ưu chi phí.
* Triển khai thành công Static Website Hosting trực tiếp trên S3.
* Cấu hình và kiểm thử thành công hệ thống chia sẻ file Amazon EFS Multi-AZ.
* Tích lũy tư duy lựa chọn giải pháp lưu trữ tối ưu theo từng bài toán thực tế của doanh nghiệp.
