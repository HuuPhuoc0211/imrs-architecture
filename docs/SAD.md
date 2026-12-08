# Software Architecture Document (SAD)

## Intelligent Medical Record System (IMRS)

> **Trạng thái:** Bản nháp — đang kiểm tra và hoàn thiện  
> **Phiên bản tài liệu:** 0.1  
> **Cơ sở:** Sản phẩm Lab 1–6 của dự án IMRS  
> **Nguyên tắc:** Mọi khẳng định và số liệu trong tài liệu phải có nguồn truy vết. Nội dung chưa được xác minh được đánh dấu `[CẦN BỔ SUNG]`.

## Executive Summary

[CẦN BỔ SUNG: Viết bản tóm tắt tối đa một trang dành cho Ban giám đốc bệnh viện. Nêu mục tiêu, lợi ích, rủi ro chính, chi phí và tiến độ dựa trên ràng buộc đã có.]

## 1. Introduction and Goals

### 1.1. Purpose

Tài liệu Software Architecture Document (SAD) mô tả kiến trúc phần mềm của Intelligent Medical Record System (IMRS). Tài liệu được xây dựng để thống nhất cách hiểu về phạm vi hệ thống, các thành phần chính, luồng xử lý, quyết định kiến trúc và các yêu cầu chất lượng.

Đối tượng sử dụng tài liệu gồm nhóm phát triển, người đánh giá kiến trúc, nhân viên phụ trách vận hành và các bên liên quan của bệnh viện.

### 1.2. System Overview

IMRS là hệ thống hỗ trợ tra cứu tài liệu y tế nội bộ bằng kiến trúc Retrieval-Augmented Generation (RAG). Hệ thống sử dụng kho tài liệu PDF của bệnh viện, truy xuất các đoạn nội dung phù hợp với câu hỏi và cung cấp câu trả lời có trích dẫn nguồn.

Kho tài liệu gồm các phác đồ chuyên môn dành cho nhân viên y tế và tài liệu hướng dẫn dành cho bệnh nhân. Việc truy xuất tài liệu phải tuân theo quyền truy cập của người dùng.

### 1.3. Quality Goals

Các mục tiêu chất lượng quan trọng được xác định trong yêu cầu dự án:

| Mục tiêu | Yêu cầu |
| --- | --- |
| Hiệu năng | TTFT nhỏ hơn 1,5 giây khi có dưới 100 kết nối đồng thời |
| Bảo mật | Ngăn chặn việc tiết lộ dữ liệu trái phép; mục tiêu là 0% tiết lộ trái phép |
| Khả dụng | Khi mất kết nối với LLM chính, chuyển sang mô hình dự phòng trong vòng 5 giây và không làm ứng dụng chính bị sập |
| Riêng tư | Dữ liệu được xử lý trong phạm vi mạng nội bộ bệnh viện |
| Khả năng bảo trì | Có thể thay thế mô hình embedding và cập nhật các thành phần AI mà không phải thiết kế lại toàn bộ hệ thống |

<!-- SV sửa: Các mục tiêu chất lượng được lấy từ mô tả dự án và yêu cầu Lab 7. Chưa bổ sung số liệu kiểm thử thực tế; các con số trên là mục tiêu/yêu cầu thiết kế. -->

## 2. Architecture Constraints

Các ràng buộc dưới đây giới hạn những phương án kiến trúc có thể lựa chọn cho IMRS.

| Nhóm | Ràng buộc |
| --- | --- |
| Dữ liệu | Hệ thống xử lý khoảng 5.000 tài liệu PDF nội bộ |
| Hạ tầng | Hệ thống phải triển khai trong mạng nội bộ bệnh viện |
| Phần cứng AI | Máy chủ AI sử dụng NVIDIA RTX 4090 với 24GB VRAM |
| Ngân sách | Tổng ngân sách dự án không vượt quá 15.000 USD |
| Tiến độ | Thời gian dự án là 4 tháng, bao gồm kiểm thử lâm sàng |
| Hiệu năng | TTFT nhỏ hơn 1,5 giây khi có dưới 100 kết nối đồng thời |
| Khả dụng | Khi LLM chính mất kết nối, hệ thống cần chuyển sang mô hình dự phòng trong vòng 5 giây |
| Bảo mật | Cần kiểm soát quyền truy cập và ngăn chặn việc tiết lộ dữ liệu trái phép |

