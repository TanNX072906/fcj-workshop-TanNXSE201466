---
title: "Tuần 9 - Tự động hóa hạ tầng (IaC) & Quy trình CI/CD"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hiểu tầm quan trọng của Infrastructure as Code (IaC) trong chuẩn hóa và tự động hóa đám mây.
* Làm quen và thực hành định nghĩa hạ tầng bằng AWS CloudFormation hoặc Terraform.
* Xây dựng quy trình CI/CD tự động hóa kiểm thử và triển khai mã nguồn với GitHub Actions / AWS CodePipeline.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tìm hiểu nguyên lý IaC: Khả năng lặp lại, kiểm soát phiên bản, loại bỏ lỗi thủ công<br>- Học cú pháp AWS CloudFormation template (YAML): Parameters, Resources, Outputs | 09/11/2026 | 09/11/2026 | AWS CloudFormation Guide |
| 3   | - Viết CloudFormation template tự động hóa khởi tạo toàn bộ hạ tầng VPC, Subnets, EC2 Web Server<br>- Thực hiện deploy stack qua AWS Management Console và AWS CLI | 10/11/2026 | 10/11/2026 | CloudFormation Hands-on Labs |
| 4   | - Tìm hiểu quy trình DevOps CI/CD: Continuous Integration, Continuous Delivery/Deployment<br>- Khảo sát bộ dịch vụ AWS Developer Tools: CodeCommit, CodeBuild, CodeDeploy, CodePipeline | 11/11/2026 | 11/11/2026 | AWS DevOps Whitepapers |
| 5   | - Tạo GitHub Actions workflow tự động chạy Unit Test mỗi khi có pull request / push code<br>- Tự động build Docker Image và cập nhật ECS Service thông qua AWS Credentials an toàn (OIDC) | 12/11/2026 | 12/11/2026 | GitHub Actions AWS Integration |
| 6   | - Kiểm thử toàn trình: Chỉnh sửa mã nguồn ứng dụng trên máy cá nhân, push lên Git, theo dõi pipeline chạy tự động và website tự cập nhật phiên bản mới<br>- Báo cáo tuần 9 | 13/11/2026 | 13/11/2026 | FCAJ Lab Report Week 9 |

### Kết quả đạt được tuần 9:

* Chuyển dịch thành công từ cấu hình hạ tầng thủ công (ClickOps) sang quản lý bằng mã nguồn (IaC).
* Nắm vững kỹ năng xây dựng CloudFormation templates khởi tạo hạ tầng chỉ trong vài phút.
* Thiết lập thành công quy trình tự động hóa CI/CD hiện đại từ Git repository đến môi trường production.
* Nâng cao đáng kể tốc độ phát hành và độ tin cậy của phần mềm.
