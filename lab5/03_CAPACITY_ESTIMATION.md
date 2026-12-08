# 03 – CAPACITY ESTIMATION

## 1. Mục tiêu

Capacity Estimation được thực hiện nhằm đánh giá khả năng xử lý của hệ thống Intelligent Medical Record System (IMRS), đặc biệt là chức năng RAG Assistant.

Hệ thống cần đáp ứng các yêu cầu:

- Hỗ trợ dưới 100 kết nối đồng thời.
- Thời gian phản hồi token đầu tiên (TTFT) nhỏ hơn 1,5 giây.
- Sử dụng GPU NVIDIA RTX 4090 24GB.
- Toàn bộ dữ liệu y tế được xử lý trong mạng nội bộ bệnh viện.

## 2. Thông số đầu vào

| Thông số | Giá trị |
| --- | --- |
| Số kết nối đồng thời mục tiêu | Dưới 100 |
| GPU | NVIDIA RTX 4090 |
| GPU Memory | 24GB |
| Số tài liệu PDF | Khoảng 5.000 |
| Vector Database | Qdrant |
| Mục tiêu TTFT | Dưới 1,5 giây |
| Phạm vi triển khai | Mạng nội bộ bệnh viện |

## 3. Các yếu tố ảnh hưởng đến năng lực xử lý

| Yếu tố | Ảnh hưởng |
| --- | --- |
| Số lượng người dùng đồng thời | Làm tăng số yêu cầu gửi đến hệ thống |
| Kích thước mô hình LLM | Ảnh hưởng đến dung lượng VRAM |
| Batch Size | Ảnh hưởng đến số yêu cầu được xử lý cùng lúc |
| Độ dài đầu vào | Ảnh hưởng đến thời gian xử lý prompt |
| Vector Search | Ảnh hưởng đến thời gian truy xuất tài liệu |
| GPU Utilization | Phản ánh mức độ sử dụng GPU |

## 4. Phân tích Dynamic Batching

Dynamic Batching cho phép hệ thống gom nhiều yêu cầu từ người dùng thành một batch để GPU xử lý.

| Batch Size | Ưu điểm | Nhược điểm |
| --- | --- | --- |
| 1 | Độ trễ thấp, xử lý từng yêu cầu | Hiệu suất GPU có thể chưa tối ưu |
| 4 | Cân bằng giữa độ trễ và thông lượng | Cần quản lý hàng đợi |
| 8 | Có thể tăng thông lượng | Có thể làm tăng thời gian chờ |

Hệ thống nên sử dụng Dynamic Batching với giới hạn thời gian chờ để tránh người dùng phải chờ quá lâu.

Các giá trị Batch Size trên là cấu hình thử nghiệm, không phải kết quả benchmark thực tế.

## 5. Kế hoạch đo hiệu năng

Thực hiện kiểm thử với các Batch Size khác nhau trên GPU NVIDIA RTX 4090.

| Chỉ số | Ý nghĩa |
| --- | --- |
| TTFT | Thời gian nhận token đầu tiên |
| Throughput | Số token được xử lý mỗi giây |
| GPU Utilization | Tỷ lệ sử dụng GPU |
| VRAM Usage | Dung lượng bộ nhớ GPU sử dụng |
| Error Rate | Tỷ lệ yêu cầu bị lỗi |

Kết quả đo thực tế cần được ghi nhận sau khi triển khai mô hình LLM và chạy kiểm thử tải.

## 6. Kết luận

Capacity Estimation giúp xác định các giới hạn tài nguyên và lựa chọn cấu hình xử lý phù hợp cho IMRS.

Dynamic Batching có thể cải thiện thông lượng khi có nhiều yêu cầu đồng thời. Tuy nhiên, cần kiểm thử thực tế để lựa chọn Batch Size phù hợp, đồng thời bảo đảm TTFT dưới 1,5 giây.

Không được kết luận hệ thống đã đạt yêu cầu hiệu năng nếu chưa có kết quả benchmark trên phần cứng triển khai.