Các ràng buộc về ngân sách, thời gian và phần cứng là giới hạn thiết kế, không phải kết quả đã được xác nhận qua triển khai thực tế.

<!-- SV sửa: Phân biệt rõ ràng giữa ràng buộc của đề bài và kết quả đo kiểm. -->

## 3. System Scope and Context

### 3.1. Business Context

IMRS hỗ trợ người dùng tra cứu thông tin trong kho tài liệu y tế nội bộ. Người dùng gửi câu hỏi thông qua hệ thống; IMRS tìm các đoạn tài liệu phù hợp, áp dụng kiểm soát quyền truy cập và tạo câu trả lời có trích dẫn nguồn.

Hệ thống phục vụ hai nhóm nội dung chính:

- Phác đồ chuyên môn dành cho nhân viên y tế.
- Tài liệu hướng dẫn dành cho bệnh nhân.

IMRS hỗ trợ việc tìm kiếm và tổng hợp thông tin từ tài liệu. Hệ thống không thay thế trách nhiệm chuyên môn của nhân viên y tế.

### 3.2. Technical Context

IMRS gồm các thành phần xử lý giao diện và yêu cầu người dùng, xác thực và phân quyền, truy xuất tài liệu, embedding, Vector Database và LLM. Các thành phần AI được triển khai trong môi trường mạng nội bộ theo ràng buộc của dự án.

Luồng truy vấn tổng quát:

1. Người dùng gửi câu hỏi.
2. Backend xác thực người dùng và kiểm tra quyền truy cập.
3. RAG Pipeline tìm kiếm các đoạn tài liệu liên quan.
4. Hệ thống lọc kết quả theo quyền truy cập.
5. LLM tạo câu trả lời dựa trên ngữ cảnh được truy xuất.
6. Hệ thống kiểm tra câu trả lời và nguồn trích dẫn trước khi trả kết quả.

**Sơ đồ:** C4 Level 1 – System Context  
![C4 Level 1 – System Context](../lab5/images/C4_Level1_System_Context.png)

<!-- SV sửa: Mô tả phạm vi và luồng xử lý ở mức tổng quan; tên thành phần cần được đối chiếu với sơ đồ C4 đã tạo trong Lab 5. -->

## 4. Solution Strategy

IMRS sử dụng kiến trúc Modular RAG kết hợp Multi-Agent có kiểm soát. Các thành phần được chia theo trách nhiệm để hỗ trợ bảo trì, kiểm thử và thay đổi từng phần của hệ thống.

Các định hướng chính:

- **RAG:** Truy xuất tài liệu liên quan trước khi tạo câu trả lời, nhằm cung cấp ngữ cảnh và nguồn trích dẫn cho LLM.
- **Vector Database:** Sử dụng Qdrant làm kho vector tự quản lý trong môi trường nội bộ. Quyết định được ghi nhận trong ADR-0001.
- **Phân quyền:** Áp dụng kiểm tra quyền truy cập trước khi trả kết quả truy xuất. Quyết định được ghi nhận trong ADR-0002.
- **Dynamic Batching:** Sử dụng batching để tối ưu việc xử lý yêu cầu AI. Cấu hình cụ thể cần được xác nhận qua kiểm thử; quyết định được ghi nhận trong ADR-0003.
- **Fallback:** Khi LLM chính mất kết nối, hệ thống chuyển sang mô hình dự phòng theo yêu cầu khả dụng của dự án.
- **Multi-Agent có kiểm soát:** Các agent có nhiệm vụ giới hạn; quyền xác thực và phân quyền vẫn thuộc backend, không giao quyền quyết định truy cập cho agent.

<!-- SV sửa: Các chiến lược được tổng hợp từ Lab 4–6 và các ADR hiện có. Không xem cấu hình batching hay hiệu năng là kết quả đo khi chưa có báo cáo kiểm thử. -->

## 5. Building Block View

### 5.1. System Overview

IMRS là hệ thống hỗ trợ tra cứu tài liệu y tế nội bộ. Ở mức tổng quan, người dùng gửi yêu cầu đến hệ thống; hệ thống xác thực quyền truy cập, truy xuất tài liệu phù hợp và tạo câu trả lời có trích dẫn.

**Sơ đồ:** C4 Level 1 – System Context  
![C4 Level 1 – System Context](../lab5/images/C4_Level1_System_Context.png)

