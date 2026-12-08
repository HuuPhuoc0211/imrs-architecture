# LAB 6 – ATAM SCENARIOS

## 1. Giới thiệu

ATAM (Architecture Tradeoff Analysis Method) là phương pháp đánh giá kiến trúc phần mềm dựa trên các thuộc tính chất lượng như hiệu năng, bảo mật, khả năng sẵn sàng và khả năng bảo trì.

Trong Lab 6, nhóm sử dụng ATAM để đánh giá kiến trúc Intelligent Medical Record System (IMRS), đặc biệt là chức năng RAG và mô hình Multi-Agent.

## 2. Các thành phần của một kịch bản ATAM

Một kịch bản ATAM bao gồm:

- Source: Nguồn phát sinh sự kiện.
- Stimulus: Sự kiện hoặc yêu cầu tác động đến hệ thống.
- Environment: Điều kiện môi trường khi sự kiện xảy ra.
- Artifact: Thành phần kiến trúc bị tác động.
- Response: Phản ứng của hệ thống.
- Response Measure: Chỉ số dùng để đánh giá kết quả.

## 3. Kịch bản 1 – Performance

**ID:** ATAM-01

**Tên:** Xử lý truy vấn đồng thời.

| Thành phần | Mô tả |
| --- | --- |
| Source | Bác sĩ và nhân viên y tế |
| Stimulus | Nhiều người gửi câu hỏi tra cứu cùng lúc |
| Environment | Hệ thống hoạt động bình thường, dưới 100 kết nối đồng thời |
| Artifact | Backend API, RAG Service, Qdrant, LLM |
| Response | Hệ thống tiếp nhận, tìm kiếm và trả kết quả |
| Response Measure | TTFT mục tiêu dưới 1,5 giây |

**Ưu tiên:** Cao.

**Rủi ro:** Khi nhiều truy vấn cùng gọi LLM, GPU có thể quá tải và thời gian phản hồi tăng.

**Giải pháp:** Sử dụng caching, tối ưu truy xuất Qdrant và dynamic batching phù hợp với tài nguyên GPU.

## 4. Kịch bản 2 – Security

**ID:** ATAM-02

**Tên:** Ngăn chặn truy cập tài liệu trái phép.

| Thành phần | Mô tả |
| --- | --- |
| Source | Người dùng không có quyền hoặc kẻ tấn công |
| Stimulus | Gửi yêu cầu truy cập tài liệu chuyên môn không được phép |
| Environment | Hệ thống đang hoạt động bình thường |
| Artifact | Backend API, Authorization Service, Retrieval Service |
| Response | Hệ thống kiểm tra quyền và từ chối truy cập trái phép |
| Response Measure | 0% tài liệu trái phép được tiết lộ trong các trường hợp kiểm thử |

**Ưu tiên:** Rất cao.

**Rủi ro:** Nếu chỉ kiểm tra quyền sau khi truy xuất hoặc trong Agent, tài liệu nhạy cảm có thể bị đưa vào context không hợp lệ.

**Giải pháp:** Backend xác thực danh tính, kiểm tra quyền và áp dụng bộ lọc quyền truy cập trước khi tài liệu được đưa vào context.

## 5. Kịch bản 3 – Availability

**ID:** ATAM-03

**Tên:** LLM chính mất kết nối.

| Thành phần | Mô tả |
| --- | --- |
| Source | Internal LLM chính |
| Stimulus | LLM chính mất kết nối hoặc không phản hồi |
| Environment | Hệ thống đang phục vụ truy vấn |
| Artifact | LLM Client, Circuit Breaker, Fallback LLM |
| Response | Hệ thống phát hiện lỗi và chuyển sang mô hình dự phòng |
| Response Measure | Chuyển sang mô hình dự phòng trong tối đa 5 giây |

**Ưu tiên:** Rất cao.

**Rủi ro:** Nếu không có timeout và Circuit Breaker, các yêu cầu có thể bị treo và ảnh hưởng Backend.

**Giải pháp:** Áp dụng timeout, Circuit Breaker và Fallback LLM nội bộ.

## 6. Kịch bản 4 – Privacy

**ID:** ATAM-04

**Tên:** Bảo vệ thông tin bệnh nhân khi sử dụng Multi-Agent.

| Thành phần | Mô tả |
| --- | --- |
| Source | Bác sĩ gửi câu hỏi chứa thông tin bệnh nhân |
| Stimulus | Agent xử lý câu hỏi và chuyển dữ liệu giữa các thành phần |
| Environment | Hệ thống hoạt động trong mạng nội bộ bệnh viện |
| Artifact | Backend, Agent Orchestrator, PII Redactor, LLM |
| Response | Kiểm soát dữ liệu và che thông tin cá nhân không cần thiết |
| Response Measure | Không có dữ liệu bệnh nhân trái phép được gửi ra ngoài phạm vi cho phép |

**Ưu tiên:** Rất cao.

**Rủi ro:** Agent có thể truyền dữ liệu nhạy cảm không cần thiết cho Agent khác hoặc ghi vào log.

**Giải pháp:** Kiểm soát dữ liệu đầu vào và đầu ra của Agent, sử dụng PII Redactor và giới hạn dữ liệu được phép truyền.

## 7. Bảng tổng hợp kết quả ATAM

| ID | Quality Attribute | Priority | Main Risk |
| --- | --- | --- | --- |
| ATAM-01 | Performance | High | GPU quá tải |
| ATAM-02 | Security | Very High | Truy cập trái phép |
| ATAM-03 | Availability | Very High | LLM mất kết nối |
| ATAM-04 | Privacy | Very High | Rò rỉ dữ liệu bệnh nhân |

## 8. Kết luận

Qua bốn kịch bản ATAM, nhóm xác định Security, Privacy và Availability là những thuộc tính cần được bảo vệ nghiêm ngặt.

Performance cũng cần được kiểm thử trong điều kiện nhiều người sử dụng đồng thời.

Các kịch bản này là cơ sở để nhóm xác định Risk Themes và xây dựng Guardrails nhằm kiểm soát hoạt động của Multi-Agent trong IMRS.
