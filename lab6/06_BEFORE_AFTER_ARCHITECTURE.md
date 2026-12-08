# 06. BEFORE AND AFTER ARCHITECTURE

## 1. Mục tiêu

Phần này so sánh kiến trúc IMRS trước và sau khi cải tiến. Mục tiêu là làm rõ những hạn chế của kiến trúc ban đầu và giải thích cách áp dụng Modular RAG kết hợp Multi-Agent có kiểm soát để đáp ứng các yêu cầu về hiệu năng, bảo mật, tính sẵn sàng và khả năng bảo trì.

## 2. Kiến trúc trước khi cải tiến (Before)

![Architecture Before](images/architecture-before.png)

Ở kiến trúc ban đầu, các chức năng chính như tiếp nhận câu hỏi, tìm kiếm tài liệu, xử lý nội dung và tạo câu trả lời được thực hiện theo một luồng tương đối tập trung.

Một số hạn chế:

- Các chức năng xử lý RAG chưa được phân chia rõ ràng.
- Khó mở rộng hoặc thay thế riêng từng thành phần.
- Việc kiểm soát quyền truy cập cần được thể hiện rõ hơn trong luồng truy xuất tài liệu.
- Khi dịch vụ LLM gặp sự cố, hệ thống cần có cơ chế chuyển sang mô hình dự phòng.
- Khó theo dõi và kiểm thử độc lập từng bước xử lý.

## 3. Kiến trúc sau khi cải tiến (After)

![Architecture After](images/architecture-after.png)

Kiến trúc đề xuất sử dụng Modular RAG kết hợp Multi-Agent có kiểm soát. Các chức năng được chia thành những thành phần riêng biệt:

- **Query Agent:** tiếp nhận và phân tích câu hỏi.
- **Retrieval Agent:** tìm kiếm tài liệu phù hợp trong Qdrant.
- **Security Agent:** hỗ trợ kiểm tra các vấn đề bảo mật.
- **Answer Agent:** tổng hợp thông tin và tạo câu trả lời.
- **Validation Agent:** kiểm tra nội dung và nguồn trích dẫn.
- **Circuit Breaker:** hỗ trợ phát hiện lỗi kết nối LLM và chuyển sang mô hình dự phòng.

Các cơ chế bảo vệ như xác thực, phân quyền, kiểm tra prompt injection, bảo vệ dữ liệu cá nhân và kiểm tra đầu ra được đặt trong các lớp bảo vệ riêng.

Đặc biệt, Backend vẫn là thành phần chịu trách nhiệm xác thực và phân quyền. Agent không được tự cấp quyền hoặc tự quyết định người dùng có thể xem tài liệu nào. Việc lọc quyền phải được thực hiện trước khi truy xuất nội dung tài liệu.

## 4. So sánh Before và After

| Tiêu chí | Before | After |
| --- | --- | --- |
| Cấu trúc | Xử lý tập trung | Chia thành các module |
| RAG | Luồng xử lý chưa tách rõ | Tách Query, Retrieval và Answer |
| Bảo mật | Chưa thể hiện đầy đủ các lớp bảo vệ | Bổ sung Security Guardrails |
| Phân quyền | Cần làm rõ vị trí kiểm soát | Backend kiểm tra quyền trước Retrieval |
| Xử lý lỗi LLM | Chưa thể hiện rõ cơ chế dự phòng | Có Circuit Breaker và Fallback LLM |
| Kiểm tra câu trả lời | Chưa có bước riêng | Có Validation Agent |
| Bảo trì | Khó thay đổi từng chức năng | Có thể thay đổi từng module độc lập |

## 5. Lợi ích và đánh đổi

### 5.1. Lợi ích

- Dễ bảo trì và mở rộng các chức năng RAG.
- Tăng khả năng kiểm soát quyền truy cập tài liệu.
- Có cơ chế hỗ trợ khi LLM chính gặp sự cố.
- Có thể kiểm thử từng thành phần độc lập.
- Hỗ trợ kiểm tra câu trả lời và nguồn trích dẫn trước khi trả kết quả.

### 5.2. Đánh đổi

- Kiến trúc có nhiều thành phần hơn nên việc triển khai phức tạp hơn.
- Các Agent có thể làm tăng độ trễ xử lý nếu gọi tuần tự quá nhiều bước.
- Cần giám sát tài nguyên GPU và bộ nhớ để tránh vượt giới hạn phần cứng.
- Cần kiểm thử kỹ cơ chế phân quyền và chuyển đổi LLM dự phòng.

## 6. Kết luận

So với kiến trúc ban đầu, kiến trúc sau cải tiến có cấu trúc rõ ràng hơn, tăng khả năng bảo mật và hỗ trợ xử lý lỗi tốt hơn. Modular RAG giúp hệ thống dễ bảo trì, trong khi Multi-Agent được sử dụng có kiểm soát để phân chia nhiệm vụ.

Đây là kiến trúc đề xuất cho IMRS, cần được triển khai thử nghiệm và đánh giá trước khi đưa vào sử dụng thực tế. Các mục tiêu như TTFT dưới 1,5 giây và chuyển sang LLM dự phòng trong vòng 5 giây cần được xác nhận bằng kiểm thử, không xem là kết quả đã đạt được.
