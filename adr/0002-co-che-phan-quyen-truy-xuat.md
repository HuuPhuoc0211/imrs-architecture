# ADR-002: Lựa chọn cơ chế phân quyền truy xuất tài liệu trong IMRS

## 1. Status

Accepted

## 2. Context

Hệ thống IMRS lưu trữ hai nhóm tài liệu chính:

- Clinical Protocols: Phác đồ chuyên môn dành cho bác sĩ.
- Patient Guidance: Tài liệu hướng dẫn dành cho bệnh nhân.

Hệ thống có hai nhóm người dùng chính:

- Doctor: Được phép truy cập Clinical Protocols và Patient Guidance.
- Patient: Chỉ được phép truy cập Patient Guidance.

Do tài liệu y tế có tính nhạy cảm, hệ thống phải kiểm tra quyền truy cập trước khi sử dụng nội dung tài liệu để tạo câu trả lời bằng LLM.

Nhóm xem xét ba phương án:

- Pre-filter: Lọc tài liệu theo quyền trước khi truy xuất.
- Post-filter: Truy xuất trước rồi mới lọc quyền.
- Separate Collection: Tách các nhóm tài liệu thành những collection riêng.

## 3. Decision

Chọn phương án **Pre-filter** để kiểm soát quyền truy cập tài liệu.

Trước khi truy vấn Vector Database, hệ thống xác thực người dùng và xác định role ở phía máy chủ.

Sau đó, VectorDBConnector sử dụng role đã xác thực để lọc metadata `allowed_role` ngay trong quá trình tìm kiếm vector.

Quy tắc truy cập:

| User Role | Clinical Protocols | Patient Guidance |
| --- | --- | --- |
| Doctor | Allowed | Allowed |
| Patient | Denied | Allowed |

Ví dụ:

- Bác sĩ chỉ nhận được các tài liệu được phép dành cho bác sĩ.
- Bệnh nhân chỉ nhận được các tài liệu hướng dẫn dành cho bệnh nhân.

Hệ thống không tin tưởng role do client tự gửi lên mà phải sử dụng thông tin đã được xác thực ở phía máy chủ.

## 4. Alternatives Considered

### 4.1 Pre-filter

**Ưu điểm:**

- Lọc quyền truy cập ngay trong truy vấn tìm kiếm.
- Hạn chế tài liệu không được phép xuất hiện trong kết quả truy xuất.
- Phù hợp với việc sử dụng metadata `allowed_role`.

**Nhược điểm:**

- Cần thiết kế metadata và điều kiện lọc chính xác.
- Phải đồng bộ chính sách phân quyền giữa hệ thống xác thực và Vector Database.

### 4.2 Post-filter

**Ưu điểm:**

- Có thể triển khai đơn giản trong một số hệ thống tìm kiếm.
- Tách biệt bước tìm kiếm và bước kiểm tra quyền.

**Nhược điểm:**

- Tài liệu không được phép có thể xuất hiện trong kết quả truy xuất trung gian.
- Sau khi lọc, số lượng tài liệu hợp lệ có thể ít hơn số lượng top-k yêu cầu.

**Lý do không chọn:** Không ưu tiên phương án này vì yêu cầu bảo mật của IMRS cần giới hạn tài liệu ngay trong quá trình truy xuất, trước khi chuyển nội dung đến LLM.

### 4.3 Separate Collection

**Ưu điểm:**

- Có thể phân tách dữ liệu theo nhóm người dùng.
- Dễ tổ chức dữ liệu theo từng loại tài liệu.

**Nhược điểm:**

- Cần quản lý nhiều collection.
- Có thể gây trùng lặp dữ liệu nếu một tài liệu được phép dùng cho nhiều nhóm.
- Khó quản lý khi chính sách phân quyền thay đổi.

**Lý do không chọn:** Pre-filter linh hoạt hơn khi hệ thống cần mở rộng loại người dùng và chính sách truy cập.

## 5. Consequences

### Positive Consequences

- Hạn chế nguy cơ truy xuất tài liệu trái phép.
- Hỗ trợ phân quyền theo vai trò người dùng.
- Dễ dàng quản lý quyền truy cập thông qua metadata.
- Phù hợp với yêu cầu bảo mật dữ liệu y tế.

### Negative Consequences

- Cần duy trì metadata phân quyền chính xác cho từng tài liệu.
- Nếu cấu hình sai `allowed_role`, người dùng có thể không tìm thấy tài liệu hợp lệ hoặc có nguy cơ được truy xuất nhầm tài liệu.
- Cần kiểm thử các trường hợp truy cập trái phép và kiểm tra quyền ở phía máy chủ.

### Student Evaluation

Nhóm lựa chọn Pre-filter vì đây là phương án phù hợp với yêu cầu bảo mật của hệ thống IMRS. Tuy nhiên, Pre-filter không tự đảm bảo an toàn tuyệt đối. Hệ thống vẫn cần xác thực người dùng, kiểm tra quyền ở backend và kiểm thử các trường hợp truy cập trái phép.

## 6. References

- Qdrant Filtering: <https://qdrant.tech/documentation/concepts/filtering/>
- Qdrant Payload: <https://qdrant.tech/documentation/concepts/payload/>
