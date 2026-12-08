# 07. HUMAN-AI EVALUATION

## 1. Mục tiêu

Trong quá trình thiết kế kiến trúc Intelligent Medical Record System (IMRS), AI được sử dụng như một công cụ hỗ trợ phân tích yêu cầu, đề xuất kiến trúc và xây dựng tài liệu.

Tuy nhiên, các đề xuất của AI cần được con người đánh giá lại để bảo đảm phù hợp với yêu cầu nghiệp vụ, giới hạn tài nguyên và các yêu cầu bảo mật của hệ thống y tế.

## 2. Vai trò của AI

AI hỗ trợ các công việc sau:

- Phân tích các yêu cầu chất lượng của hệ thống.
- Đề xuất kiến trúc Modular RAG kết hợp Multi-Agent.
- Đề xuất cách phân chia các Agent theo từng nhiệm vụ.
- Xác định các rủi ro về hiệu năng, bảo mật và tính sẵn sàng.
- Hỗ trợ xây dựng Utility Tree và các kịch bản ATAM.
- Hỗ trợ tạo sơ đồ kiến trúc và tài liệu thiết kế.

## 3. Vai trò của con người

Con người chịu trách nhiệm kiểm tra và quyết định cuối cùng:

- Kiểm tra các đề xuất có đáp ứng yêu cầu của hệ thống IMRS hay không.
- Đánh giá khả năng triển khai với một GPU NVIDIA RTX 4090 24GB.
- Kiểm tra việc phân quyền truy cập tài liệu y tế.
- Xem xét khả năng xử lý khi LLM chính bị mất kết nối.
- Loại bỏ các đề xuất không phù hợp hoặc vượt quá phạm vi dự án.
- Xác nhận các nội dung trước khi đưa vào tài liệu thiết kế.

## 4. Đánh giá các đề xuất của AI

| Nội dung AI đề xuất | Đánh giá của con người | Kết quả điều chỉnh |
| --- | --- | --- |
| Sử dụng Modular RAG | Phù hợp vì các chức năng có thể được tách riêng | Chấp nhận |
| Sử dụng Multi-Agent | Có ích nhưng có thể làm tăng độ trễ và độ phức tạp | Chỉ sử dụng có kiểm soát |
| Sử dụng Qdrant | Phù hợp với nhu cầu lưu trữ và tìm kiếm vector nội bộ | Chấp nhận theo ADR |
| Sử dụng Security Agent | Hỗ trợ kiểm tra bảo mật nhưng không được tự quyết định quyền truy cập | Backend vẫn chịu trách nhiệm phân quyền |
| Sử dụng Circuit Breaker | Phù hợp để hỗ trợ xử lý lỗi kết nối LLM | Bổ sung cơ chế LLM dự phòng |
| Kiểm tra câu trả lời bằng Validation Agent | Giúp kiểm tra nội dung và nguồn trích dẫn | Chấp nhận, cần kiểm thử thực tế |

## 5. Những điểm cần thận trọng

Trong hệ thống y tế, câu trả lời sai hoặc để lộ thông tin bệnh nhân có thể gây hậu quả nghiêm trọng. Vì vậy:

- Không xem nội dung do AI tạo ra là thông tin đã được xác minh.
- Không cho phép Agent tự cấp quyền truy cập dữ liệu.
- Phải kiểm tra quyền trước khi truy xuất tài liệu.
- Nội dung PDF được xem là dữ liệu đầu vào không đáng tin cậy, cần kiểm tra nguy cơ prompt injection.
- Câu trả lời cần có nguồn trích dẫn để người dùng kiểm tra.
- Các nội dung chuyên môn cần được người có thẩm quyền đánh giá trước khi sử dụng thực tế.

## 6. Kết quả đánh giá

Sau khi xem xét các đề xuất, nhóm lựa chọn kiến trúc Modular RAG kết hợp Multi-Agent có kiểm soát.

Các quyết định quan trọng:

1. Tách các chức năng xử lý RAG thành những module riêng biệt.
2. Sử dụng các Agent để hỗ trợ xử lý từng nhiệm vụ cụ thể.
3. Giữ quyền xác thực và phân quyền tại Backend.
4. Bổ sung cơ chế kiểm tra bảo mật và dữ liệu cá nhân.
5. Sử dụng Circuit Breaker để hỗ trợ chuyển sang LLM dự phòng.
6. Kiểm tra câu trả lời và nguồn trích dẫn trước khi trả kết quả.

Các quyết định này là kết quả đánh giá thiết kế. Hiệu năng, độ chính xác và khả năng chuyển đổi dự phòng vẫn cần được xác nhận bằng kiểm thử thực tế.

## 7. Kết luận

AI giúp tiết kiệm thời gian trong quá trình phân tích và thiết kế kiến trúc IMRS. Tuy nhiên, AI chỉ đóng vai trò hỗ trợ, không thay thế trách nhiệm đánh giá của con người.

Việc kết hợp đề xuất của AI với sự kiểm tra của con người giúp kiến trúc phù hợp hơn với yêu cầu thực tế, đặc biệt là bảo mật thông tin y tế, kiểm soát quyền truy cập và khả năng vận hành ổn định.
