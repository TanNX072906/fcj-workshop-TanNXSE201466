---
title: "Tuần 9 - Serverless container với dịch vụ ECS, ECR"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Nắm vững kiến thức về các dịch vụ chạy container 
* Hiểu cách ECS khởi tạo Backend với Container 

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Cài đặt docker, tạo repositories trên ECR để lưu trữ docker image| 09/11/2026 | 09/11/2026 |- https://000016.awsfcaj.com<br> - https://000016.awsfcaj.com |
| 3   | - Tạo ECS Cluster và thiết lập task chạy Image lưu trữ trong ECR | 10/11/2026 | 10/11/2026 | - https://000016.awsfcaj.com<br> - https://000015.awsfcaj.com |
| 4   | - Thực hiện triển khai ECS ECR trên dự án thật của nhóm | 11/11/2026 | 12/11/2026 |  |
| 5   | - Tạo workflow trên github action để tự compose BE và build FE  và đẩy lên thông qua Access Key từ User (thử nghiệm) | 11/11/2026 | 12/11/2026 |  |
| 6   | - Triển khai deploy CICD bằng Github OIDC, bằng IAM Identity Provider, Role | 13/11/2026 | 13/11/2026 |  |
| 7   | - Tham dự sự kiện CLoud Mastery | 14/11/2026 | 14/11/2026 |  |

### Kết quả đạt được tuần 9:

* Thiết lập thành công deploy workflow lên ECS Fargate bằng image được lưu trữ trên ECR
* Nắm rõ được quy trình deploy bằng container trên AWS