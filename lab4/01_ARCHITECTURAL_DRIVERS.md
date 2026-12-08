# LAB 4 – ARCHITECTURAL DRIVERS ANALYSIS

## 1. Introduction

The purpose of this task is to identify the architectural drivers for the RAG subsystem of the Intelligent Medical Record System (IMRS).

The architectural drivers are divided into three groups: functional requirements, quality attributes, and constraints.

## 2. Architectural Drivers Table

| ID | Group | Description | Related ASR / Constraint from Lab 1 | Priority | Source |
| --- | --- | --- | --- | --- | --- |
| FR-01 | Functional | Ingest and manage approximately 5,000 internal PDF documents. | RAG feature context | High | AI đề xuất – giữ nguyên |
| FR-02 | Functional | Extract text, split documents into chunks, and generate embeddings. | RAG feature context | High | AI đề xuất – giữ nguyên |
| FR-03 | Functional | Retrieve relevant document chunks using Cosine Similarity. | RAG feature context | High | AI đề xuất – giữ nguyên |
| FR-04 | Functional | Filter document access according to user roles: doctors and patients. | ASR Security | Very High | AI đề xuất – giữ nguyên |
| FR-05 | Functional | Generate answers with citations from retrieved source documents. | RAG feature context | High | AI đề xuất – giữ nguyên |
| QA-01 | Quality Attribute | Achieve TTFT below 1.5 seconds under 100 concurrent connections. | ASR Performance | Very High | AI đề xuất – giữ nguyên |
| QA-02 | Quality Attribute | Detect, log, and block unauthorized access without disclosing patient data. | ASR Security | Very High | AI đề xuất – giữ nguyên |
| QA-03 | Quality Attribute | Allow the embedding model to be replaced without redesigning the entire RAG subsystem. | Modifiability | High | AI đề xuất – SV sửa |
| QA-04 | Quality Attribute | Switch to an offline backup model within 5 seconds when the internal LLM connection fails, without crashing the main application. | ASR Availability | High | AI đề xuất – giữ nguyên |
| C-01 | Constraint | All patient data and AI processing must remain inside the hospital network. | Technical constraint | Very High | AI đề xuất – giữ nguyên |
| C-02 | Constraint | Use the available NVIDIA RTX 4090 GPU with 24GB VRAM. | Technical constraint | High | AI đề xuất – giữ nguyên |
| C-03 | Constraint | The project budget must not exceed 15,000 USD and completion with clinical testing must be within 4 months. | Business constraints | High | AI đề xuất – giữ nguyên |

## 3. Evaluation

The architectural drivers cover the main functional requirements, quality attributes, and technical and business constraints of the RAG subsystem.

Security and data privacy are very important because the system processes sensitive medical information. Performance is also important because doctors need to receive answers quickly.

The architecture should support embedding model replacement to make future maintenance easier.

All data processing must remain inside the hospital network to satisfy the system constraints.

## 4. Conclusion

The identified architectural drivers provide the foundation for comparing architectural design alternatives in the next task.

## Nhiệm vụ 2. So sánh phương án thiết kế và kiểm chứng

### 2.1. Tiêu chí đánh giá

Các phương án được đánh giá dựa trên 6 tiêu chí liên quan trực tiếp đến Architectural Drivers của hệ thống IMRS:

- **Độ trễ (Latency):** Khả năng đáp ứng yêu cầu truy vấn nhanh, đặc biệt là ASR TTFT dưới 1,5 giây khi có dưới 100 kết nối đồng thời.
- **Bảo mật (Security):** Khả năng bảo vệ dữ liệu y tế và ngăn người dùng truy cập tài liệu không thuộc quyền hạn.
- **Chi phí (Cost):** Mức độ phù hợp với ngân sách tối đa 15.000 USD.
- **Độ phức tạp vận hành (Operational Complexity):** Công sức cài đặt, cấu hình, giám sát, sao lưu và bảo trì.
- **Khả năng thay thế (Modifiability):** Khả năng thay đổi hoặc nâng cấp công nghệ mà không phải thiết kế lại toàn bộ hệ thống.
- **Mức phù hợp với ràng buộc (Constraint Fit):** Khả năng đáp ứng yêu cầu dữ liệu phải nằm trong mạng nội bộ bệnh viện, sử dụng hạ tầng hiện có và hoàn thành trong 4 tháng.

