---
title: "Tuần 5 - Quản trị cơ sở dữ liệu trên AWS (RDS & DynamoDB)"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu rõ sự khác biệt giữa Relational Database (SQL) và NoSQL Database trên môi trường Cloud.
* Triển khai cơ sở dữ liệu quan hệ Amazon RDS (PostgreSQL/MySQL) với mô hình High Availability Multi-AZ.
* Làm quen với cơ sở dữ liệu phi quan hệ tốc độ cao Amazon DynamoDB, thiết kế Primary Key & GSI.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Nghiên cứu kiến trúc Amazon RDS: DB Subnet Groups, Parameter Groups, Option Groups<br>- Phân tích cơ chế sao lưu tự động (Automated Backups) và DB Snapshots | 12/10/2026 | 12/10/2026 | Amazon RDS Documentation |
| 3   | - Tạo DB Subnet Group bao gồm 2 Private Subnets ở 2 AZs khác nhau<br>- Khởi tạo RDS MySQL Multi-AZ instance; cấu hình Security Group chỉ cho phép kết nối từ EC2 Web Tier | 13/10/2026 | 13/10/2026 | AWS RDS Lab Guide |
| 4   | - Thực hành kiểm thử cơ chế tự động Failover của RDS Multi-AZ khi instance chính gặp sự cố<br>- Tìm hiểu và tạo Read Replica để giảm tải các truy vấn đọc dữ liệu | 14/10/2026 | 14/10/2026 | RDS High Availability Guide |
| 5   | - Tìm hiểu kiến trúc DynamoDB: Tables, Items, Attributes, Partition Key (PK) & Sort Key (SK)<br>- Thực hành tạo bảng DynamoDB lưu trữ danh mục sản phẩm, cấu hình Global Secondary Index (GSI) | 15/10/2026 | 15/10/2026 | DynamoDB Developer Guide |
| 6   | - Viết script Python (sử dụng thư viện Boto3) thực hiện CRUD (Create, Read, Update, Delete) trên DynamoDB<br>- Review tiến độ tuần 5 cùng mentor | 16/10/2026 | 16/10/2026 | Boto3 DynamoDB Documentation |

### Kết quả đạt được tuần 5:

* Thiết lập thành công cơ sở dữ liệu quan hệ RDS chuẩn bảo mật đặt trong Private Subnet.
* Trải nghiệm và kiểm chứng cơ chế phục hồi thảm họa tự động (Auto-failover) của RDS Multi-AZ.
* Nắm vững nguyên lý NoSQL DynamoDB và xây dựng bảng dữ liệu tối ưu hóa chi phí với On-Demand Capacity.
* Viết thành công script Python Boto3 tương tác dữ liệu đám mây mượt mà.
