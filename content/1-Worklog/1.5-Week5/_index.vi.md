---
title: "Tuần 5 - Quản trị cơ sở dữ liệu trên AWS (RDS with PostgreSQL)"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Triển khai cơ sở dữ liệu quan hệ Amazon RDS (PostgreSQL/MySQL) với mô hình High Availability Multi-AZ.
* Học tập các service cần thiết cho dự án

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Nghiên cứu kiến trúc Amazon RDS: DB Subnet Groups<br> - Phân tích cơ chế sao lưu tự động (Automated Backups) và DB Snapshots | 12/10/2026 | 12/10/2026 | [000005 - Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com) |
| 3   | - Tạo DB Subnet Group bao gồm 2 Private Subnets ở 2 AZs khác nhau<br>- Khởi tạo RDS MySQL Single để thử nghiệm; cấu hình Security Group chỉ cho phép kết nối từ EC2 | 13/10/2026 | 13/10/2026 | [000005](https://000005.awsfcaj.com) |
| 4   | - Thử nghiệm các cơ chế kết nối tới database<br> + Kết nối thông qua EC2 service nội bộ của AWS<br> + Mở Public acces cho DB, cho phép public access từ sg | 14/10/2026 | 14/10/2026 | [000005](https://000005.awsfcaj.com) |
| 5   | - Chạy database mới dùng PostgreSQL và clean up các resouce liên quan tới lab | 15/10/2026 | 15/10/2026 | [000005](https://000005.awsfcaj.com) |
| 6   | - Làm Specification cho dự án, làm script khởi tạo database,| 16/10/2026 | 21/10/2026 |  |

### Kết quả đạt được tuần 5:

* Thiết lập thành công cơ sở dữ liệu quan hệ RDS chuẩn bảo mật đặt trong Private Subnet.
* Biết được cách truy cập vào RDS và nhận biết rõ nguy cơ từ việc thiết lập SG không chuẩn