### 2.2. D1 – Lựa chọn kho lưu trữ vector

| Tiêu chí | Qdrant tự triển khai nội bộ | pgvector trên PostgreSQL sẵn có | Vector DB cloud managed |
| --- | --- | --- | --- |
| Độ trễ | Có thể tối ưu riêng cho truy vấn vector; cần kiểm thử trên hạ tầng thực tế | Thuận lợi khi dữ liệu và nghiệp vụ đã nằm trong PostgreSQL; hiệu năng phụ thuộc cấu hình và chỉ mục | Có thể có độ trễ mạng khi kết nối ra ngoài; phụ thuộc nhà cung cấp và vị trí dịch vụ |
| Bảo mật | Dữ liệu có thể lưu trong mạng nội bộ; phải cấu hình xác thực, mã hóa và giới hạn truy cập | Có thể tận dụng cơ chế bảo mật và phân quyền của PostgreSQL hiện có | Dữ liệu được gửi tới hạ tầng nhà cung cấp nếu sử dụng dịch vụ cloud bên ngoài |
| Chi phí | Có chi phí máy chủ, lưu trữ và nhân lực vận hành; phần mềm có thể tự triển khai | Có lợi thế nếu bệnh viện đã có PostgreSQL, giảm nhu cầu vận hành thêm một hệ quản trị riêng | Có chi phí dịch vụ định kỳ, phụ thuộc gói và mức sử dụng |
| Độ phức tạp vận hành | Phải triển khai, giám sát, sao lưu và bảo trì Qdrant riêng | Ít thành phần mới nếu đội ngũ đã quen PostgreSQL | Ít công sức quản trị hạ tầng hơn, nhưng phụ thuộc cấu hình và dịch vụ của nhà cung cấp |
| Khả năng thay thế | Có thể tách lớp kết nối vector database để thay thế về sau | Có thể thay thế thông qua lớp truy cập dữ liệu, nhưng cần xử lý khác biệt về kiểu dữ liệu và truy vấn | Có nguy cơ phụ thuộc API và tính năng riêng của nhà cung cấp |
| Phù hợp ràng buộc | **Phù hợp** nếu triển khai và lưu trữ hoàn toàn trong mạng bệnh viện | **Phù hợp** nếu PostgreSQL được triển khai nội bộ | **Không phù hợp** nếu dữ liệu hoặc nội dung tài liệu phải gửi ra cloud bên ngoài |

**Đánh giá và lựa chọn:** Chọn Qdrant tự triển khai nội bộ. Qdrant hỗ trợ lưu vector cùng payload và cho phép lọc theo metadata trong truy vấn. Phương án này đáp ứng tốt yêu cầu tìm kiếm vector và giữ dữ liệu trong mạng nội bộ. Nhược điểm là nhóm phải tự quản trị dịch vụ, cấu hình bảo mật, sao lưu và giám sát.

pgvector là phương án thay thế hợp lý nếu bệnh viện muốn tận dụng PostgreSQL sẵn có. Tuy nhiên, cần kiểm thử hiệu năng trên dữ liệu thực tế trước khi quyết định. Dịch vụ vector DB cloud bên ngoài bị loại vì có nguy cơ vi phạm ràng buộc dữ liệu không được rời mạng nội bộ.

### 2.3. D2 – Lựa chọn dịch vụ embedding