### 5.2. Container View

Ở mức container, kiến trúc được phân chia thành các phần đảm nhiệm giao diện, xử lý nghiệp vụ, truy xuất tài liệu và các dịch vụ AI. Các container cụ thể và mối quan hệ giữa chúng được thể hiện trong sơ đồ C4 Level 2.

**Sơ đồ:** C4 Level 2 – Container  
![C4 Level 2 – Container](../lab5/images/C4_Level2_Container.png)

### 5.3. Component View

Ở mức component, hệ thống được chia thành các thành phần nhỏ hơn để xử lý những trách nhiệm như tiếp nhận truy vấn, kiểm tra quyền, truy xuất ngữ cảnh, tạo câu trả lời và kiểm tra kết quả.

Tên chính thức của từng component và quan hệ phụ thuộc phải khớp với sơ đồ C4 Level 3 của Lab 5.

**Sơ đồ:** C4 Level 3 – Component  
![C4 Level 3 – Component](../lab5/images/C4_Level3_Component.png)

<!-- SV sửa: Phần mô tả được giữ ở mức khái quát cho đến khi đối chiếu tên container và component chính xác trong các sơ đồ C4. -->

## 6. Runtime View

### 6.1. RAG Query Flow

Khi người dùng gửi câu hỏi, hệ thống kiểm tra danh tính và quyền truy cập trước khi truy xuất tài liệu. RAG Pipeline tạo embedding cho truy vấn, tìm kiếm các đoạn tài liệu liên quan trong Vector Database và áp dụng bộ lọc quyền truy cập.

Các đoạn tài liệu được chọn làm ngữ cảnh cho LLM. Sau khi tạo câu trả lời, hệ thống kiểm tra nội dung và trích dẫn trước khi trả kết quả cho người dùng.

**Sơ đồ:** RAG Sequence Diagram  
![RAG Sequence Diagram](../lab4/images/rag-sequence-diagram.png)

### 6.2. LLM Failure Handling

Khi LLM chính không khả dụng, hệ thống kích hoạt cơ chế dự phòng để chuyển yêu cầu sang mô hình backup. Luồng xử lý cần ghi nhận sự cố và bảo đảm ứng dụng chính tiếp tục hoạt động.

Thời gian chuyển sang mô hình dự phòng là một yêu cầu thiết kế của dự án; cần có kiểm thử để xác nhận hệ thống đáp ứng yêu cầu này.

**Sơ đồ:** LLM Failure Sequence  
![LLM Failure Sequence](../lab5/images/LLM_Failure_Sequence.png)

<!-- SV sửa: Phân biệt yêu cầu chuyển dự phòng trong 5 giây với kết quả thực tế; chỉ kết luận đạt yêu cầu sau khi có bằng chứng kiểm thử. -->

## 7. Deployment View

IMRS được thiết kế để triển khai trong mạng nội bộ bệnh viện. Các thành phần ứng dụng, dữ liệu và AI cần được bố trí phù hợp với ràng buộc bảo vệ dữ liệu và tài nguyên phần cứng của dự án.

Sơ đồ triển khai của Lab 5 thể hiện các node triển khai và cách các thành phần kết nối với nhau. Tên node, vị trí triển khai và các kết nối phải được giữ nhất quán với sơ đồ.

**Sơ đồ:** IMRS Deployment View  
![IMRS Deployment View](../lab5/images/IMRS_Deployment_View.png)

<!-- SV sửa: Mô tả triển khai ở mức kiến trúc; không bổ sung thông tin mạng, cổng hoặc cấu hình máy chủ nếu chưa có trong sơ đồ hoặc tài liệu Lab. -->

## 8. Crosscutting Concepts

### 8.1. Security and Privacy

IMRS xử lý tài liệu y tế nội bộ, vì vậy quyền truy cập phải được kiểm tra ở backend trước khi trả dữ liệu. Nội dung truy xuất từ tài liệu được xem là dữ liệu đầu vào không đáng tin cậy, không phải chỉ thị có quyền thay đổi chính sách bảo mật.

Các nguyên tắc bảo vệ chính:

