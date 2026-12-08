# LAB 4 – RAG ARCHITECTURE DESIGN

## 1. Giới thiệu

Intelligent Medical Record System (IMRS) là hệ thống quản lý hồ sơ bệnh án thông minh, hỗ trợ bác sĩ tra cứu thông tin y khoa từ kho tài liệu nội bộ của bệnh viện.

Hệ thống được bổ sung chức năng RAG (Retrieval-Augmented Generation) nhằm giúp người dùng đặt câu hỏi và nhận câu trả lời dựa trên các tài liệu chuyên môn đã được lưu trữ.

Kho dữ liệu dự kiến có khoảng 5.000 tài liệu PDF, bao gồm:

- Phác đồ điều trị và tài liệu chuyên môn dành cho bác sĩ.
- Tài liệu hướng dẫn chăm sóc sức khỏe dành cho bệnh nhân.

Hệ thống sử dụng mô hình LLM nội bộ để xử lý câu hỏi và tạo câu trả lời. Dữ liệu y tế được xử lý trong mạng nội bộ bệnh viện, không gửi đến dịch vụ AI công cộng.

## 2. Mục tiêu thiết kế

Kiến trúc RAG được thiết kế nhằm đạt các mục tiêu:

- Cho phép người dùng tra cứu tài liệu y khoa bằng ngôn ngữ tự nhiên.
- Tìm kiếm tài liệu liên quan dựa trên vector embedding.
- Đảm bảo người dùng chỉ truy cập được tài liệu phù hợp với quyền hạn.
- Cung cấp câu trả lời có trích dẫn nguồn tài liệu.
- Bảo vệ thông tin cá nhân và dữ liệu bệnh án.
- Dễ dàng thay thế mô hình embedding hoặc LLM khi cần thiết.

## 3. Kiến trúc tổng thể RAG

Quy trình xử lý tài liệu gồm các bước:

1. Thu thập tài liệu PDF từ kho nội bộ.
2. Trích xuất nội dung văn bản từ PDF.
3. Chia nội dung thành các đoạn nhỏ (Chunking).
4. Tạo vector embedding cho từng đoạn văn bản.
5. Lưu vector và metadata vào Qdrant.
6. Khi người dùng đặt câu hỏi, hệ thống tạo embedding cho câu hỏi.
7. Tìm kiếm các tài liệu liên quan trong Qdrant.
8. Kiểm tra quyền truy cập trước khi đưa tài liệu vào ngữ cảnh.
9. Xây dựng context và loại bỏ hoặc che thông tin nhạy cảm.
10. Gửi câu hỏi cùng context đến LLM nội bộ.
11. Trả về câu trả lời kèm nguồn tham khảo.

### Hình 4.1 – Sơ đồ kiến trúc RAG

![RAG Architecture](images/rag-architecture.png)

*Mã nguồn PlantUML: `puml/rag-architecture.puml`.*

## 4. Quy trình xử lý câu hỏi

Khi bác sĩ hoặc bệnh nhân gửi câu hỏi, hệ thống thực hiện quy trình:

- Tiếp nhận câu hỏi từ giao diện.
- Xác thực người dùng và kiểm tra vai trò.
- Tạo vector embedding từ câu hỏi.
- Tìm kiếm các đoạn tài liệu phù hợp trong Qdrant.
- Áp dụng bộ lọc quyền truy cập ở phía máy chủ.
- Xây dựng ngữ cảnh từ các tài liệu hợp lệ.
- Thực hiện che thông tin nhạy cảm trước khi gửi đến LLM.
- Nhận câu trả lời và định dạng nguồn trích dẫn.
- Trả kết quả về giao diện người dùng.

Nếu người dùng không có quyền truy cập, hệ thống từ chối yêu cầu. Nếu không tìm thấy tài liệu phù hợp, hệ thống thông báo không có đủ dữ liệu đáng tin cậy để trả lời.

### Hình 4.2 – Sơ đồ tuần tự xử lý truy vấn RAG

![RAG Sequence Diagram](images/rag-sequence-diagram.png)

