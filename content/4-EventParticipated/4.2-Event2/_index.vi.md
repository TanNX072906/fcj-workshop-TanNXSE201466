---
title: "Event 2 - AWS Cloud Day and AI"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: AWS Cloud Day and AI

### 1. Thông tin chung

> 📌 **Link sự kiện:** [AWS Cloud Day and AI](https://apj.awsevents.com/sites/aws-cloud-day-hanoi-watch-party-attendee?fbclid=IwY2xjawUgRspwZG9mBWV4dG4DYWVtAjEwAGJyaWQRMUt1MUFxcmx6cXNOUHBGd0hzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEedmVYdvMJNehvIQH3b6k1LV6y4UXIOKYAn5tOVINq-l9Vai7Kzp94tK-VdYk_aem_zbS9DcNowWQZlB42xmk5Xw)<br>
> 📅 **Thời gian:** Thứ ba, ngày 29/09/2026  
> 📍 **Địa điểm:** Văn phòng AWS Việt Nam — Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh  
> 🙋 **Vai trò:** Người tham dự  

### Toàn cảnh sự kiện

AWS Cloud Day and AI kết nối tư duy thiết kế kiến trúc toàn cầu từ Amazon với những bài toán vận hành thực tế của các doanh nghiệp công nghệ và tài chính hàng đầu tại Việt Nam. Xuyên suốt 1 phiên Keynote đặc biệt và 39 phiên chuyên sâu, sự kiện tập trung trả lời một câu hỏi lớn: Làm thế nào để xây dựng hệ thống AI đáng tin cậy, kiểm soát được chi phí và sẵn sàng cho môi trường Production?

---
![Ảnh không gian sự kiện](../../../static/images/4-EventParticipation/event2/IMG_20260929_090444.jpg)


## 2. Gương mặt tiêu biểu

| Nhóm diễn giả | Đại diện nổi bật | Điểm nhấn chia sẻ |
| :--- | :--- | :--- |
| **Amazon (Keynote)** | **Dr. Werner Vogels** – CTO & VP, Amazon | Tư duy thiết kế hệ thống chịu lỗi và hình mẫu *Renaissance Developer*. |
| **Chuyên gia AWS** | Đội ngũ Solutions Architects, Specialist SA & Professional Services | Kiến trúc Agentic AI, Bedrock AgentCore, bảo mật IAM/STS và tối ưu chi phí. |
| **Doanh nghiệp tiên phong** | **VPBank, TCBS, VIB, Techcom Life, TechX, Katalon, GoTymeX...** | Bài toán thực chiến: Lakehouse 600 TB, AI-DLC, GitOps và vận hành sự cố. |

---

## 3. Ba trụ cột chiến lược (Core Takeaways)

### Trụ cột 1: Tư duy Hệ thống & Kiến trúc Bền vững
Thông điệp mở màn từ **Dr. Werner Vogels** nhấn mạnh việc thiết kế hệ thống xuất phát từ thực tế vận hành thay vì chạy theo xu hướng:
- **Chọn công nghệ từ hành vi truy cập:** Không có một cơ sở dữ liệu nào giải quyết được mọi bài toán. Việc chọn data store phải dựa vào *access pattern*, độ nhất quán và quy mô.
- **Đo lường bằng Tail Latency (P99.9):** Giá trị trung bình thường che giấu trải nghiệm tệ của người dùng. Hệ thống cần cô lập vùng lỗi và kiểm chứng khả năng phục hồi thực tế qua các buổi diễn tập **GameDay**.


### Trụ cột 2: Hiện đại hóa Nền tảng Dữ liệu cho Kỷ nguyên AI
Dữ liệu sạch và có quản trị là nền móng bắt buộc trước khi triển khai AI Agent:
- **Hợp nhất quy mô lớn (VPBank):** Chuyển dịch hơn **600 TB** dữ liệu lên **Amazon Redshift** kết hợp kiến trúc Lakehouse, giúp chia sẻ dữ liệu đa phòng ban mà vẫn giữ chặt hiệu năng và quản trị (*governance*).
- **Chuẩn hóa dữ liệu đầu vào:** Ứng dụng **Amazon S3**, **Apache Iceberg** và open catalog để bảo chứng độ tươi mới, nguồn gốc (*lineage*) và phân quyền dữ liệu.


### Trụ cột 3: Agentic AI, Vận hành có Kiểm soát & Vai trò Kỹ sư
Đưa AI vào Production đòi hỏi sự cân bằng giữa tự động hóa, bảo mật và trách nhiệm của con người:
- **AI-native SDLC (TCBS & Katalon):** Ứng dụng **Kiro** và quy trình **AI-DLC** xuyên suốt vòng đời phát triển giúp rút ngắn **26%** thời gian phát triển, đi kèm kiểm chứng chất lượng độc lập.
- **Kiến trúc & Điều phối Agent:** Kết hợp **Strands / LangGraph**, **Bedrock AgentCore** và giao thức **MCP** để quản lý state, memory và gọi công cụ; luôn cân nhắc đánh đổi giữa độ phức tạp và độ trễ.
- **Bảo mật, GitOps & Chi phí:** Loại bỏ static key bằng **IAM / STS** (*Least Privilege*), triển khai hạ tầng qua **GitOps (EKS, Argo CD / FluxCD)** và giám sát hệ thống GenAI bằng ngưỡng giới hạn chi phí (*model routing*, *kill switch*).
- **Renaissance Developer:** AI hỗ trợ viết code nhanh hơn, nhưng kỹ sư vẫn là người nắm giữ quyền làm chủ (*ownership*), hiểu bài toán nghiệp vụ và chịu trách nhiệm cuối cùng trên Production.



---

## 4. Đúc kết cá nhân

1. **Bắt đầu từ bài toán, không bắt đầu từ công nghệ:** Luôn phân tích kỹ mẫu truy vấn, yêu cầu độ trễ (P99) và chi phí trước khi chốt dịch vụ lưu trữ hay mô hình AI.
2. **Hướng tới Production Readiness:** Một dự án chỉ thực sự hoàn thiện khi có đủ Observability (log/metric), phương án rollback nhanh và kịch bản xử lý sự cố.
3. **Làm chủ công cụ AI và giữ ranh giới kiểm soát:** Tận dụng AI để tăng tốc lập trình nhưng luôn tự kiểm chứng logic, bảo mật (IAM/Security Group) và giữ bước phê duyệt của con người cho mọi tác động lên hệ thống thật.
---

### Một số ảnh khi tham gia sự kiện
![Ảnh chụp bản thân cùng thẻ tham dự](../../../static/images/4-EventParticipation/event2/IMG_20260929_084659.jpg)