- Xác thực người dùng trước khi xử lý yêu cầu.
- Áp dụng phân quyền theo vai trò và quyền truy cập tài liệu.
- Lọc kết quả truy xuất theo quyền người dùng trước khi đưa vào ngữ cảnh LLM.
- Không để agent tự cấp hoặc mở rộng quyền truy cập.
- Kiểm tra đầu ra và nguồn trích dẫn trước khi trả câu trả lời.
- Ghi log các sự kiện bảo mật cần thiết, đồng thời tránh ghi dữ liệu bệnh nhân không cần thiết vào log.

### 8.2. LLMOps

LLMOps là khung vận hành các thành phần AI trong IMRS, bao gồm quản lý phiên bản, đánh giá trước triển khai, triển khai có kiểm soát, giám sát runtime, phát hiện suy giảm chất lượng và rollback.

#### 8.2.1. Quản lý phiên bản

Phiên bản prompt, cấu hình RAG và mã xử lý được quản lý bằng Git. Mỗi phiên bản cần có mã định danh và liên kết đến thay đổi tương ứng.

Phiên bản mô hình được ghi nhận trong Model Registry hoặc một danh mục phiên bản nội bộ. Hồ sơ phiên bản cần lưu tên mô hình, phiên bản, cấu hình liên quan, ngày tạo và kết quả đánh giá.

Mỗi lần phát hành cần lưu lại bộ phiên bản đã triển khai, bao gồm model, prompt, cấu hình RAG và chỉ mục tài liệu. Khi bản mới gặp sự cố, nhóm vận hành có thể khôi phục bộ phiên bản ổn định trước đó.

#### 8.2.2. Golden set và đánh giá trước triển khai

Golden set là bộ câu hỏi chuẩn dùng để so sánh chất lượng giữa các phiên bản. Bộ này cần có các nhóm:

- Câu hỏi tra cứu phác đồ chuyên môn.
- Câu hỏi về tài liệu hướng dẫn bệnh nhân.
- Câu hỏi không có câu trả lời trong tài liệu.
- Câu hỏi ngoài phạm vi hệ thống.
- Câu hỏi có nguy cơ truy cập tài liệu không được phép.
- Câu hỏi kiểm tra khả năng trích dẫn đúng nguồn.

Các chỉ số đánh giá gồm:

- Tỷ lệ câu trả lời có trích dẫn đúng.
- Tỷ lệ câu trả lời được hỗ trợ bởi tài liệu truy xuất.
- Tỷ lệ từ chối đúng với câu hỏi ngoài phạm vi hoặc không đủ bằng chứng.
- Tỷ lệ truy xuất tài liệu phù hợp.
- Tỷ lệ tiết lộ dữ liệu trái phép.

Không triển khai phiên bản mới nếu kết quả đánh giá thấp hơn ngưỡng đã được phê duyệt hoặc có lỗi bảo mật nghiêm trọng. Ngưỡng định lượng chính thức cần được thống nhất với bên phụ trách chuyên môn và bảo mật trước khi đưa vào vận hành.

#### 8.2.3. Triển khai và rollback

Phiên bản mới được triển khai theo từng giai đoạn (canary) thay vì thay thế ngay toàn bộ phiên bản đang chạy. Trong giai đoạn canary, hệ thống theo dõi hiệu năng, lỗi, tỷ lệ fallback và phản hồi của người dùng.

Nếu phát hiện lỗi nghiêm trọng, suy giảm chất lượng hoặc vi phạm yêu cầu bảo mật, người vận hành có thể dừng triển khai và rollback về bộ phiên bản ổn định trước đó. Việc rollback cần khôi phục đồng bộ phiên bản model, prompt và cấu hình RAG đã phát hành.

#### 8.2.4. Giám sát runtime

Các chỉ số vận hành được theo dõi gồm:

| Chỉ số | Mục đích |
| --- | --- |
| TTFT | Theo dõi thời gian chờ đến token đầu tiên |
| Độ trễ p95 | Theo dõi độ trễ của phần lớn yêu cầu |
| Tỷ lệ fallback | Phát hiện tình trạng LLM chính thường xuyên gặp sự cố |
| Tỷ lệ lỗi truy vấn | Phát hiện lỗi trong xử lý yêu cầu |
| Số bước trung bình của agent | Phát hiện luồng agent dài hoặc bất thường |
| Phản hồi tiêu cực của bác sĩ | Theo dõi dấu hiệu suy giảm chất lượng |
| Tỷ lệ trích dẫn không hợp lệ | Phát hiện câu trả lời thiếu nguồn hỗ trợ |

