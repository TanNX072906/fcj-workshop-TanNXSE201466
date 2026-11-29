---
title: "Event 3 - Cloud Mastery"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event 3: Cloud Mastery – Đưa AI Agent từ thử nghiệm lên môi trường Production

Nếu trước đây các buổi chia sẻ về AI thường dừng lại ở việc viết prompt hay dựng chatbot demo nhanh, thì **Cloud Mastery** lại mang đến một góc nhìn hoàn toàn khác: thực tế hơn, khắt khe hơn và đậm chất kỹ thuật hệ thống. Trọn vẹn một ngày làm việc tại tòa nhà Bitexco đã giúp mình tháo gỡ câu hỏi lớn nhất khi làm việc với AI hiện nay: *Làm thế nào để một hệ thống AI Agent thực sự vận hành ổn định, an toàn và có thể kiểm soát được ở quy mô doanh nghiệp?*

> **Thông tin sự kiện**
> - **Tên sự kiện:** Cloud Mastery
> - **Thời gian tổ chức:** 09:00 – 12h, Thứ Tư, ngày 14/10/2026
> - **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
> - **Vai trò:** Người tham dự
> - **Diễn giả:** Phúc Khang, Lâm Anh, Khương Huỳnh, Bảo Nguyên, Khang Dương

---

## Mô tả nội dung và các hoạt động chính

Chương trình diễn ra liên tục trong 8 tiếng với cấu trúc đi từ nền tảng hạ tầng, bảo mật, quản lý dữ liệu ngữ cảnh cho đến tầng điều phối ứng dụng. Thay vì rời rạc từng công cụ, các diễn giả đã xâu chuỗi 4 chuyên đề thành một kiến trúc hoàn chỉnh xoay quanh **Amazon Bedrock AgentCore** và framework **Strands**:

### 1. Giải phẫu hạ tầng vận hành với Amazon Bedrock AgentCore
Hoạt động mở đầu tập trung bóc tách bài toán hạ tầng — phần thường bị bỏ qua khi làm POC nhưng lại là nút thắt lớn nhất khi lên production. **Amazon Bedrock AgentCore** được giới thiệu như một bộ dịch vụ nền tảng giúp lập trình viên không phải tự xây dựng hạ tầng từ con số 0, bao gồm 5 mảnh ghép tách bạch:

* **AgentCore Runtime:** Cung cấp môi trường thực thi serverless với cơ chế cô lập hoàn toàn theo từng phiên làm việc (*session isolation*) dựa trên microVM. Điểm ấn tượng là Runtime hỗ trợ các tác vụ chạy dài (có thể kéo dài nhiều giờ), tự động mở rộng theo tải (*auto-scale*) và cho phép các Agent giao tiếp trực tiếp với nhau theo chuẩn đa tác tử (*Agent-to-Agent / A2A*).
* **AgentCore Gateway:** Đóng vai trò lớp trung gian chuẩn hóa. Mọi tài nguyên sẵn có của doanh nghiệp như REST API, **AWS Lambda**, đặc tả **OpenAPI/Smithy** hay các **MCP servers** đều được chuyển đổi thành các công cụ (*tools*) thống nhất để Agent dễ dàng gọi tới. Ngoài ra, Gateway còn đảm nhiệm việc kiểm soát truy cập tập trung và định tuyến/dự phòng (*routing & fallback*) giữa nhiều mô hình AI khác nhau.
* **AgentCore Memory:** Giải quyết triệt để bài toán lưu trữ trạng thái mà không đòi hỏi lập trình viên tự dựng và vận hành cơ sở dữ liệu riêng. Dịch vụ này quản lý song song cả **bộ nhớ ngắn hạn** (ngữ cảnh hội thoại trong phiên hiện tại) và **bộ nhớ dài hạn** (tự động trích xuất, tóm tắt tri thức, sở thích và thông tin người dùng xuyên suốt nhiều phiên).
* **AgentCore Identity:** Chịu trách nhiệm quản lý danh tính, xác thực thông qua **JWT/OAuth** và cấp quyền ủy thác (*delegation*) theo nguyên tắc đặc quyền tối thiểu (*Least Privilege*) mỗi khi Agent thay mặt người dùng tương tác với tài nguyên AWS hoặc dịch vụ bên thứ ba.
* **AgentCore Observability:** Mang lại khả năng "nhìn xuyên thấu" hộp đen của AI Agent bằng cách thu thập đầy đủ trace, log và metric ở từng bước suy luận (độ trễ mô hình, lịch sử gọi tool, chi phí token, trạng thái lỗi). Toàn bộ dữ liệu này tích hợp mượt mà với hệ sinh thái chuẩn như **OpenTelemetry**, **Amazon CloudWatch** và **AWS X-Ray**.

### 2. Thiết kế phân quyền chặt chẽ tại tầng Gateway (Authorization in Bedrock AgentCore Gateway)
Phiên chia sẻ thứ hai đi sâu vào rủi ro bảo mật khi trao quyền gọi tool cho AI. Khi một Agent có khả năng kết nối tới hàng loạt API hoặc MCP Server, chỉ cần một lỗ hổng phân quyền nhỏ cũng có thể dẫn đến rò rỉ dữ liệu hoặc thực thi sai thao tác.

Diễn giả đã phân tích rõ mô hình phòng thủ hai lớp ngay tại Gateway:
* **Inbound Auth (Xác thực đầu vào):** Xác minh danh tính và quyền hạn của người dùng gửi yêu cầu thông qua **JWT/OAuth** ngay trước khi yêu cầu đi vào hệ thống.
* **Outbound Auth (Ủy quyền đầu ra):** Phối hợp trực tiếp với **AgentCore Identity** để đảm bảo khi Agent gọi xuống các tool hoặc dịch vụ đích, nó chỉ được phép thực thi đúng công cụ và truy cập đúng phạm vi dữ liệu mà người dùng hiện tại có thẩm quyền — tuyệt đối không dùng chung một quyền quản trị (admin role) cho mọi phiên làm việc.

