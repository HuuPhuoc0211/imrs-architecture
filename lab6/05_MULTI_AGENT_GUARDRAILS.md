# LAB 6 – MULTI-AGENT GUARDRAILS

## 1. Giới thiệu

Multi-Agent là mô hình kiến trúc sử dụng nhiều Agent chuyên biệt để phối hợp thực hiện các nhiệm vụ khác nhau.

Trong hệ thống Intelligent Medical Record System (IMRS), Multi-Agent được sử dụng để hỗ trợ phân tích câu hỏi, truy xuất tài liệu, tổng hợp thông tin và kiểm tra câu trả lời.

Tuy nhiên, do hệ thống xử lý dữ liệu y tế, các Agent cần được kiểm soát chặt chẽ để tránh truy cập trái phép, rò rỉ thông tin và tạo ra câu trả lời không chính xác.

Guardrails là tập hợp các quy tắc và cơ chế kiểm soát nhằm giới hạn hoạt động của Agent.

## 2. Các Agent trong hệ thống

| Agent | Nhiệm vụ | Quyền hạn |
| --- | --- | --- |
| Query Agent | Phân tích câu hỏi người dùng | Chỉ xử lý câu hỏi được Backend cung cấp |
| Retrieval Agent | Tìm kiếm tài liệu liên quan | Chỉ truy xuất tài liệu theo bộ lọc quyền |
| Security Agent | Hỗ trợ kiểm tra yêu cầu và dữ liệu | Không tự cấp quyền truy cập |
| Answer Agent | Tổng hợp và tạo câu trả lời | Chỉ sử dụng context được phép |
| Validation Agent | Kiểm tra câu trả lời và trích dẫn | Chỉ đánh giá kết quả, không sửa quyền truy cập |

## 3. Các cơ chế Guardrails

### 3.1. Authentication Guardrail

**Mục tiêu:** Đảm bảo người dùng đã được xác thực trước khi sử dụng hệ thống.

Biện pháp:

- Yêu cầu đăng nhập.
- Xác thực danh tính tại Backend.
- Không cho phép Agent tự xác nhận danh tính người dùng.
- Không tin tưởng thông tin vai trò do Client tự gửi lên.

### 3.2. Authorization Guardrail

**Mục tiêu:** Ngăn chặn truy cập tài liệu không đúng quyền hạn.

Biện pháp:

- Backend kiểm tra vai trò người dùng.
- Lọc tài liệu theo quyền trước khi đưa vào context.
- Agent không được tự thay đổi quyền truy cập.
- Không cho phép Agent truy cập trực tiếp toàn bộ kho tài liệu.

### 3.3. Input Validation Guardrail

**Mục tiêu:** Kiểm tra dữ liệu trước khi chuyển cho Agent.

Biện pháp:

- Kiểm tra dữ liệu đầu vào.
- Giới hạn độ dài câu hỏi.
- Phát hiện nội dung có dấu hiệu prompt injection.
- Từ chối dữ liệu không hợp lệ.

### 3.4. Prompt Injection Guardrail

**Mục tiêu:** Ngăn chặn việc thao túng hành vi của LLM và Agent.

Biện pháp:

- Tách biệt system prompt với nội dung tài liệu.
- Xem tài liệu PDF được truy xuất là dữ liệu không đáng tin cậy.
- Không thực hiện chỉ dẫn nằm trong tài liệu nếu chỉ dẫn đó yêu cầu vượt quyền.
- Kiểm tra nội dung đầu ra của Agent.

### 3.5. Data Privacy Guardrail

**Mục tiêu:** Bảo vệ thông tin cá nhân và dữ liệu bệnh án.

Biện pháp:

- Sử dụng PII Redactor để che thông tin cá nhân không cần thiết.
- Chỉ truyền dữ liệu cần thiết giữa các Agent.
- Không ghi nội dung bệnh án đầy đủ vào log nếu không cần thiết.
- Không gửi dữ liệu y tế đến dịch vụ AI công cộng.

### 3.6. Output Validation Guardrail

**Mục tiêu:** Hạn chế câu trả lời sai lệch hoặc không có căn cứ.

Biện pháp:

- Kiểm tra câu trả lời dựa trên tài liệu truy xuất.
- Yêu cầu nguồn trích dẫn.
- Không tự tạo nguồn tham khảo.
- Nếu không đủ bằng chứng, thông báo chưa đủ dữ liệu.
- Nội dung hỗ trợ tra cứu không thay thế quyết định chuyên môn của bác sĩ.

### 3.7. Resource Guardrail

**Mục tiêu:** Kiểm soát tài nguyên phần cứng và số lượng yêu cầu.

Biện pháp:

- Giới hạn số Agent được gọi trong một quy trình.
- Giới hạn số lần gọi LLM.
- Thiết lập timeout cho từng tác vụ.
- Kiểm soát batch size và số truy vấn đồng thời.
- Theo dõi GPU utilization và VRAM.

## 4. Bảng tổng hợp Guardrails

| ID | Guardrail | Mục tiêu kiểm soát |
| --- | --- | --- |
| G-01 | Authentication | Xác thực người dùng |
| G-02 | Authorization | Kiểm soát quyền truy cập |
| G-03 | Input Validation | Kiểm tra đầu vào |
| G-04 | Prompt Injection | Ngăn chặn thao túng Agent |
| G-05 | Data Privacy | Bảo vệ dữ liệu cá nhân |
| G-06 | Output Validation | Kiểm tra câu trả lời |
| G-07 | Resource Control | Giới hạn tài nguyên |

## 5. Nguyên tắc thiết kế an toàn

Nhóm đề xuất các nguyên tắc sau:

1. Backend là thành phần có thẩm quyền xác thực và phân quyền.
2. Agent chỉ được thực hiện nhiệm vụ trong phạm vi được giao.
3. Không Agent nào được tự cấp thêm quyền truy cập.
4. Mọi truy xuất tài liệu phải tuân thủ bộ lọc quyền.
5. Dữ liệu tài liệu và nội dung do người dùng cung cấp phải được xem là dữ liệu không đáng tin cậy.
6. Các kết quả do Agent tạo ra phải được kiểm tra trước khi trả về người dùng.
7. Các hoạt động quan trọng cần được ghi log phù hợp.

## 6. Kết luận

Guardrails giúp kiểm soát hoạt động của các Agent trong IMRS, đặc biệt là những chức năng liên quan đến truy xuất tài liệu và xử lý thông tin bệnh nhân.

Việc kết hợp xác thực, phân quyền, kiểm tra đầu vào, bảo vệ dữ liệu và kiểm tra đầu ra giúp giảm thiểu các rủi ro của kiến trúc Multi-Agent.

Nhóm lựa chọn nguyên tắc Backend kiểm soát quyền hạn, Agent chỉ thực hiện nhiệm vụ được giao làm nền tảng cho thiết kế kiến trúc an toàn.