Ngưỡng cảnh báo phải được cấu hình dựa trên yêu cầu đã thống nhất và kết quả đo kiểm. Mục tiêu TTFT nhỏ hơn 1,5 giây và chuyển fallback trong vòng 5 giây là yêu cầu thiết kế của dự án, không phải số liệu đã được xác nhận qua vận hành.

#### 8.2.5. Phát hiện Data Drift và vòng phản hồi

Ở mức thiết kế, hệ thống có thể so sánh phân phối dữ liệu truy vấn hiện tại với giai đoạn tham chiếu. Ví dụ, hệ thống so sánh độ dài câu hỏi hoặc phân phối chủ đề câu hỏi. Với dữ liệu số như độ dài câu hỏi, có thể sử dụng kiểm định Kolmogorov–Smirnov (K-S) để phát hiện sự khác biệt giữa hai phân phối.

Kết quả phát hiện drift không tự động chứng minh mô hình đã suy giảm chất lượng. Khi có tín hiệu drift, nhóm vận hành cần:

1. Kiểm tra log và xác định dữ liệu hoặc chủ đề thay đổi.
2. Đánh giá xem thay đổi có ảnh hưởng đến chất lượng truy xuất hoặc câu trả lời không.
3. Nếu cần, cập nhật chỉ mục RAG, điều chỉnh prompt hoặc đánh giá lại mô hình.
4. Chạy lại golden set trước khi phát hành thay đổi.
5. Triển khai có kiểm soát và tiếp tục giám sát.

Các thay đổi phiên bản, kết quả đánh giá, quyết định phê duyệt, sự kiện rollback và kết quả giám sát cần được ghi lại để phục vụ audit.

**Phê duyệt:** Việc phát hành phiên bản mới cần có người phụ trách được chỉ định phê duyệt. Vai trò và quy trình phê duyệt cụ thể cần được xác nhận với bệnh viện.

<!-- SV sửa: Đây là thiết kế LLMOps ở mức kiến trúc. Các ngưỡng vận hành ngoài yêu cầu đã nêu trong đề bài chưa được xác nhận bằng kiểm thử hoặc phê duyệt lâm sàng. -->

### 8.3. LLMOps Lifecycle Diagram

Sơ đồ mô tả quy trình quản lý phiên bản Model, Prompt và cấu hình RAG. Mọi thay đổi cần được đánh giá trước khi triển khai. Nếu phát hiện lỗi nghiêm trọng, hệ thống thực hiện rollback về phiên bản ổn định.

```mermaid
flowchart TD
    A["Thay đổi Model / Prompt / cấu hình RAG"] --> B["Đăng ký phiên bản"]
    B --> C["Đánh giá offline bằng Golden Set"]
    C -->|Không đạt| A
    C -->|Đạt| D["Người phụ trách kiểm tra và phê duyệt"]
    D -->|Từ chối| A
    D -->|Chấp thuận| E["Triển khai Canary"]
    E --> F["Giám sát hệ thống"]
    F --> G["Kiểm tra chất lượng và Data Drift"]
    G --> H{"Có dấu hiệu suy giảm?"}
    H -->|Không| F
    H -->|Có| I["Ghi Audit Log và gửi cảnh báo"]
    I --> J{"Lỗi nghiêm trọng?"}
    J -->|Có| K["Rollback phiên bản ổn định"]
    J -->|Không| L["Phân tích và điều chỉnh"]
    K --> F
    L --> B
```

**Giải thích quy trình:**

1. **Đăng ký phiên bản:** Lưu phiên bản Model, Prompt và cấu hình RAG để có thể truy vết.
2. **Đánh giá offline:** Chạy Golden Set để kiểm tra chất lượng câu trả lời, trích dẫn và phân quyền.
3. **Phê duyệt:** Người phụ trách xem xét kết quả trước khi triển khai.
4. **Canary:** Triển khai thử nghiệm có kiểm soát trước khi áp dụng rộng rãi.
5. **Giám sát:** Theo dõi TTFT, p95, tỷ lệ fallback, phản hồi người dùng và dấu hiệu Data Drift.
6. **Audit và rollback:** Ghi nhận sự kiện; nếu lỗi nghiêm trọng thì quay lại phiên bản ổn định.

