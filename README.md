# Intelligent Medical Record System (IMRS)

## Software Architecture Design Project

## 1. Giới thiệu dự án

**Intelligent Medical Record System (IMRS)** là hệ thống quản lý hồ sơ bệnh án thông minh, tích hợp trí tuệ nhân tạo (AI) nhằm hỗ trợ nhân viên y tế tra cứu thông tin và phác đồ điều trị từ kho tài liệu nội bộ của bệnh viện.

Hệ thống tích hợp kiến trúc **Retrieval-Augmented Generation (RAG)** để tìm kiếm thông tin trong khoảng 5.000 tài liệu PDF nội bộ, sau đó sử dụng mô hình ngôn ngữ lớn (LLM) để tạo câu trả lời dựa trên những tài liệu được truy xuất.

Hệ thống hướng đến việc bảo vệ dữ liệu y tế, kiểm soát quyền truy cập và đảm bảo khả năng hoạt động ổn định trong môi trường mạng nội bộ bệnh viện.

## 2. Mục tiêu hệ thống

- Hỗ trợ bác sĩ tra cứu phác đồ chuyên môn.
- Hỗ trợ người dùng tra cứu tài liệu hướng dẫn dành cho bệnh nhân.
- Tìm kiếm thông tin bằng kiến trúc RAG.
- Cung cấp câu trả lời có trích dẫn nguồn tài liệu.
- Phân quyền truy cập theo vai trò người dùng.
- Bảo vệ dữ liệu y tế và thông tin bệnh nhân.
- Hỗ trợ mô hình AI dự phòng khi mô hình chính gặp sự cố.

## 3. Phạm vi và ràng buộc

| Nội dung | Yêu cầu |
| --- | --- |
| Kho tài liệu | Khoảng 5.000 tài liệu PDF nội bộ |
| Môi trường triển khai | Mạng nội bộ bệnh viện |
| GPU | NVIDIA RTX 4090 24GB |
| Ngân sách | Tối đa 15.000 USD |
| Thời gian dự án | 4 tháng, bao gồm kiểm thử lâm sàng |
| Số kết nối đồng thời | Dưới 100 kết nối |
| TTFT | Nhỏ hơn 1,5 giây |
| Chuyển sang mô hình dự phòng | Trong vòng 5 giây |
| Bảo mật | Không để lộ dữ liệu trái phép |

## 4. Kiến trúc tổng quan

Hệ thống sử dụng kiến trúc Modular RAG kết hợp Multi-Agent có kiểm soát.

### 4.1. Quy trình xử lý tài liệu

1. Tiếp nhận tài liệu PDF nội bộ.
2. Trích xuất nội dung văn bản.
3. Chia văn bản thành các đoạn nhỏ (Chunking).
4. Tạo vector embedding.
5. Lưu vector và metadata vào Vector Database.
6. Sử dụng metadata để hỗ trợ lọc tài liệu theo quyền truy cập.

### 4.2. Quy trình truy vấn

1. Người dùng gửi câu hỏi.
2. Hệ thống xác thực và kiểm tra quyền truy cập.
3. Tạo embedding cho câu hỏi.
4. Truy xuất các đoạn tài liệu phù hợp.
5. Lọc kết quả theo quyền người dùng.
6. Đưa ngữ cảnh vào LLM để tạo câu trả lời.
7. Kiểm tra nội dung và nguồn trích dẫn.
8. Trả kết quả cho người dùng.

### 4.3. Các thành phần chính

- **Frontend:** Giao diện tương tác với người dùng.
- **Backend:** Xử lý nghiệp vụ và xác thực.
- **RAG Pipeline:** Quản lý quá trình truy xuất và tạo câu trả lời.
- **Embedding Model:** Chuyển văn bản thành vector.
- **Vector Database:** Lưu trữ và tìm kiếm vector.
- **LLM:** Sinh câu trả lời dựa trên ngữ cảnh.
- **Security Layer:** Kiểm soát quyền truy cập và bảo vệ dữ liệu.
- **Fallback Model:** Mô hình dự phòng khi LLM chính gặp sự cố.

