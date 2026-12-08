# LAB 6 – ARCHITECTURE EVALUATION AND IMPROVEMENT

## 1. Giới thiệu

Intelligent Medical Record System (IMRS) là hệ thống quản lý hồ sơ y tế thông minh, có tích hợp trợ lý tra cứu phác đồ sử dụng kiến trúc Retrieval-Augmented Generation (RAG).

Hệ thống sử dụng kho dữ liệu khoảng 5.000 tài liệu PDF nội bộ, bao gồm phác đồ chuyên môn và tài liệu hướng dẫn bệnh nhân. Người dùng có thể đặt câu hỏi để tìm kiếm thông tin từ tài liệu phù hợp với quyền truy cập của mình.

Mục tiêu của Lab 6 là đánh giá kiến trúc, xác định các rủi ro và đề xuất cải tiến nhằm đáp ứng các yêu cầu về hiệu năng, bảo mật, tính sẵn sàng và khả năng bảo trì.

## 2. Các phương án kiến trúc

Nhóm xem xét ba phương án:

- **Monolithic RAG:** Các chức năng RAG được xử lý tập trung trong một ứng dụng.
- **Modular RAG:** Chia hệ thống thành các module riêng biệt như Query, Retrieval, Embedding và Answer.
- **Multi-Agent RAG:** Sử dụng nhiều Agent để thực hiện các nhiệm vụ khác nhau.

Sau khi đánh giá, nhóm lựa chọn Modular RAG kết hợp Multi-Agent có kiểm soát.

Lý do lựa chọn:

- Dễ bảo trì và mở rộng.
- Có thể kiểm thử từng module độc lập.
- Phân chia nhiệm vụ rõ ràng.
- Có thể bổ sung các lớp kiểm soát bảo mật.
- Hạn chế việc sử dụng Agent không cần thiết để tránh tăng độ trễ.

Chi tiết: `01_ARCHITECTURAL_APPROACHES.md`.

## 3. Utility Tree

Nhóm xác định các thuộc tính chất lượng quan trọng:

| Thuộc tính | Mục tiêu |
| --- | --- |
| Performance | TTFT dưới 1,5 giây khi có dưới 100 kết nối đồng thời |
| Security | Ngăn chặn truy cập trái phép và rò rỉ dữ liệu |
| Availability | Chuyển sang LLM dự phòng trong vòng 5 giây |
| Privacy | Bảo vệ thông tin bệnh nhân |
| Modifiability | Dễ thay thế mô hình embedding và các module |
| Resource Utilization | Phù hợp với GPU RTX 4090 24GB |

Chi tiết: `02_UTILITY_TREE.md`.

## 4. ATAM Scenarios

Nhóm xây dựng bốn kịch bản đánh giá kiến trúc:

- **ATAM-01 – Performance:** Hệ thống xử lý các yêu cầu đồng thời và đáp ứng mục tiêu TTFT.
- **ATAM-02 – Security:** Ngăn người dùng truy cập tài liệu không thuộc quyền hạn.
- **ATAM-03 – Availability:** Chuyển sang mô hình dự phòng khi LLM chính gặp sự cố.
- **ATAM-04 – Privacy:** Ngăn thông tin bệnh nhân bị tiết lộ trái phép.

Các kịch bản được sử dụng làm cơ sở cho việc kiểm thử và đánh giá kiến trúc.

Chi tiết: `03_ATAM_SCENARIOS.md`.

## 5. Risk Themes

Các rủi ro chính được xác định:

| Mã | Rủi ro | Hướng xử lý |
| --- | --- | --- |
| RT-01 | Truy cập dữ liệu trái phép | RBAC và kiểm tra quyền trước Retrieval |
| RT-02 | Prompt Injection | Kiểm tra đầu vào và nội dung tài liệu |
| RT-03 | Độ trễ cao | Tối ưu Retrieval và giới hạn số lần gọi LLM |
| RT-04 | Thiếu tài nguyên GPU | Theo dõi VRAM và điều chỉnh batch size |
| RT-05 | LLM chính mất kết nối | Circuit Breaker và Fallback LLM |
| RT-06 | Câu trả lời không chính xác | Kiểm tra nguồn trích dẫn và nội dung đầu ra |

Chi tiết: `04_RISK_THEMES.md`.

## 6. Multi-Agent Guardrails

Hệ thống đề xuất sử dụng năm Agent:

1. Query Agent.
2. Retrieval Agent.
3. Security Agent.
4. Answer Agent.
5. Validation Agent.

Các cơ chế bảo vệ bao gồm:

- Authentication.
- Authorization.
- Input Validation.
- Prompt Injection Detection.
- Data Privacy.
- Output Validation.
- Resource Control.

Backend là thành phần chịu trách nhiệm xác thực và phân quyền. Các Agent không được tự cấp quyền truy cập tài liệu.

Chi tiết: `05_MULTI_AGENT_GUARDRAILS.md`.

## 7. So sánh kiến trúc Before và After

Kiến trúc ban đầu có luồng xử lý tương đối tập trung, chưa thể hiện đầy đủ việc phân chia module, cơ chế bảo mật và xử lý lỗi LLM.

Kiến trúc đề xuất cải tiến bằng cách:

- Tách các chức năng thành module độc lập.
- Bổ sung các Agent có nhiệm vụ rõ ràng.
- Bổ sung Security Guardrails.
- Kiểm tra quyền truy cập trước khi truy xuất tài liệu.
- Bổ sung Circuit Breaker và LLM dự phòng.
- Kiểm tra câu trả lời và nguồn trích dẫn.

Hình ảnh kiến trúc:

![Architecture Before](images/architecture-before.png)

![Architecture After](images/architecture-after.png)

Chi tiết: `06_BEFORE_AFTER_ARCHITECTURE.md`.

## 8. Human-AI Evaluation

AI được sử dụng để hỗ trợ phân tích yêu cầu, đề xuất kiến trúc và xây dựng tài liệu.

Con người chịu trách nhiệm:

- Kiểm tra tính phù hợp của đề xuất.
- Đánh giá giới hạn tài nguyên.
- Kiểm tra cơ chế phân quyền.
- Xem xét các rủi ro bảo mật.
- Quyết định phương án kiến trúc cuối cùng.

Nhóm không sử dụng trực tiếp mọi đề xuất của AI mà thực hiện đánh giá và điều chỉnh trước khi đưa vào thiết kế.

Chi tiết: `07_HUMAN_AI_EVALUATION.md`.

## 9. Kết luận

Thông qua Lab 6, nhóm đã đánh giá các phương án kiến trúc, xác định thuộc tính chất lượng, xây dựng các kịch bản ATAM và phân tích các rủi ro quan trọng của IMRS.

Phương án Modular RAG kết hợp Multi-Agent có kiểm soát được lựa chọn nhằm cải thiện khả năng bảo trì, bảo mật và xử lý lỗi.

Tuy nhiên, kiến trúc đề xuất vẫn cần được triển khai thử nghiệm và kiểm thử thực tế để xác nhận các mục tiêu về hiệu năng, bảo mật và tính sẵn sàng trước khi đưa vào môi trường bệnh viện.