<!-- SV sửa: Cần kiểm chứng các ngưỡng giám sát và quy trình phê duyệt trong giai đoạn triển khai thực tế. -->

## 9. Architecture Decisions

Các quyết định kiến trúc được quản lý bằng Architecture Decision Records (ADR). Mỗi ADR cần ghi rõ bối cảnh, phương án được cân nhắc, quyết định và hệ quả.

| ADR | Quyết định | Trạng thái |
| --- | --- | --- |
| ADR-0001 | Lựa chọn Qdrant làm Vector Database | Đã có trong repository |
| ADR-0002 | Cơ chế phân quyền truy cập tài liệu | Đã có trong repository |
| ADR-0003 | Cấu hình Dynamic Batching | Đã có trong repository |
| ADR-0004 | Quản lý phiên bản model/prompt và rollback trong LLMOps | Cần tạo và rà soát |

ADR-0004 đã được xây dựng ở mức đề xuất (Proposed). Nội dung cần được rà soát và phê duyệt trước khi áp dụng vào môi trường thực tế. Bảng này chỉ tóm tắt các quyết định kiến trúc, không thay thế nội dung chi tiết trong các file ADR gốc.

## 10. Quality Requirements

Các yêu cầu chất lượng được lấy từ yêu cầu dự án và được đánh giá thêm qua Utility Tree và ATAM Scenarios của Lab 6.

| Thuộc tính | Yêu cầu hoặc mục tiêu |
| --- | --- |
| Hiệu năng | TTFT nhỏ hơn 1,5 giây khi có dưới 100 kết nối đồng thời |
| Bảo mật | Ngăn chặn tiết lộ dữ liệu trái phép; mục tiêu 0% tiết lộ trái phép |
| Khả dụng | Chuyển sang mô hình dự phòng trong vòng 5 giây khi LLM chính mất kết nối |
| Riêng tư | Xử lý dữ liệu trong phạm vi mạng nội bộ bệnh viện |
| Khả năng bảo trì | Cho phép thay thế hoặc cập nhật thành phần AI có kiểm soát |
| Khả năng kiểm thử | Có golden set và quy trình đánh giá trước triển khai |

Các yêu cầu trên là mục tiêu thiết kế. Kết luận về mức độ đáp ứng phải dựa trên kết quả kiểm thử hoặc bằng chứng vận hành.

## 11. Risks and Technical Debt

| ID | Rủi ro | Hướng xử lý |
| --- | --- | --- |
| RT-01 | Truy cập trái phép hoặc lộ dữ liệu y tế | Kiểm tra quyền ở backend, lọc trước khi trả kết quả và kiểm thử bảo mật |
| RT-02 | Prompt injection từ câu hỏi hoặc tài liệu | Xem nội dung truy xuất là dữ liệu không đáng tin cậy; áp dụng guardrails và kiểm tra đầu ra |
| RT-03 | Không đạt yêu cầu hiệu năng | Đo TTFT, độ trễ, throughput và tài nguyên GPU; điều chỉnh batching dựa trên kết quả |
| RT-04 | Thiếu tài nguyên GPU | Theo dõi VRAM và mức sử dụng GPU; kiểm thử tải trước triển khai |
| RT-05 | LLM chính mất kết nối | Có mô hình dự phòng, giám sát lỗi và kiểm thử thời gian chuyển đổi |
| RT-06 | Câu trả lời sai hoặc thiếu căn cứ | Yêu cầu trích dẫn, đánh giá bằng golden set và có người chuyên môn kiểm tra |

Các nội dung cần tiếp tục hoàn thiện gồm: xác nhận ngưỡng cảnh báo LLMOps, đo kiểm hiệu năng trên hạ tầng dự kiến, thống nhất quy trình phê duyệt phát hành và hoàn thiện ADR-0004.

<!-- SV sửa: Rủi ro được tổng hợp từ Lab 6. Hướng xử lý mô tả ở mức thiết kế; mức độ giảm thiểu cần được xác nhận bằng kiểm thử. -->

## 12. Glossary