## 5. Nội dung các bài Lab

### Lab 1 – Architectural Foundation

Tập trung xác định bối cảnh, mục tiêu, phạm vi và các yêu cầu cơ bản của hệ thống IMRS.

File chính: `lab1/LAB1_REPORT.md`

### Lab 2 – Architectural Views and Design

Xây dựng các góc nhìn kiến trúc, mô hình dữ liệu, phân lớp và thiết kế các thành phần của hệ thống.

Các sơ đồ:

- Data Model
- Layered View
- MVC ViewModel
- Record Parser Class

File chính: `lab2/LAB2_DIAGRAMS.md`

### Lab 3 – Dynamic Architecture

Mô tả hành vi và luồng tương tác của hệ thống thông qua các sơ đồ động.

Các sơ đồ:

- Component and Connector View
- Audio Sequence Diagram

File chính: `lab3/LAB3_DYNAMIC.md`

### Lab 4 – RAG Architecture Design

Phân tích các Architectural Drivers và thiết kế kiến trúc RAG cho hệ thống IMRS.

Nội dung chính:

- Xác định Architectural Drivers.
- Thiết kế kiến trúc RAG.
- Mô tả quy trình truy xuất tài liệu.
- Thiết kế trình tự xử lý truy vấn.
- Lựa chọn Vector Database.
- Xây dựng cơ chế phân quyền truy cập.

Các sơ đồ:

- RAG Architecture
- RAG Sequence Diagram

File chính:

- `lab4/01_ARCHITECTURAL_DRIVERS.md`
- `lab4/LAB4_RAG_DESIGN.md`

### Lab 5 – Architectural Tactics and C4 Model

Áp dụng các chiến thuật kiến trúc để đáp ứng yêu cầu chất lượng của hệ thống.

Nội dung chính:

- Mapping Architectural Tactics.
- C4 Level 1 – System Context.
- C4 Level 2 – Container.
- C4 Level 3 – Component.
- Deployment View.
- LLM Failure Sequence.
- Capacity Estimation.

File chính:

- `lab5/01_TACTICS_MAPPING.md`
- `lab5/02_C4_DIAGRAMS.md`
- `lab5/03_CAPACITY_ESTIMATION.md`

### Lab 6 – Architecture Evaluation and Improvement

Đánh giá kiến trúc, phân tích rủi ro và đề xuất cải tiến cho hệ thống IMRS.

Nội dung chính:

- So sánh các phương án kiến trúc.
- Xây dựng Utility Tree.
- Phân tích ATAM Scenarios.
- Xác định Risk Themes.
- Thiết kế Multi-Agent Guardrails.
- So sánh kiến trúc Before và After.
- Đánh giá vai trò của con người và AI.

File chính:

- `lab6/01_ARCHITECTURAL_APPROACHES.md`
- `lab6/02_UTILITY_TREE.md`
- `lab6/03_ATAM_SCENARIOS.md`
- `lab6/04_RISK_THEMES.md`
- `lab6/05_MULTI_AGENT_GUARDRAILS.md`
- `lab6/06_BEFORE_AFTER_ARCHITECTURE.md`
- `lab6/07_HUMAN_AI_EVALUATION.md`
- `lab6/08_LAB6_REPORT.md`

## 6. Cấu trúc thư mục dự án

