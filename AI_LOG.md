# AI LOG – IMRS ARCHITECTURE

## Lab 4 – RAG Design

| No. | Tool | Purpose | Prompt Summary | AI Result | Student Evaluation | Modification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ChatGPT | Prepare Context Pack | Summarize IMRS requirements and ASR from Lab 1 | Context Pack | Checked against Lab 1 requirements | Adjusted system constraints |
| 2 | ChatGPT | Identify Architectural Drivers | Identify functional and quality requirements for the IMRS RAG system | List of Architectural Drivers | Reviewed the 13 drivers and checked their relevance | Adjusted wording and added missing constraints |
| 3 | ChatGPT | Compare RAG Design Alternatives | Compare Qdrant, pgvector, cloud vector database, embedding models and access filtering strategies | Technical comparison and recommendations | Reviewed security, performance, cost and deployment constraints | Selected internal Qdrant, internal embedding and pre-filter |
| 4 | ChatGPT | Design RAG Architecture | Create a simple RAG architecture diagram for document ingestion and query processing | RAG Architecture Diagram | Checked the main components and data flow | Simplified the diagram and clarified authorization and PII processing |
| 5 | ChatGPT | Design Sequence Diagram and ADRs | Describe doctor query flow and document architecture decisions | Sequence Diagram and two ADR documents | Reviewed access control, exception handling and negative consequences | Added denied-access and no-document cases; documented Qdrant and pre-filter decisions |

## Lab 5 – Architecture Tactics, C4 and Capacity Estimation

| No. | Tool | Purpose | Prompt Summary | AI Result | Student Evaluation | Modification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ChatGPT | Tactics Mapping | Identify architectural tactics for IMRS performance, availability, security and maintainability | Suggested caching, dynamic batching, circuit breaker, fallback, authentication and authorization | The suggestions were useful but needed to be connected to specific IMRS requirements | Mapped each tactic to architectural drivers and system components |
| 2 | ChatGPT | C4 Diagrams | Design C4 Level 1, Level 2 and Level 3 diagrams for IMRS | Generated system context, container and component diagrams | Initial diagrams contained unnecessary details and could be difficult to read | Simplified the diagrams and clarified component responsibilities |
| 3 | ChatGPT | Failure Sequence Diagram | Describe the behavior when the primary LLM becomes unavailable | Suggested Circuit Breaker and Fallback LLM flow | The design needed to show the Circuit Breaker states clearly | Added CLOSED, OPEN and HALF-OPEN states and the fallback process |
| 4 | ChatGPT | Deployment View | Design the deployment architecture inside the hospital network | Suggested application server, GPU server and database server | The deployment needed to emphasize internal data processing | Separated the deployment nodes and showed that medical data remains inside the hospital network |
| 5 | ChatGPT | Capacity Estimation | Analyze GPU capacity, Dynamic Batching and performance metrics | Suggested testing Batch Size 1, 4 and 8 | Estimated configurations are not actual benchmark results | Added a measurement plan for TTFT, throughput, GPU utilization, VRAM usage and error rate |
| 6 | ChatGPT | ADR 0003 | Evaluate and document the Dynamic Batching decision | Compared no batching, fixed batching and dynamic batching | Dynamic Batching provides a reasonable balance but requires testing | Created ADR 0003 and added security considerations |

### Student Reflection – Lab 5

During Lab 5, AI was used to support architectural analysis and diagram design for the IMRS system.

The initial AI suggestions were reviewed and adjusted to match the system requirements. In particular, the diagrams were simplified, the LLM failure scenario was clarified, and Dynamic Batching was selected as a design decision for further performance testing.

The student also recognized that theoretical capacity estimation cannot replace actual benchmarking on the target hardware.

## Lab 6 – Architecture Evaluation and Improvement