| Tiêu chí | Mô hình embedding mã nguồn mở chạy nội bộ | API embedding của nhà cung cấp cloud |
| --- | --- | --- |
| Độ trễ | Không cần gửi yêu cầu qua Internet; tốc độ phụ thuộc GPU, mô hình và tải hệ thống | Phụ thuộc kết nối mạng, thời gian phản hồi API và giới hạn dịch vụ |
| Bảo mật | Nội dung tài liệu và câu hỏi có thể được xử lý trong mạng nội bộ | Nội dung gửi lên API bên ngoài có thể rời khỏi mạng bệnh viện |
| Chi phí | Có chi phí phần cứng và vận hành; có thể tận dụng hạ tầng GPU hiện có | Có thể tính phí theo lượng văn bản hoặc số lần gọi API |
| Độ phức tạp vận hành | Phải cài đặt mô hình, thư viện, quản lý phiên bản và tài nguyên GPU | Dễ tích hợp hơn nhưng cần quản lý API key, kết nối mạng và hạn mức sử dụng |
| Khả năng thay thế | Có thể đóng gói thành một dịch vụ embedding riêng và thay mô hình thông qua cấu hình, nhưng cần xử lý lại vector khi đổi không gian embedding | Có thể đổi nhà cung cấp nếu có lớp trung gian, nhưng có thể phụ thuộc định dạng API |
| Phù hợp ràng buộc | **Phù hợp** nếu mô hình và dữ liệu được xử lý hoàn toàn nội bộ | **Không phù hợp** nếu phải gửi nội dung tài liệu hoặc câu hỏi y tế ra ngoài |

**Đánh giá và lựa chọn:** Chọn mô hình embedding mã nguồn mở đa ngôn ngữ chạy nội bộ. Phương án này phù hợp với yêu cầu bảo mật và ràng buộc dữ liệu của IMRS. Có thể sử dụng một mô hình hỗ trợ tiếng Việt và đánh giá chất lượng trên tập câu hỏi, tài liệu y tế mẫu trước khi triển khai.

Cần lưu ý rằng khi thay đổi mô hình embedding, hệ thống có thể phải tạo lại vector cho kho tài liệu để bảo đảm vector tài liệu và vector câu hỏi nằm trong cùng không gian biểu diễn. Vì vậy, nên thiết kế một lớp `EmbeddingService` độc lập để dễ thay thế mô hình.

### 2.4. D3 – Lựa chọn cơ chế phân quyền truy xuất

| Tiêu chí | Pre-filter – lọc metadata trong truy vấn vector | Post-filter – lọc sau khi truy xuất | Tách collection riêng theo vai trò |
| --- | --- | --- | --- |
| Độ trễ | Có thể giảm số kết quả không hợp lệ cần xử lý; hiệu năng phụ thuộc cách lập chỉ mục và bộ lọc | Có thể phải truy xuất thêm rồi mới loại kết quả không có quyền | Có thể truy vấn trực tiếp collection phù hợp nhưng phải quản lý nhiều collection |
| Bảo mật | Tốt hơn nếu backend xác định quyền và áp dụng bộ lọc trước khi trả kết quả | Rủi ro cao hơn vì kết quả chưa được kiểm tra quyền đã đi qua tầng ứng dụng | Có thể cô lập dữ liệu theo vai trò tốt hơn, nhưng phải kiểm soát việc gán dữ liệu vào collection |
| Chi phí | Không cần nhân bản toàn bộ dữ liệu theo từng vai trò | Cần xử lý và loại bỏ kết quả không hợp lệ sau truy xuất | Có thể phát sinh chi phí lưu trữ và đồng bộ dữ liệu |
| Độ phức tạp vận hành | Cần thiết kế metadata và bộ lọc quyền chính xác | Luồng xử lý ban đầu đơn giản nhưng phải xử lý trường hợp thiếu kết quả sau khi lọc | Phức tạp hơn khi thêm vai trò, thay đổi quyền hoặc cập nhật tài liệu |
| Khả năng thay thế | Có thể thay đổi quy tắc lọc ở tầng truy vấn nếu metadata được thiết kế rõ ràng | Có thể thay đổi logic lọc ở tầng ứng dụng | Khó thay đổi hơn khi số lượng vai trò và collection tăng |
| Phù hợp ràng buộc | **Phù hợp và được chọn** nếu kiểm tra quyền ở backend trước khi truy vấn | **Không khuyến nghị** cho tài liệu y tế nhạy cảm | Có thể dùng khi cần cô lập dữ liệu mạnh, nhưng tăng công sức quản lý |

