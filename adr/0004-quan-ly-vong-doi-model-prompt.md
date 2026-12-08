# ADR-0004: Quản lý vòng đời Model và Prompt

## Status

Proposed

## Context

IMRS sử dụng các thành phần AI như Embedding Model, LLM và prompt để xử lý truy vấn RAG. Khi thay đổi mô hình, prompt hoặc cấu hình RAG, hệ thống cần có cách quản lý phiên bản và đánh giá chất lượng trước khi triển khai.

Nếu không lưu lại phiên bản đã sử dụng, nhóm phát triển sẽ khó xác định nguyên nhân khi chất lượng câu trả lời suy giảm hoặc khôi phục phiên bản ổn định trước đó.

Hệ thống cũng cần hỗ trợ mô hình dự phòng khi LLM chính mất kết nối theo yêu cầu khả dụng của dự án.

## Decision

Lựa chọn cơ chế quản lý vòng đời AI với các nguyên tắc:

1. Quản lý phiên bản prompt và cấu hình RAG bằng Git.
2. Ghi nhận phiên bản mô hình trong Model Registry nội bộ hoặc danh mục phiên bản được quản lý trong môi trường bệnh viện.
3. Mỗi lần phát hành phải lưu thông tin phiên bản model, prompt và cấu hình liên quan.
4. Sử dụng Golden Set để đánh giá chất lượng trước khi triển khai.
5. Triển khai phiên bản mới theo từng giai đoạn (canary) sau khi được người phụ trách phê duyệt.
6. Khi phát hiện lỗi nghiêm trọng hoặc chất lượng suy giảm, dừng triển khai và rollback về bộ phiên bản ổn định trước đó.
7. Ghi lại lịch sử thay đổi, kết quả đánh giá, người phê duyệt và sự kiện rollback để phục vụ audit.
8. Việc chuyển sang mô hình dự phòng phải được kiểm thử để xác nhận đáp ứng yêu cầu thời gian chuyển đổi trong vòng 5 giây.

## Consequences

### Positive

- Có thể truy vết phiên bản model, prompt và cấu hình RAG.
- Hỗ trợ đánh giá chất lượng trước khi triển khai.
- Có cơ sở để khôi phục phiên bản ổn định khi phát sinh lỗi.
- Hỗ trợ kiểm soát thay đổi và kiểm toán hoạt động AI.

### Negative

- Cần duy trì danh mục phiên bản và lịch sử phát hành.
- Cần xây dựng Golden Set và quy trình đánh giá.
- Quy trình canary và rollback làm tăng công việc vận hành.
- Cần người có trách nhiệm phê duyệt trước khi phát hành phiên bản mới.

## Related Requirements

- ASR hiệu năng: TTFT nhỏ hơn 1,5 giây khi có dưới 100 kết nối đồng thời.
- ASR khả dụng: chuyển sang mô hình dự phòng trong vòng 5 giây khi LLM chính mất kết nối.
- ASR bảo mật và riêng tư: kiểm soát dữ liệu, quyền truy cập và hoạt động vận hành trong phạm vi được phép.

## Related Documents

- `lab5/03_CAPACITY_ESTIMATION.md`
- `lab5/images/LLM_Failure_Sequence.png`
- `lab6/05_MULTI_AGENT_GUARDRAILS.md`
- `docs/SAD.md`

<!-- SV sửa: ADR này mô tả quyết định ở mức thiết kế. Model Registry, canary và rollback chưa được khẳng định là đã triển khai thực tế. -->