| Thuật ngữ | Định nghĩa |
| --- | --- |
| IMRS | Intelligent Medical Record System |
| SAD | Software Architecture Document |
| arc42 | Khung mẫu dùng để tổ chức tài liệu kiến trúc phần mềm |
| ASR | Architecturally Significant Requirement |
| ADR | Architecture Decision Record |
| RAG | Retrieval-Augmented Generation |
| LLM | Large Language Model |
| LLMOps | Quản lý và vận hành các thành phần AI/LLM |
| Golden set | Bộ câu hỏi chuẩn dùng để đánh giá hệ thống |
| Canary deployment | Triển khai thử nghiệm trên một phần lưu lượng trước khi mở rộng |
| Rollback | Khôi phục về phiên bản ổn định trước đó |
| Data drift | Sự thay đổi trong phân phối dữ liệu theo thời gian |
| TTFT | Time to First Token |
| PII | Personally Identifiable Information |
| Vector Database | Cơ sở dữ liệu hỗ trợ lưu trữ và tìm kiếm vector |
| Embedding | Biểu diễn dữ liệu thành vector số |
| Prompt injection | Cách đưa chỉ thị không tin cậy nhằm tác động đến hành vi của mô hình |
| p95 latency | Mức độ trễ mà 95% yêu cầu có thời gian xử lý bằng hoặc thấp hơn |
| K-S test | Kiểm định Kolmogorov–Smirnov dùng để so sánh phân phối dữ liệu |

<!-- SV sửa: Thuật ngữ được chuẩn hóa để dùng nhất quán trong các mục SAD. -->

## 13. Traceability Matrix

Ma trận truy vết liên kết yêu cầu kiến trúc quan trọng (ASR) với quyết định kiến trúc, thành phần chịu trách nhiệm và sơ đồ minh họa.

| ASR | Nguồn | ADR liên quan | Thành phần liên quan | Sơ đồ / minh chứng |
| --- | --- | --- | --- | --- |
| Hiệu năng: TTFT nhỏ hơn 1,5 giây khi có dưới 100 kết nối đồng thời | Lab 1 | ADR-0003 | RAG Pipeline, Embedding Model, LLM | Lab 5 Capacity Estimation; C4 Level 2–3 |
| Bảo mật: ngăn chặn tiết lộ dữ liệu trái phép | Lab 1 | ADR-0002 | Backend, Security Layer, Retrieval Pipeline | C4 Level 3; Multi-Agent Guardrails |
| Khả dụng: chuyển sang mô hình dự phòng trong vòng 5 giây khi LLM chính mất kết nối | Lab 1 | ADR-0004 | LLM, Fallback Model | LLM Failure Sequence |
| Riêng tư: xử lý dữ liệu trong mạng nội bộ bệnh viện | Lab 1 | ADR-0002, ADR-0004 | Backend, Vector Database, LLM | Deployment View |
| Khả năng bảo trì: quản lý và thay thế phiên bản thành phần AI | Lab 1, Lab 6 | ADR-0004 | Model Registry, Prompt Registry, RAG Pipeline | LLMOps Lifecycle |
| Kiểm soát chất lượng AI trước triển khai | Lab 7 | ADR-0004 | Golden Set, Evaluation Pipeline | LLMOps Lifecycle |

### Nhận xét ma trận truy vết

Ma trận cho thấy các yêu cầu quan trọng của IMRS được liên kết với những quyết định và thành phần kiến trúc tương ứng. ADR-0001 hỗ trợ lựa chọn công nghệ lưu trữ vector; ADR-0002 giải quyết kiểm soát truy cập; ADR-0003 hỗ trợ tối ưu hiệu năng; ADR-0004 định hướng quản lý vòng đời các thành phần AI.

Các liên kết sơ đồ cần được đối chiếu với tên component thực tế trong các file PlantUML của Lab 2, Lab 4 và Lab 5 trước khi chốt bản SAD.

<!-- SV sửa: Bổ sung ADR-0004 và liên kết các yêu cầu chất lượng với quyết định kiến trúc. Các liên kết cần được kiểm tra lại với sơ đồ gốc. -->

## Appendix A. Review and Change Log

| Phiên bản | Thay đổi                          | Người kiểm tra |
|-----------|-----------------------------------|----------------|
| 0.1       | Tạo khung SAD và ma trận truy vết | [CẦN BỔ SUNG]  |

<!-- SV sửa: Các mục trong bản nháp được đối chiếu với sản phẩm Lab 1–6 trước khi hoàn thiện. Các nội dung chưa có bằng chứng được giữ dấu [CẦN BỔ SUNG], không tự suy đoán. -->
