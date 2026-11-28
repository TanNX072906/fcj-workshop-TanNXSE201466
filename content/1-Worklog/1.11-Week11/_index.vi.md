---
title: "Tuần 11 - Xây dựng ứng dụng GenAI & Kiến trúc RAG (Retrieval-Augmented Generation)"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hiểu bản chất của hiện tượng ảo giác (Hallucination) của LLMs và giải pháp khắc phục bằng kiến trúc RAG.
* Tìm hiểu cách thức hoạt động của Vector Embeddings và Vector Database (Amazon OpenSearch Serverless).
* Cấu hình Amazon Bedrock Knowledge Bases để xây dựng hệ thống hỏi đáp dữ liệu tài liệu nội bộ.
* Hoàn thiện bản nháp đề xuất (Proposal) và nội dung các bài thực hành cho Workshop.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Nghiên cứu kiến trúc RAG: Chunking, Embedding Model (Amazon Titan Embeddings), Vector Search, Prompt Augmentation<br>- So sánh Fine-tuning vs RAG | 23/11/2026 | 23/11/2026 | AWS RAG Architectural Pattern |
| 3   | - Chuẩn bị bộ tài liệu PDF hướng dẫn quy trình nội bộ của doanh nghiệp và upload lên Amazon S3<br>- Khởi tạo Amazon Bedrock Knowledge Base liên kết với S3 Bucket và tự động tạo vector index trên Amazon OpenSearch Serverless | 24/11/2026 | 24/11/2026 | Bedrock Knowledge Bases Guide |
| 4   | - Thực hiện đồng bộ dữ liệu (Sync Data Source) và kiểm tra khả năng trích xuất trích dẫn (Citations) trực tiếp trên Bedrock Console<br>- Viết script Python truy vấn `RetrieveAndGenerate` API | 25/11/2026 | 25/11/2026 | Bedrock Knowledge Bases SDK |
| 5   | - Thiết kế giao diện web chat đơn giản (sử dụng Streamlit / React) kết nối backend Serverless xử lý câu hỏi người dùng<br>- Đánh giá độ chính xác của câu trả lời dựa trên tài liệu | 26/11/2026 | 26/11/2026 | Fullstack GenAI Tutorial |
| 6   | - Biên soạn đề cương chi tiết cho bài Workshop: Mục tiêu, Kiến trúc, Các bước thực hành, Dọn dẹp tài nguyên<br>- Gửi bản nháp Workshop cho Mentor review | 27/11/2026 | 27/11/2026 | FCAJ Workshop Draft Review |

### Kết quả đạt được tuần 11:

* Hiểu thấu đáo và triển khai thành công mô hình RAG hiện đại nhất trên nền tảng AWS.
* Tự động hóa toàn bộ luồng xử lý từ tài liệu thô trong S3 đến cơ sở dữ liệu vector hóa.
* Xây dựng thành công ứng dụng chatbot trả lời chính xác dựa trên dữ liệu riêng của tổ chức có trích dẫn nguồn.
* Hoàn thiện khung bài Workshop chất lượng cao sẵn sàng cho buổi thuyết trình tổng kết.
