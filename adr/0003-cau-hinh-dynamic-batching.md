# ADR 0003: Cấu hình Dynamic Batching cho RAG Assistant

## 1. Status

Accepted – Được chấp nhận.

## 2. Context

Hệ thống Intelligent Medical Record System (IMRS) tích hợp RAG Assistant để hỗ trợ bác sĩ và bệnh nhân tra cứu thông tin từ khoảng 5.000 tài liệu PDF nội bộ.

Hệ thống cần đáp ứng dưới 100 kết nối đồng thời và thời gian nhận token đầu tiên (TTFT) nhỏ hơn 1,5 giây.

Nếu xử lý từng yêu cầu riêng lẻ, GPU có thể chưa được tận dụng hiệu quả khi có nhiều người dùng truy cập cùng lúc.

Vì vậy, hệ thống cần lựa chọn cơ chế xử lý nhiều yêu cầu nhằm cân bằng giữa thông lượng và độ trễ.

## 3. Decision Drivers

- Tối ưu khả năng sử dụng GPU NVIDIA RTX 4090 24GB.
- Hỗ trợ nhiều yêu cầu đồng thời.
- Hạn chế thời gian chờ của người dùng.
- Đảm bảo TTFT nhỏ hơn 1,5 giây.
- Không làm ảnh hưởng đến cơ chế phân quyền và bảo mật dữ liệu y tế.

## 4. Considered Options

### Option 1: Không sử dụng Batching

Mỗi yêu cầu được gửi đến LLM và xử lý riêng biệt.

**Ưu điểm:**

- Cấu trúc đơn giản.
- Không cần quản lý batch queue.
- Phù hợp khi số lượng yêu cầu thấp.

**Nhược điểm:**

- Có thể sử dụng GPU chưa hiệu quả.
- Khả năng xử lý nhiều yêu cầu đồng thời bị hạn chế.

### Option 2: Fixed Batching

Hệ thống gom đủ một số lượng yêu cầu cố định rồi mới gửi đến GPU.

**Ưu điểm:**

- Dễ triển khai.
- Có thể tăng thông lượng.

**Nhược điểm:**

- Người dùng phải chờ đủ số lượng yêu cầu.
- Có thể làm tăng độ trễ khi lượng truy cập thấp.

### Option 3: Dynamic Batching

Hệ thống tự động gom các yêu cầu trong một khoảng thời gian ngắn hoặc đến khi đạt giới hạn batch size.

**Ưu điểm:**

- Cân bằng giữa độ trễ và thông lượng.
- Tận dụng GPU tốt hơn khi có nhiều yêu cầu.
- Có thể điều chỉnh kích thước batch linh hoạt.

**Nhược điểm:**

- Cần quản lý hàng đợi.
- Cần kiểm thử và điều chỉnh cấu hình.

## 5. Decision

Chọn **Dynamic Batching** cho thành phần LLM Inference của IMRS.

Cấu hình ban đầu dùng để thử nghiệm:

- Batch Size: thử nghiệm lần lượt 1, 4 và 8.
- Có giới hạn thời gian chờ trong hàng đợi.
- Ưu tiên không để yêu cầu chờ quá lâu chỉ để gom batch.
- Theo dõi TTFT, Throughput, GPU Utilization và VRAM Usage.

Các giá trị trên là cấu hình thử nghiệm, cần được xác nhận bằng benchmark thực tế.

## 6. Consequences

### Positive Consequences

- Có khả năng tăng thông lượng khi nhiều người dùng truy cập.
- Tận dụng tài nguyên GPU hiệu quả hơn.
- Linh hoạt điều chỉnh theo lưu lượng yêu cầu.

### Negative Consequences

- Tăng độ phức tạp trong quản lý hàng đợi.
- Có thể tăng thời gian chờ nếu cấu hình batching không phù hợp.
- Cần kiểm thử nhiều cấu hình để tìm ra phương án tối ưu.

## 7. Security Considerations

Dynamic Batching chỉ thực hiện gom các yêu cầu đã được xác thực và kiểm tra quyền truy cập.

Mỗi yêu cầu phải giữ nguyên thông tin người dùng và phạm vi quyền truy cập. Không được dùng chung ngữ cảnh hoặc kết quả truy xuất giữa những người dùng không có cùng quyền truy cập.

## 8. Validation

Thực hiện kiểm thử với Batch Size 1, 4 và 8.

Ghi nhận các chỉ số:

- TTFT.
- Throughput.
- GPU Utilization.
- VRAM Usage.
- Error Rate.

Chọn cấu hình đáp ứng yêu cầu hiệu năng mà không làm ảnh hưởng đến bảo mật và tính chính xác của kết quả.