*Mã nguồn PlantUML: `puml/rag-sequence-diagram.puml`.*

## 5. Các thành phần chính

| Thành phần | Chức năng |
| --- | --- |
| Web Application | Giao diện cho bác sĩ và bệnh nhân |
| Backend API | Tiếp nhận và điều phối yêu cầu |
| Authentication & Authorization | Xác thực và kiểm tra quyền truy cập |
| RAG Query Service | Điều phối quá trình truy vấn RAG |
| Embedding Service | Chuyển câu hỏi thành vector |
| Access Filter | Lọc tài liệu theo quyền người dùng |
| Document Retriever | Truy xuất các tài liệu liên quan |
| Context Builder | Xây dựng ngữ cảnh cho LLM |
| PII Redactor | Che hoặc loại bỏ thông tin nhạy cảm |
| Qdrant | Lưu trữ và tìm kiếm vector |
| Internal PDF Repository | Lưu trữ tài liệu PDF nội bộ |
| Internal LLM | Tạo câu trả lời dựa trên ngữ cảnh |

## 6. Thiết kế bảo mật

Do hệ thống xử lý thông tin y tế, bảo mật là yêu cầu quan trọng.

Các biện pháp được áp dụng:

- Xác thực người dùng trước khi cho phép truy cập.
- Phân quyền theo vai trò bác sĩ và bệnh nhân.
- Kiểm tra quyền truy cập ở phía Backend, không tin tưởng quyền do giao diện gửi lên.
- Áp dụng bộ lọc metadata trong quá trình truy xuất Qdrant.
- Không đưa tài liệu không được phép truy cập vào context.
- Che hoặc loại bỏ thông tin cá nhân không cần thiết trước khi gửi đến LLM.
- Kiểm tra và làm sạch dữ liệu đầu vào để giảm nguy cơ prompt injection.
- Ghi nhật ký các hoạt động truy cập và truy vấn.
- Chỉ sử dụng dịch vụ và dữ liệu trong mạng nội bộ bệnh viện.

## 7. Xử lý trường hợp ngoại lệ

| Trường hợp | Cách xử lý |
| --- | --- |
| Người dùng chưa đăng nhập | Yêu cầu đăng nhập |
| Người dùng không có quyền | Từ chối truy cập |
| Không tìm thấy tài liệu | Thông báo không đủ dữ liệu |
| Qdrant không phản hồi | Ghi log và trả thông báo lỗi phù hợp |
| LLM không phản hồi | Thực hiện cơ chế timeout và fallback |
| Dữ liệu đầu vào không hợp lệ | Từ chối hoặc yêu cầu nhập lại |
| Lỗi trong quá trình xử lý | Ghi log, không làm sập toàn bộ hệ thống |

## 8. Đánh giá thiết kế

Kiến trúc RAG giúp IMRS khai thác kho tài liệu PDF nội bộ để hỗ trợ tra cứu thông tin y khoa.

Việc sử dụng Qdrant giúp tìm kiếm tài liệu theo ngữ nghĩa. Cơ chế phân quyền và lọc tài liệu trước khi xây dựng context giúp hạn chế nguy cơ tiết lộ thông tin không được phép.

Việc tách riêng các thành phần như Embedding Service, Document Retriever và LLM Client giúp hệ thống dễ bảo trì và thay thế công nghệ trong tương lai.

Tuy nhiên, hệ thống vẫn cần được kiểm thử thực tế về tốc độ truy vấn, độ chính xác của kết quả và khả năng bảo vệ dữ liệu trước khi triển khai chính thức.

## 9. Kết luận

Trong Lab 4, nhóm đã xây dựng thiết kế kiến trúc RAG cho hệ thống Intelligent Medical Record System.

Thiết kế mô tả các thành phần chính, quy trình xử lý câu hỏi, cơ chế truy xuất tài liệu và các biện pháp bảo mật. Hai sơ đồ PlantUML thể hiện kiến trúc tổng thể và trình tự xử lý truy vấn, làm cơ sở cho các hoạt động phân tích và triển khai ở những giai đoạn tiếp theo.