| No. | Tool | Purpose | Prompt Summary | AI Result | Student Evaluation | Modification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ChatGPT | So sánh phương án kiến trúc | Phân tích Monolithic RAG, Modular RAG và Multi-Agent RAG cho IMRS | Đề xuất Modular RAG kết hợp Multi-Agent | Phù hợp nhưng cần kiểm soát độ phức tạp | Chọn Modular RAG kết hợp Multi-Agent có kiểm soát |
| 2 | ChatGPT | Xây dựng Utility Tree | Xác định các thuộc tính chất lượng quan trọng | Đề xuất Performance, Security, Availability, Privacy và Modifiability | Phù hợp với yêu cầu hệ thống | Điều chỉnh các mục tiêu theo ràng buộc dự án |
| 3 | ChatGPT | Phân tích ATAM Scenarios | Xây dựng kịch bản đánh giá hiệu năng, bảo mật, tính sẵn sàng và quyền riêng tư | Đề xuất bốn kịch bản ATAM | Cần có tiêu chí đo lường cụ thể | Sử dụng các mục tiêu đã xác định làm cơ sở kiểm thử |
| 4 | ChatGPT | Xác định Risk Themes | Phân tích các rủi ro của hệ thống RAG y tế | Xác định rủi ro bảo mật, prompt injection, hiệu năng và lỗi LLM | Các rủi ro phù hợp với hệ thống | Bổ sung hướng xử lý cho từng rủi ro |
| 5 | ChatGPT | Thiết kế Multi-Agent Guardrails | Đề xuất cơ chế kiểm soát các Agent | Đề xuất năm Agent và các lớp bảo vệ | Không để Agent tự quyết định quyền truy cập | Giữ Backend làm thành phần xác thực và phân quyền |
| 6 | ChatGPT và PlantUML | So sánh kiến trúc Before và After | Xây dựng sơ đồ kiến trúc trước và sau cải tiến | Đề xuất sơ đồ kiến trúc có các module và lớp bảo vệ | Cần thể hiện rõ luồng kiểm soát quyền và xử lý lỗi | Điều chỉnh sơ đồ và xuất ảnh PNG |
| 7 | ChatGPT | Đánh giá Human-AI | Phân tích vai trò AI và con người trong thiết kế | Đề xuất cách đánh giá và kiểm tra kết quả AI | AI chỉ hỗ trợ, con người chịu trách nhiệm quyết định | Bổ sung các nội dung kiểm tra và điều chỉnh của nhóm |

### Student Reflection – Lab 6

Qua Lab 6, em hiểu rõ hơn cách đánh giá một kiến trúc phần mềm dựa trên các thuộc tính chất lượng và rủi ro thực tế. AI giúp hỗ trợ phân tích và đưa ra các phương án ban đầu, nhưng em vẫn cần kiểm tra và điều chỉnh để phù hợp với yêu cầu của hệ thống IMRS.

Đặc biệt, em nhận thấy việc bảo vệ dữ liệu y tế và kiểm soát quyền truy cập cần được thiết kế ngay từ đầu, không nên chỉ xử lý sau khi hệ thống hoàn thành.

## Lab 7 – AI-Assisted Architecture Documentation

| No. | Tool | Purpose | Prompt Summary | AI Result | Student Evaluation | Modification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ChatGPT | Create arc42 SAD | Organize architecture documentation into 12 arc42 sections using Lab 1–6 materials | Initial SAD structure and architecture descriptions | Checked consistency with existing requirements, ADRs and diagrams | Revised section content and added traceability matrix |
| 2 | ChatGPT | Draft–Check–Revise | Review architecture descriptions and identify missing or inconsistent information | Suggested corrections and improvements | Checked suggestions against project documents and constraints | Edited content and marked student revisions |
| 3 | ChatGPT | Executive Summary | Prepare a non-technical architecture summary for hospital management | Executive Summary draft | Reviewed benefits, risks, budget and timeline | Adjusted wording for management audience |
| 4 | ChatGPT | LLMOps Design | Propose model and prompt versioning, Golden Set, quality gates, telemetry and rollback | LLMOps lifecycle proposal and Mermaid diagram | Distinguished proposed processes from implemented features | Added human approval, audit logging and rollback steps |
| 5 | ChatGPT | Traceability Matrix | Connect ASR, ADR, architecture components and diagrams | Traceability matrix | Checked whether major requirements had corresponding decisions and components | Updated links between requirements, ADRs and diagrams |
| 6 | ChatGPT | Docs-as-Code | Create Markdown linting, ADR structure checks and secret scanning workflow | GitHub Actions workflow | Reviewed the workflow and its limitations | Added documentation validation to the repository |
| 7 | ChatGPT | AI Review | Review SAD and identify possible documentation gaps | Review comments and improvement suggestions | Checked AI feedback against the actual project | Corrected relevant issues and retained human responsibility for final decisions |

### Student Reflection

Qua Lab 7, em hiểu cách sử dụng AI để hỗ trợ xây dựng và kiểm tra tài liệu kiến trúc phần mềm theo chuẩn arc42. AI giúp tiết kiệm thời gian trong việc soạn thảo, rà soát nội dung và đề xuất cải tiến.

Tuy nhiên, em nhận thấy không thể sử dụng nguyên kết quả do AI tạo ra mà không kiểm tra. Các thông số, quyết định kiến trúc và sơ đồ cần được đối chiếu với tài liệu của những lab trước. Việc sử dụng GitHub và GitHub Actions cũng giúp em hiểu thêm về kiểm tra tài liệu tự động và quản lý thay đổi trong quá trình phát triển dự án.