**Đánh giá và lựa chọn:** Chọn pre-filter. Backend phải xác định vai trò người dùng từ phiên đăng nhập đã được xác thực, sau đó tạo điều kiện lọc metadata trước khi thực hiện truy vấn vector.

Ví dụ:

- Bác sĩ được truy xuất tài liệu `clinical_protocol` và `patient_guidance`.
- Bệnh nhân chỉ được truy xuất tài liệu `patient_guidance`.

Không được lấy `role` do người dùng tự gửi từ trình duyệt làm căn cứ phân quyền. Quyền phải được kiểm tra ở phía máy chủ.

Tách collection riêng theo vai trò là phương án có thể cân nhắc nếu hệ thống cần mức cô lập cao hơn. Tuy nhiên, với phạm vi hiện tại, cách này làm tăng công sức quản lý collection và đồng bộ dữ liệu.

### 2.5. Kết luận lựa chọn kiến trúc

| Điểm quyết định | Phương án được chọn | Lý do chính |
| --- | --- | --- |
| D1 – Kho lưu trữ vector | Qdrant tự triển khai nội bộ | Hỗ trợ tìm kiếm vector và lọc metadata, đồng thời có thể triển khai trong mạng bệnh viện |
| D2 – Dịch vụ embedding | Mô hình mã nguồn mở đa ngôn ngữ chạy nội bộ | Không phải gửi nội dung tài liệu y tế ra dịch vụ bên ngoài |
| D3 – Phân quyền truy xuất | Pre-filter | Loại tài liệu không có quyền ngay trong bước truy vấn, giảm nguy cơ dữ liệu không hợp lệ đi tiếp đến LLM |

Như vậy, kiến trúc được chọn ưu tiên bảo mật dữ liệu y tế và tuân thủ ràng buộc mạng nội bộ. Hiệu năng thực tế của Qdrant và mô hình embedding vẫn cần được kiểm thử trên hạ tầng NVIDIA RTX 4090 và dữ liệu mẫu trước khi triển khai chính thức.

### 2.6. Kiểm chứng các khẳng định kỹ thuật

| STT | Khẳng định cần kiểm chứng | Nguồn kiểm chứng | Kết quả | Nhận xét |
| --- | --- | --- | --- | --- |
| 1 | Qdrant hỗ trợ lọc theo payload/metadata trong quá trình tìm kiếm vector | Tài liệu chính thức Qdrant – Filtering | **Đúng** | Qdrant cho phép đặt điều kiện lọc trên payload khi tìm kiếm hoặc truy xuất điểm dữ liệu |
| 2 | pgvector hỗ trợ tìm kiếm vector kết hợp điều kiện `WHERE` | README chính thức của pgvector | **Đúng** | README có ví dụ truy vấn vector kết hợp `WHERE category_id = ...` |
| 3 | Với chỉ mục gần đúng HNSW của pgvector, điều kiện lọc có thể được áp dụng sau khi quét chỉ mục và làm kết quả trả về ít hơn số lượng yêu cầu | README chính thức của pgvector – Filtering | **Đúng** | Tài liệu mô tả trường hợp chỉ một phần kết quả vượt qua điều kiện lọc và giới thiệu iterative index scans để quét thêm |
| 4 | Sentence Transformers hỗ trợ các mô hình embedding đa ngôn ngữ | Tài liệu Sentence Transformers | **Đúng** | Tài liệu giới thiệu các mô hình pretrained hỗ trợ hơn 100 ngôn ngữ; cần chọn và đánh giá mô hình phù hợp với tiếng Việt và tài liệu y tế |