```text
imrs-architecture/
│
├── README.md
├── AI_LOG.md
├── context-pack.md
│
├── adr/
│   ├── 0001-chon-vector-database.md
│   ├── 0002-co-che-phan-quyen-truy-cap.md
│   └── 0003-cau-hinh-dynamic-batching.md
│
├── docs/
│
├── lab1/
│   └── LAB1_REPORT.md
│
├── lab2/
│   ├── LAB2_DIAGRAMS.md
│   ├── data-model.puml
│   ├── layered-view.puml
│   ├── MVC_ViewModel.puml
│   ├── record-parser-class.puml
│   └── images/
│
├── lab3/
│   ├── LAB3_DYNAMIC.md
│   ├── cc-view.puml
│   ├── sequence-audio.puml
│   └── images/
│
├── lab4/
│   ├── 01_ARCHITECTURAL_DRIVERS.md
│   ├── LAB4_RAG_DESIGN.md
│   ├── images/
│   └── puml/
│
├── lab5/
│   ├── 01_TACTICS_MAPPING.md
│   ├── 02_C4_DIAGRAMS.md
│   ├── 03_CAPACITY_ESTIMATION.md
│   ├── images/
│   └── puml/
│
└── lab6/
    ├── 01_ARCHITECTURAL_APPROACHES.md
    ├── 02_UTILITY_TREE.md
    ├── 03_ATAM_SCENARIOS.md
    ├── 04_RISK_THEMES.md
    ├── 05_MULTI_AGENT_GUARDRAILS.md
    ├── 06_BEFORE_AFTER_ARCHITECTURE.md
    ├── 07_HUMAN_AI_EVALUATION.md
    ├── 08_LAB6_REPORT.md
    ├── images/
    └── puml/
```

## 7. Architecture Decision Records (ADR)

Các quyết định kiến trúc quan trọng được ghi lại trong thư mục `adr/`.

| ADR | Quyết định |
| --- | --- |
| ADR-0001 | Lựa chọn Qdrant làm Vector Database |
| ADR-0002 | Sử dụng cơ chế phân quyền truy cập trước khi trả kết quả truy xuất |
| ADR-0003 | Sử dụng Dynamic Batching để tối ưu xử lý truy vấn |

Mỗi ADR trình bày bối cảnh, các phương án được cân nhắc, quyết định lựa chọn và lý do lựa chọn.

## 8. Sơ đồ kiến trúc

Các sơ đồ được thiết kế bằng PlantUML. File nguồn `.puml` được lưu trong thư mục `puml/`, còn hình ảnh xuất ra `.png` được lưu trong thư mục `images/` của từng Lab.

Có thể mở file `.puml` bằng PlantUML để chỉnh sửa hoặc xuất lại hình ảnh khi cần thiết.

## 9. Nhật ký sử dụng AI

File `AI_LOG.md` ghi lại quá trình sử dụng AI trong các bài Lab, bao gồm:

- Công cụ được sử dụng.
- Mục đích sử dụng.
- Nội dung yêu cầu AI hỗ trợ.
- Kết quả do AI đề xuất.
- Đánh giá của sinh viên.
- Những nội dung được chỉnh sửa và hoàn thiện.

Các quyết định kiến trúc cuối cùng được xem xét và đánh giá dựa trên yêu cầu của hệ thống, không phụ thuộc hoàn toàn vào kết quả do AI tạo ra.

## 10. Kết luận

Dự án IMRS tập trung xây dựng một kiến trúc phần mềm có khả năng tích hợp AI để hỗ trợ tra cứu tài liệu y tế nội bộ.

Thông qua các bài Lab từ 1 đến 6, dự án lần lượt thực hiện phân tích yêu cầu, thiết kế các góc nhìn kiến trúc, xây dựng kiến trúc RAG, áp dụng chiến thuật kiến trúc, mô hình hóa bằng C4 và đánh giá kiến trúc bằng ATAM.

Kết quả hướng đến một hệ thống có khả năng bảo vệ dữ liệu, kiểm soát quyền truy cập, xử lý truy vấn hiệu quả và duy trì hoạt động khi mô hình AI chính gặp sự cố.

---

**Project:** Intelligent Medical Record System (IMRS)  
**Subject:** Software Architecture  
**Documentation:** Markdown  
**Diagram Tool:** PlantUML  
**Architecture Approach:** Modular RAG with Controlled Multi-Agent
