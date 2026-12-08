# LAB 6 – UTILITY TREE

## 1. Giới thiệu

Utility Tree là công cụ dùng trong phương pháp ATAM (Architecture Tradeoff Analysis Method) để xác định và phân loại các thuộc tính chất lượng của hệ thống.

Đối với Intelligent Medical Record System (IMRS), Utility Tree giúp nhóm xác định những yêu cầu chất lượng quan trọng, mức độ ưu tiên và cách kiểm thử kiến trúc.

## 2. Các thuộc tính chất lượng chính

Nhóm xác định 6 thuộc tính chất lượng quan trọng:

| Thuộc tính | Ý nghĩa |
| --- | --- |
| Performance | Đảm bảo tốc độ phản hồi và xử lý truy vấn |
| Security | Ngăn chặn truy cập trái phép và rò rỉ dữ liệu |
| Availability | Đảm bảo hệ thống tiếp tục hoạt động khi thành phần gặp lỗi |
| Privacy | Bảo vệ thông tin cá nhân và dữ liệu bệnh án |
| Modifiability | Dễ dàng thay đổi và nâng cấp thành phần |
| Resource Utilization | Sử dụng hợp lý tài nguyên phần cứng |

## 3. Utility Tree

### 3.1. Performance

**Mục tiêu:** Đảm bảo hệ thống phản hồi nhanh khi bác sĩ tra cứu tài liệu.

- P-01: TTFT dưới 1,5 giây khi có dưới 100 kết nối đồng thời.
- P-02: Thời gian truy xuất tài liệu được tối ưu.
- P-03: Hệ thống hỗ trợ xử lý nhiều truy vấn đồng thời.

Mức độ ưu tiên:

- P-01: Cao.
- P-02: Cao.
- P-03: Trung bình.

### 3.2. Security

**Mục tiêu:** Ngăn chặn truy cập trái phép và bảo vệ dữ liệu y tế.

- S-01: Người dùng chỉ được truy cập tài liệu phù hợp với vai trò.
- S-02: Phát hiện, ghi log và chặn các yêu cầu có dấu hiệu SQL injection hoặc prompt injection.
- S-03: Không cho phép Agent tự ý vượt qua cơ chế phân quyền.

Mức độ ưu tiên:

- S-01: Rất cao.
- S-02: Rất cao.
- S-03: Rất cao.

### 3.3. Availability

**Mục tiêu:** Duy trì hoạt động khi LLM chính gặp sự cố.

- A-01: Chuyển sang mô hình dự phòng trong tối đa 5 giây khi LLM chính mất kết nối.
- A-02: Backend không bị sập khi LLM không phản hồi.
- A-03: Có cơ chế timeout, retry và Circuit Breaker.

Mức độ ưu tiên:

- A-01: Rất cao.
- A-02: Rất cao.
- A-03: Cao.

### 3.4. Privacy

**Mục tiêu:** Bảo vệ thông tin cá nhân và dữ liệu bệnh án.

- PR-01: Dữ liệu y tế không được gửi đến dịch vụ AI công cộng.
- PR-02: Thông tin cá nhân không cần thiết phải được che trước khi gửi đến LLM.
- PR-03: Chỉ lưu trữ và ghi log dữ liệu cần thiết.

Mức độ ưu tiên:

- PR-01: Rất cao.
- PR-02: Rất cao.
- PR-03: Cao.

### 3.5. Modifiability

**Mục tiêu:** Giúp hệ thống dễ thay đổi và nâng cấp.

- M-01: Có thể thay thế mô hình embedding mà không phải sửa toàn bộ hệ thống.
- M-02: Có thể thay thế LLM thông qua LLM Client.
- M-03: Các Agent có giao diện giao tiếp rõ ràng.

Mức độ ưu tiên:

- M-01: Trung bình.
- M-02: Cao.
- M-03: Cao.

### 3.6. Resource Utilization

**Mục tiêu:** Sử dụng hiệu quả tài nguyên phần cứng.

- R-01: Hệ thống hoạt động với một GPU RTX 4090 24GB.
- R-02: Tối ưu batch size để tránh thiếu VRAM.
- R-03: Hạn chế số lần gọi LLM không cần thiết.

Mức độ ưu tiên:

- R-01: Cao.
- R-02: Cao.
- R-03: Trung bình.

## 4. Bảng tổng hợp mức độ ưu tiên

| ID | Quality Attribute | Scenario | Priority |
| --- | --- | --- | --- |
| P-01 | Performance | TTFT dưới 1,5 giây | High |
| P-02 | Performance | Tối ưu truy xuất tài liệu | High |
| P-03 | Performance | Hỗ trợ truy vấn đồng thời | Medium |
| S-01 | Security | Phân quyền truy cập tài liệu | Very High |
| S-02 | Security | Phát hiện và chặn tấn công | Very High |
| S-03 | Security | Kiểm soát quyền hạn Agent | Very High |
| A-01 | Availability | Fallback trong tối đa 5 giây | Very High |
| A-02 | Availability | Backend không bị sập | Very High |
| A-03 | Availability | Timeout và Circuit Breaker | High |
| PR-01 | Privacy | Không gửi dữ liệu ra AI công cộng | Very High |
| PR-02 | Privacy | Che thông tin cá nhân | Very High |
| PR-03 | Privacy | Hạn chế dữ liệu trong log | High |
| M-01 | Modifiability | Thay thế Embedding | Medium |
| M-02 | Modifiability | Thay thế LLM | High |
| M-03 | Modifiability | Giao tiếp Agent rõ ràng | High |
| R-01 | Resource | Sử dụng RTX 4090 24GB | High |
| R-02 | Resource | Tối ưu VRAM | High |
| R-03 | Resource | Giảm số lần gọi LLM | Medium |

## 5. Nhận xét

Qua Utility Tree, nhóm nhận thấy Security, Privacy và Availability là những thuộc tính chất lượng cần được ưu tiên cao nhất vì IMRS xử lý dữ liệu y tế nhạy cảm.

Performance cũng rất quan trọng do hệ thống cần phản hồi nhanh để hỗ trợ công việc tra cứu của bác sĩ.

Modifiability và Resource Utilization giúp hệ thống dễ bảo trì và phù hợp với giới hạn phần cứng hiện tại.

## 6. Kết luận

Utility Tree giúp nhóm xác định rõ các thuộc tính chất lượng và mức độ ưu tiên của IMRS. Đây là cơ sở để xây dựng các kịch bản ATAM, đánh giá rủi ro và lựa chọn giải pháp kiến trúc phù hợp.
