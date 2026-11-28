---
title: "Tuần 3 - Thiết kế mạng đám mây với Amazon VPC"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến trúc mạng cơ bản trong AWS: Amazon Virtual Private Cloud (VPC), Subnets, CIDR block.
* Hiểu và thực hành cấu hình Internet Gateway, Route Tables, NAT Gateway cho môi trường Multi-AZ.
* Phân biệt và áp dụng tường lửa ảo Security Groups (Stateful) và Network ACLs (Stateless).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu khái niệm CIDR block, trong môi trường Cloud<br>- Lập kế hoạch phân bổ IP cho 1 VPC tiêu chuẩn (10.0.0.0/16) gồm 2 Public Subnet và 2 Private Subnet trên 2 AZs | 28/09/2026 | 28/09/2026 | https://000003.awsfcaj.com |
| 3   | - Thực hành tạo Custom VPC bằng AWS Console<br>- Tạo Internet Gateway (IGW) và gắn vào VPC; cấu hình Public Route Table định tuyến ra IGW (0.0.0.0/0) | 29/09/2026 | 29/09/2026 | https://000003.awsfcaj.com |
| 4   | - Khởi tạo NAT Gateway đặt tại Public Subnet<br>- Cấu hình Private Route Table trỏ traffic Internet ra NAT Gateway giúp máy chủ Private Subnet cập nhật phần mềm an toàn | 30/09/2026 | 30/09/2026 | VPC Routing Guide |
| 5   | - Thực hành kiểm thử: Đặt 1 Bastion Host tại Public Subnet và 1 Web Server nội bộ tại Private Subnet<br>- Cấu hình SSH forwarding và kiểm tra kết nối từ ngoài internet vào máy chủ nội bộ an toàn | 01/10/2026 | 01/10/2026 | AWS Security Bastion Patterns |
| 6   | - Tìm hiểu VPC Flow Logs và VPC Endpoints (Gateway vs Interface Endpoints)<br>- Viết tài liệu sơ đồ mạng tuần 3 và chia sẻ cùng nhóm | 02/10/2026 | 02/10/2026 | AWS Well-Architected Framework |

### Kết quả đạt được tuần 3:

* Thiết kế và triển khai hoàn chỉnh một mô hình Multi-AZ Custom VPC chuẩn AWS Well-Architected.
* Vận hành thành thạo cơ chế định tuyến qua Internet Gateway và NAT Gateway.
* Làm chủ quy trình truy cập máy chủ an toàn qua Bastion Host / Jump Host mà không cần mở IP Public.
* Hiểu rõ vai trò của VPC Flow Logs trong giám sát lưu lượng mạng đám mây.
