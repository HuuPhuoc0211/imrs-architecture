# LAB 1 REPORT

## Intelligent Medical Record System

## 1. Constraints Analysis

| Constraint | Type | Explanation |
| --- | --- | --- |
| 1 NVIDIA RTX 4090 GPU with 24GB VRAM | Technical Constraint | Limits the available hardware resources for the system architecture. |
| Maximum budget of 15,000 USD | Business Constraint | Limits the financial resources available for the project. |
| Complete and clinically test the system within 4 months | Business Constraint | Defines the project schedule and deadline. |
| Patient medical data must not leave the hospital network | Technical Constraint | Requires the system and data processing to remain inside the hospital network. |

## 2. ASR Scenarios

### ASR 1 - Performance

| Component | Description |
| --- | --- |
| Source | Doctor |
| Stimulus | Doctor sends a treatment-protocol query |
| Artifact | AI Query / RAG System |
| Environment | Peak operation with 100 concurrent connections |
| Response | The system retrieves relevant documents and starts streaming the response |
| Response Measure | TTFT < 1.5 seconds |

### ASR 2 - Security

| Component | Description |
| --- | --- |
| Source | Unauthorized user |
| Stimulus | The user attempts SQL injection or Prompt Injection to access another patient's medical record |
| Artifact | Patient Medical Records / AI System |
| Environment | Normal system operation |
| Response | The system detects, logs, and blocks the unauthorized request |
| Response Measure | 0% unauthorized data disclosure |

### ASR 3 - Availability

| Component | Description |
| --- | --- |
| Source | Internal LLM Service |
| Stimulus | The LLM service suddenly loses connection |
| Artifact | AI Analysis Service |
| Environment | Online medical-record processing |
| Response | The system automatically switches to an offline backup model without crashing the main application |
| Response Measure | Recovery/fallback within 5 seconds and 0 application crash |