### 2.7. Nhận diện phương án vi phạm ràng buộc PII

Phương án sử dụng API embedding hoặc vector database cloud bên ngoài có thể vi phạm ràng buộc PII nếu nội dung tài liệu, câu hỏi hoặc dữ liệu nhận dạng bệnh nhân được gửi ra khỏi mạng nội bộ bệnh viện.

Vì vậy, không chọn các dịch vụ cloud bên ngoài cho luồng xử lý dữ liệu y tế trong phạm vi kiến trúc này. Nếu muốn sử dụng dịch vụ cloud trong tương lai, cần có đánh giá bảo mật, pháp lý và phê duyệt riêng; không được mặc định rằng dữ liệu đã an toàn chỉ vì nhà cung cấp có cam kết bảo mật.

### 2.8. Giải thích pre-filter và post-filter

**Vì sao pre-filter an toàn hơn post-filter?**

Pre-filter thực hiện điều kiện phân quyền ngay trong truy vấn vector. Ví dụ, khi bệnh nhân đặt câu hỏi, backend xác định người dùng là bệnh nhân và chỉ cho phép truy xuất các tài liệu có metadata `allowed_role = patient`.

Nhờ vậy, các tài liệu chỉ dành cho bác sĩ không được đưa vào tập kết quả truy xuất. Điều này phù hợp với chiến thuật bảo mật Authorize Actors vì quyền truy cập được kiểm tra trước khi dữ liệu được trả về cho các bước xử lý tiếp theo.

Ngược lại, post-filter thực hiện truy xuất trước rồi mới kiểm tra quyền. Khi đó, hệ thống có thể đã nhận được những đoạn tài liệu mà người dùng không được phép xem. Nếu xử lý sai, các đoạn này có thể tiếp tục được đưa vào prompt của LLM hoặc xuất hiện trong câu trả lời. Vì vậy, post-filter có rủi ro bảo mật cao hơn.

**Vì sao post-filter có thể trả về ít hơn k kết quả?**

Giả sử hệ thống yêu cầu lấy 5 đoạn tài liệu gần nhất (`k = 5`). Vector database trả về 5 đoạn, nhưng trong đó có 2 đoạn chỉ dành cho bác sĩ. Nếu người truy vấn là bệnh nhân, hệ thống phải loại bỏ 2 đoạn này sau khi truy xuất. Kết quả cuối cùng chỉ còn 3 đoạn hợp lệ, ít hơn 5 đoạn ban đầu.

Do đó, post-filter có thể làm giảm số lượng kết quả cuối cùng. Muốn đủ k kết quả hợp lệ, hệ thống phải truy xuất thêm hoặc tăng số lượng ứng viên ban đầu, nhưng việc này có thể làm tăng thời gian xử lý.

### 2.9. Hạn chế của AI và cách xử lý

Khi sử dụng AI để đề xuất phương án kiến trúc, cần kiểm tra xem AI có tự phát hiện rủi ro vi phạm ràng buộc PII hay không. Không nên mặc định rằng phương án cloud luôn phù hợp chỉ vì có ưu điểm về khả năng quản trị hoặc mở rộng.

Trong báo cáo này, phương án cloud được đánh dấu là không phù hợp nếu phải gửi dữ liệu y tế ra ngoài mạng bệnh viện. Đây là điều kiện cần được kiểm tra riêng, không thể chỉ dựa vào bảng so sánh ưu và nhược điểm chung.

### 2.10. Tài liệu tham khảo kỹ thuật

1. Qdrant Documentation – Filtering: <https://qdrant.tech/documentation/search/filtering/>
2. Qdrant Documentation – Installation: <https://qdrant.tech/documentation/operations/installation/>
3. pgvector – Official README: <https://github.com/pgvector/pgvector>
4. Sentence Transformers – Official Documentation: <https://www.sbert.net/README.html>
