# LAB 6 – ARCHITECTURAL APPROACHES

## 1. Giới thiệu

Trong hệ thống Intelligent Medical Record System (IMRS), chức năng RAG được sử dụng để hỗ trợ bác sĩ tra cứu thông tin y khoa từ khoảng 5.000 tài liệu PDF nội bộ.

Ở các Lab trước, nhóm đã thiết kế kiến trúc RAG sử dụng Qdrant để lưu trữ vector và LLM nội bộ để tạo câu trả lời. Trong Lab 6, nhóm tiếp tục đánh giá các phương án kiến trúc nhằm lựa chọn cách tổ chức hệ thống phù hợp với yêu cầu về hiệu năng, bảo mật, khả năng mở rộng và độ tin cậy.

## 2. Các phương án kiến trúc

### 2.1. Phương án 1 – Monolithic RAG

Toàn bộ chức năng xử lý câu hỏi, tìm kiếm tài liệu, kiểm tra quyền truy cập và gọi LLM được triển khai trong một ứng dụng Backend.

**Ưu điểm:**

- Cấu trúc đơn giản.
- Dễ phát triển và triển khai ban đầu.
- Chi phí vận hành thấp.
- Dễ kiểm thử trong phạm vi nhỏ.

**Nhược điểm:**

- Các thành phần phụ thuộc nhiều vào nhau.
- Khó mở rộng từng chức năng riêng biệt.
- Khi một thành phần gặp lỗi có thể ảnh hưởng toàn bộ ứng dụng.
- Khó quản lý khi hệ thống phát triển lớn hơn.

### 2.2. Phương án 2 – Modular RAG

Hệ thống được chia thành các module riêng biệt như Authentication, Authorization, Embedding, Retrieval, Context Builder và LLM Client.

**Ưu điểm:**

- Phân chia trách nhiệm rõ ràng.
- Dễ bảo trì và kiểm thử.
- Có thể thay thế từng module.
- Phù hợp với hệ thống cần bảo mật và kiểm soát dữ liệu.

**Nhược điểm:**

- Cần thiết kế giao tiếp giữa các module.
- Quản lý phụ thuộc phức tạp hơn Monolithic RAG.
- Cần thống nhất dữ liệu và giao diện giữa các module.

### 2.3. Phương án 3 – Multi-Agent RAG

Hệ thống sử dụng nhiều Agent chuyên biệt để phối hợp thực hiện các nhiệm vụ khác nhau.

Các Agent dự kiến:

- Query Agent: tiếp nhận và phân tích câu hỏi.
- Retrieval Agent: tìm kiếm tài liệu liên quan.
- Security Agent: kiểm tra quyền truy cập và các rủi ro bảo mật.
- Answer Agent: tổng hợp thông tin và tạo câu trả lời.
- Validation Agent: kiểm tra câu trả lời và nguồn trích dẫn.

**Ưu điểm:**

- Phân chia nhiệm vụ chuyên biệt.
- Có thể xử lý các yêu cầu phức tạp.
- Dễ bổ sung chức năng mới.
- Hỗ trợ kiểm tra câu trả lời qua nhiều bước.

**Nhược điểm:**

- Tăng độ phức tạp của hệ thống.
- Tốn thêm tài nguyên tính toán.
- Có thể làm tăng độ trễ do nhiều lần giao tiếp.
- Cần kiểm soát quyền hạn và dữ liệu giữa các Agent.

## 3. Bảng so sánh các phương án

| Tiêu chí | Monolithic RAG | Modular RAG | Multi-Agent RAG |
| --- | --- | --- | --- |
| Độ phức tạp | Thấp | Trung bình | Cao |
| Khả năng bảo trì | Trung bình | Tốt | Tốt nếu quản lý tốt |
| Khả năng mở rộng | Hạn chế | Tốt | Tốt |
| Hiệu năng | Ít overhead giao tiếp | Khá tốt | Có thể tăng độ trễ |
| Bảo mật | Phụ thuộc thiết kế | Dễ phân chia kiểm soát | Cần guardrails chặt chẽ |
| Chi phí tài nguyên | Thấp | Trung bình | Cao hơn |
| Khả năng thay thế thành phần | Khó hơn | Dễ | Dễ nếu giao diện rõ ràng |

## 4. Đánh giá theo yêu cầu IMRS

Hệ thống IMRS có các yêu cầu quan trọng:

- Dữ liệu y tế phải được xử lý trong mạng nội bộ bệnh viện.
- TTFT mục tiêu dưới 1,5 giây khi có dưới 100 kết nối đồng thời.
- Không được tiết lộ dữ liệu cho người dùng không có quyền.
- Khi LLM chính mất kết nối, hệ thống phải chuyển sang mô hình dự phòng trong tối đa 5 giây.
- Hệ thống sử dụng một GPU NVIDIA RTX 4090 24GB.
- Ngân sách triển khai tối đa 15.000 USD.

Đánh giá:

- Monolithic RAG phù hợp với hệ thống nhỏ nhưng khó bảo trì khi số lượng chức năng tăng.
- Modular RAG phù hợp với yêu cầu kiểm soát và bảo trì của IMRS.
- Multi-Agent RAG có khả năng xử lý các quy trình phức tạp nhưng cần kiểm soát tài nguyên và độ trễ.

## 5. Phương án được lựa chọn

Nhóm lựa chọn kiến trúc **Modular RAG kết hợp Multi-Agent có kiểm soát**.

Các chức năng nền tảng như xác thực, phân quyền, lọc dữ liệu và truy xuất tài liệu vẫn được quản lý bởi Backend và các module chuyên biệt.

Các Agent chỉ đảm nhiệm những công việc được giao như phân tích câu hỏi, hỗ trợ truy xuất, tổng hợp và kiểm tra câu trả lời.

Không cho phép Agent tự ý thay đổi quyền truy cập, truy cập trực tiếp dữ liệu ngoài phạm vi được cấp hoặc gửi dữ liệu y tế ra Internet.

## 6. Kết luận

Qua việc so sánh ba phương án, nhóm nhận thấy Modular RAG kết hợp Multi-Agent có kiểm soát là phương án phù hợp để tiếp tục nghiên cứu cho IMRS.

Phương án này cân bằng giữa khả năng bảo trì, bảo mật và mở rộng. Tuy nhiên, cần thực hiện đánh giá hiệu năng và kiểm thử bảo mật để xác nhận khả năng đáp ứng các yêu cầu thực tế của bệnh viện.
