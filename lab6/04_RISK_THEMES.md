# LAB 6 – RISK THEMES

## 1. Giới thiệu

Risk Themes là các nhóm rủi ro có thể ảnh hưởng đến chất lượng, bảo mật và khả năng vận hành của hệ thống.

Đối với Intelligent Medical Record System (IMRS), việc sử dụng RAG kết hợp Multi-Agent mang lại nhiều lợi ích nhưng cũng phát sinh các rủi ro liên quan đến bảo mật dữ liệu, hiệu năng, tài nguyên phần cứng và độ tin cậy của câu trả lời.

## 2. Danh sách các nhóm rủi ro

### RT-01 – Rủi ro bảo mật dữ liệu

**Mô tả:** Người dùng hoặc Agent có thể truy cập tài liệu y tế không thuộc phạm vi quyền hạn.

**Nguyên nhân:**

- Phân quyền không được kiểm tra đầy đủ.
- Agent sử dụng dữ liệu từ nguồn không đáng tin cậy.
- Bộ lọc quyền truy cập được thực hiện quá muộn.

**Ảnh hưởng:**

- Rò rỉ thông tin bệnh nhân.
- Vi phạm chính sách bảo mật của bệnh viện.
- Mất niềm tin của người sử dụng.

**Biện pháp giảm thiểu:**

- Xác thực và phân quyền tại Backend.
- Lọc quyền truy cập trước khi đưa tài liệu vào context.
- Ghi log các hoạt động truy cập.
- Kiểm thử các trường hợp truy cập trái phép.

**Mức độ:** Rất cao.

### RT-02 – Rủi ro Prompt Injection

**Mô tả:** Nội dung câu hỏi hoặc tài liệu PDF có thể chứa chỉ dẫn độc hại nhằm thao túng hành vi của LLM hoặc Agent.

**Nguyên nhân:**

- Không kiểm tra nội dung đầu vào.
- Tài liệu được truy xuất có chứa chỉ dẫn không đáng tin cậy.
- Agent thực hiện chỉ dẫn từ nội dung tài liệu như thể đó là lệnh hệ thống.

**Ảnh hưởng:**

- Agent thực hiện sai nhiệm vụ.
- Trả về nội dung không phù hợp.
- Có nguy cơ tiết lộ dữ liệu ngoài phạm vi cho phép.

**Biện pháp giảm thiểu:**

- Kiểm tra và phân loại đầu vào.
- Xem nội dung tài liệu truy xuất là dữ liệu, không phải chỉ dẫn hệ thống.
- Giới hạn quyền và công cụ của Agent.
- Kiểm tra đầu ra trước khi trả về người dùng.

**Mức độ:** Rất cao.

### RT-03 – Rủi ro hiệu năng

**Mô tả:** Hệ thống phản hồi chậm khi có nhiều truy vấn đồng thời.

**Nguyên nhân:**

- GPU xử lý nhiều yêu cầu LLM cùng lúc.
- Truy xuất vector chưa được tối ưu.
- Nhiều Agent gọi LLM liên tiếp.

**Ảnh hưởng:**

- TTFT vượt mục tiêu 1,5 giây.
- Người dùng phải chờ lâu.
- Hệ thống có thể quá tải.

**Biện pháp giảm thiểu:**

- Tối ưu truy vấn Qdrant.
- Sử dụng caching cho dữ liệu phù hợp.
- Áp dụng dynamic batching.
- Giới hạn số lần gọi LLM không cần thiết.

**Mức độ:** Cao.

### RT-04 – Rủi ro thiếu tài nguyên

**Mô tả:** Tài nguyên GPU và bộ nhớ không đáp ứng được nhu cầu xử lý.

**Nguyên nhân:**

- GPU RTX 4090 chỉ có 24GB VRAM.
- Nhiều Agent cùng sử dụng mô hình LLM.
- Batch size quá lớn.

**Ảnh hưởng:**

- Thiếu VRAM.
- Tăng thời gian phản hồi.
- Các yêu cầu xử lý bị lỗi.

**Biện pháp giảm thiểu:**

- Kiểm thử batch size 1, 4 và 8.
- Theo dõi GPU utilization và VRAM.
- Giới hạn số truy vấn đồng thời.
- Sử dụng mô hình phù hợp với phần cứng.

**Mức độ:** Cao.

### RT-05 – Rủi ro LLM mất kết nối

**Mô tả:** Mô hình LLM chính không phản hồi hoặc bị mất kết nối.

**Nguyên nhân:**

- Lỗi dịch vụ LLM.
- GPU gặp sự cố.
- Quá trình xử lý bị treo.

**Ảnh hưởng:**

- Không tạo được câu trả lời.
- Truy vấn bị gián đoạn.
- Ảnh hưởng hoạt động của Backend.

**Biện pháp giảm thiểu:**

- Sử dụng timeout.
- Áp dụng Circuit Breaker.
- Chuẩn bị Fallback LLM nội bộ.
- Kiểm thử thời gian chuyển đổi không vượt quá 5 giây.

**Mức độ:** Rất cao.

### RT-06 – Rủi ro câu trả lời không chính xác

**Mô tả:** LLM có thể tạo ra câu trả lời không phù hợp với tài liệu hoặc đưa ra thông tin không có căn cứ.

**Nguyên nhân:**

- Truy xuất tài liệu không liên quan.
- Context không đầy đủ.
- LLM tự tạo thông tin ngoài nguồn tham khảo.

**Ảnh hưởng:**

- Bác sĩ nhận được thông tin sai lệch.
- Ảnh hưởng đến quá trình tra cứu chuyên môn.

**Biện pháp giảm thiểu:**

- Yêu cầu câu trả lời dựa trên tài liệu được truy xuất.
- Hiển thị nguồn trích dẫn.
- Thông báo khi không đủ bằng chứng.
- Có bác sĩ kiểm tra nội dung trước khi sử dụng trong quyết định chuyên môn.

**Mức độ:** Rất cao.

## 3. Bảng tổng hợp Risk Themes

| ID | Risk Theme | Impact | Priority |
| --- | --- | --- | --- |
| RT-01 | Bảo mật dữ liệu | Rò rỉ dữ liệu y tế | Very High |
| RT-02 | Prompt Injection | Thao túng Agent | Very High |
| RT-03 | Hiệu năng | Phản hồi chậm | High |
| RT-04 | Thiếu tài nguyên | Quá tải GPU | High |
| RT-05 | LLM mất kết nối | Gián đoạn dịch vụ | Very High |
| RT-06 | Câu trả lời sai | Thông tin y khoa không chính xác | Very High |

## 4. Đánh giá và thứ tự ưu tiên

Nhóm xác định các rủi ro RT-01, RT-02, RT-05 và RT-06 cần được ưu tiên xử lý vì có thể ảnh hưởng trực tiếp đến an toàn thông tin và độ tin cậy của hệ thống y tế.

RT-03 và RT-04 cần được theo dõi thông qua kiểm thử hiệu năng và đánh giá tài nguyên phần cứng.

## 5. Kết luận

Việc xác định Risk Themes giúp nhóm nhận diện những vấn đề có thể xảy ra khi triển khai kiến trúc RAG kết hợp Multi-Agent.

Các biện pháp giảm thiểu rủi ro sẽ được sử dụng làm cơ sở để thiết kế Guardrails, kiểm soát quyền hạn và đánh giá kiến trúc trong các bước tiếp theo.