### 3. Nghệ thuật xây dựng ngữ cảnh (Building Context for Agents)
Một thực tế được nhấn mạnh trong sự kiện: *Agent thông minh hay không phụ thuộc rất lớn vào chất lượng ngữ cảnh (Context) được nạp vào, chứ không chỉ ở kích thước mô hình.*

Hoạt động này hướng dẫn cách thiết kế luồng tổng hợp ngữ cảnh từ 3 nguồn:
1. Lịch sử hội thoại tức thời của phiên hiện tại.
2. Tri thức dài hạn đã được chắt lọc từ **AgentCore Memory**.
3. Dữ liệu chuyên ngành truy xuất ngoài thông qua **Knowledge Bases**.

Trọng tâm của phần này là kỹ thuật tinh gọn context: loại bỏ thông tin nhiễu để tránh làm loãng khả năng suy luận của LLM, đồng thời giữ độ trễ phản hồi ở mức thấp và kiểm soát chặt chẽ chi phí token khi vận hành ở lưu lượng lớn.

### 4. Điều phối Agent có kiểm soát với Strands (Controlled Agent Orchestration)
Chuyên đề cuối cùng giới thiệu **Strands** — framework giúp chuyển đổi AI Agent từ trạng thái "tự do phán đoán" sang trạng thái "vận hành có kỷ luật". Thay vì phó mặc toàn bộ vòng lặp suy luận – gọi công cụ cho LLM, lập trình viên sử dụng Strands để:
* Định nghĩa luồng điều phối (*orchestration*) rõ ràng và nhất quán.
* Cài đặt các điều kiện ràng buộc trước khi cho phép kích hoạt tool.
* Xây dựng cơ chế bắt và xử lý ngoại lệ (*exception handling*) khi tool lỗi hoặc trả về dữ liệu bất thường.
* Lồng ghép điểm kiểm duyệt của con người (*Human-in-the-Loop*) tại các bước nhạy cảm để đảm bảo hành vi của Agent luôn nằm trong vùng dự đoán được.

---

## Kết quả và giá trị đạt được

Tham gia trọn vẹn sự kiện **Cloud Mastery** là một dấu mốc quan trọng trong kỳ thực tập, mang lại nhiều giá trị thiết thực cả về chiều sâu kỹ thuật lẫn kỹ năng làm việc:

### 1. Thay đổi tư duy kiến trúc & Bài học cốt lõi
* **Tư duy tách lớp giống Microservices:** Trước sự kiện, bản thân thường tiếp cận AI Agent thuần túy ở tầng code ứng dụng (viết prompt, định nghĩa hàm tool cục bộ). Sau khi tìm hiểu **Bedrock AgentCore**, để chạy thực tế, logic suy luận phải được tách bạch hoàn toàn khỏi hạ tầng: phiên chạy cô lập (*Runtime*), lớp chuẩn hóa công cụ (*Gateway*), quản lý trạng thái (*Memory*) và giám sát (*Observability*).
* **Không bao giờ dùng Prompt để làm bảo mật:** Bài học đắt giá nhất từ phiên *Authorization* là lời nhắc (prompt) chỉ mang tính định hướng, không phải hàng rào bảo mật. Mọi cơ chế kiểm soát truy cập bắt buộc phải thực thi bằng mã nguồn và hạ tầng tại tầng Gateway kết hợp với Identity theo chuẩn *Least Privilege*.
* **Kỹ thuật hóa ngữ cảnh (Context Engineering):** Mình hiểu rõ rằng "nhồi" càng nhiều dữ liệu vào prompt không giúp Agent giỏi hơn mà chỉ làm hệ thống chậm và tốn kém. Việc phân tách bộ nhớ ngắn hạn/dài hạn và chọn lọc ngữ cảnh đúng thời điểm là chìa khóa tối ưu hiệu năng.

### 2. Kỹ năng kỹ thuật mới tích lũy được
* Nắm vững mô hình kiến trúc của bộ dịch vụ **Amazon Bedrock AgentCore** và cách kết nối các tài nguyên hiện có (Lambda, REST API, MCP Server) thành hệ thống tool chuẩn hóa.
* Hiểu cách thiết lập luồng xác thực đầu vào/đầu ra (Inbound/Outbound Auth với JWT/OAuth) cho hệ thống AI.
* Biết cách ứng dụng framework **Strands** để kiểm soát vòng lặp Agent và kết hợp **OpenTelemetry / AWS X-Ray / CloudWatch** để theo dõi, gỡ lỗi từng bước gọi tool minh bạch như đang debug một hệ thống API truyền thống.


### 4. Kỹ năng mềm và kinh nghiệm thực tế
* **Khả năng tiếp thu và hệ thống hóa chuyên sâu:** Duy trì sự tập trung cao độ trong suốt nhiều phiên trình bày cùng với lượng kiến thức về kỹ thuật khổng lồ giúp mình rèn luyện kỹ năng chắt lọc thông tin cốt lõi hiệu quả hơn.
* **Tư duy đặt câu hỏi và tiếp cận bài toán thực chiến:** Việc quan sát cách các diễn giả phân tích các tình huống lỗi thực tế ở môi trường production giúp mình mở rộng góc nhìn từ một sinh viên viết code chạy được sang tư duy của một kỹ sư xây dựng hệ thống vận hành bền vững.

---

## Một số hình ảnh khi tham gia sự kiện

![Ảnh tham gia sự kiện](../../../static\images\4-EventParticipation\event3\IMG_20261114_122141.jpg)