# ADR-001: Lựa chọn Vector Database cho hệ thống IMRS

## 1. Status

Accepted

## 2. Context

Hệ thống Intelligent Medical Record System (IMRS) cần xây dựng chức năng RAG để hỗ trợ bác sĩ tra cứu thông tin từ khoảng 5.000 tài liệu PDF nội bộ.

Sau khi xử lý tài liệu, hệ thống cần lưu trữ các vector embedding cùng metadata để phục vụ tìm kiếm ngữ nghĩa (Semantic Search).

Vector Database cần đáp ứng các yêu cầu:

- Hỗ trợ tìm kiếm vector bằng Cosine Similarity.
- Lưu trữ metadata của tài liệu.
- Hỗ trợ lọc tài liệu theo quyền truy cập người dùng.
- Có thể triển khai bên trong mạng nội bộ bệnh viện.
- Không gửi dữ liệu y tế ra Internet.
- Có khả năng mở rộng và bảo trì.

## 3. Decision

Chọn **Qdrant** làm Vector Database cho hệ thống IMRS.

Qdrant được triển khai theo mô hình self-hosted bên trong mạng nội bộ bệnh viện.

Các vector embedding được lưu cùng metadata như:

- `document_id`
- `document_type`
- `allowed_role`
- `source_file`

Khi bác sĩ gửi câu hỏi, hệ thống thực hiện tìm kiếm vector và lọc tài liệu theo quyền đã được xác thực ở phía máy chủ.

## 4. Alternatives Considered

### 4.1 Qdrant

**Ưu điểm:**

- Hỗ trợ tìm kiếm vector hiệu quả.
- Hỗ trợ lọc dữ liệu bằng metadata.
- Có thể triển khai nội bộ.
- Phù hợp với kiến trúc RAG.

**Nhược điểm:**

- Cần quản lý và bảo trì một dịch vụ riêng.
- Cần cấu hình backup và giám sát hoạt động.

### 4.2 PostgreSQL with pgvector

**Ưu điểm:**

- Có thể lưu vector cùng dữ liệu quan hệ.
- Tận dụng hệ thống PostgreSQL hiện có.
- Hỗ trợ tìm kiếm vector và điều kiện lọc.

**Nhược điểm:**

- Cần quản lý hiệu năng truy vấn vector và chỉ mục khi dữ liệu tăng.
- Có thể làm tăng tải trên hệ thống cơ sở dữ liệu đang phục vụ nghiệp vụ chính.

**Lý do không chọn:** Ưu tiên tách riêng chức năng tìm kiếm vector để dễ quản lý và tối ưu độc lập.

### 4.3 Managed Cloud Vector Database

**Ưu điểm:**

- Giảm công việc quản trị hạ tầng.
- Có khả năng mở rộng dịch vụ.

**Nhược điểm:**

- Phụ thuộc vào nhà cung cấp bên ngoài.
- Có nguy cơ không đáp ứng yêu cầu bảo mật nếu dữ liệu y tế được gửi ra dịch vụ cloud bên ngoài mạng nội bộ.

**Lý do không chọn:** Không phù hợp với yêu cầu bảo mật và triển khai nội bộ của bệnh viện.

## 5. Consequences

### Positive Consequences

- Đáp ứng chức năng lưu trữ và tìm kiếm vector cho RAG.
- Hỗ trợ lọc tài liệu dựa trên metadata và quyền truy cập.
- Có thể triển khai trong mạng nội bộ.
- Tách biệt việc tìm kiếm vector khỏi cơ sở dữ liệu nghiệp vụ.

### Negative Consequences

- Bệnh viện phải quản lý thêm một dịch vụ cơ sở dữ liệu.
- Cần xây dựng quy trình backup, monitoring và phục hồi dữ liệu.
- Nhóm phát triển cần tìm hiểu cách vận hành và tối ưu Qdrant.

### Student Evaluation

Qdrant được lựa chọn vì phù hợp với yêu cầu tìm kiếm ngữ nghĩa, lọc metadata và triển khai nội bộ. Tuy nhiên, nhóm cần kiểm thử hiệu năng thực tế với dữ liệu và phần cứng của bệnh viện trước khi triển khai chính thức.

## 6. References

- Qdrant Documentation: <https://qdrant.tech/documentation/>
- Qdrant Filtering: <https://qdrant.tech/documentation/concepts/filtering/>
- pgvector: <https://github.com/pgvector/pgvector>
