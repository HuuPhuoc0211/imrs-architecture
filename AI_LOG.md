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
| 1 | ChatGPT | Compare Architectural Approaches | Analyze Monolithic RAG, Modular RAG and Multi-Agent RAG for IMRS | Suggested Modular RAG combined with Multi-Agent | Suitable but the complexity needed to be controlled | Selected Modular RAG combined with controlled Multi-Agent |
| 2 | ChatGPT | Build Utility Tree | Identify important system quality attributes | Suggested Performance, Security, Availability, Privacy and Modifiability | Suitable for system requirements | Adjusted objectives according to project constraints |
| 3 | ChatGPT | Analyze ATAM Scenarios | Build scenarios for performance, security, availability and privacy evaluation | Suggested four ATAM scenarios | Specific measurement criteria were needed | Used the defined objectives as a basis for testing |
| 4 | ChatGPT | Identify Risk Themes | Analyze risks of the medical RAG system | Identified security, prompt injection, performance and LLM failure risks | The risks were relevant to the system | Added handling strategies for each risk |
| 5 | ChatGPT | Design Multi-Agent Guardrails | Propose control mechanisms for Agents | Suggested five Agents and protection layers | Agents must not independently decide access permissions | Kept the Backend responsible for authentication and authorization |
| 6 | ChatGPT and PlantUML | Compare Before and After Architecture | Build architecture diagrams before and after improvements | Suggested architecture diagrams with modules and protection layers | The diagrams needed to show access control and error handling clearly | Adjusted diagrams and exported PNG images |
| 7 | ChatGPT | Human-AI Evaluation | Analyze the roles of AI and humans in architecture design | Suggested evaluation and verification methods for AI results | AI only provides support; humans remain responsible for decisions | Added human checking and modification activities |

### Student Reflection – Lab 6

Through Lab 6, I gained a better understanding of how to evaluate software architecture based on quality attributes and practical risks. AI helped analyze the system and suggest initial solutions, but I still needed to review and adjust the results to match IMRS requirements.

In particular, I realized that protecting medical data and controlling access permissions must be considered from the beginning of system design, rather than being handled only after the system is completed.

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
| 8 | ChatGPT | GitHub Actions Testing | Test automated documentation validation by intentionally changing an ADR heading | Failed workflow followed by a successful workflow after correction | Confirmed that the ADR structure check detected the missing required heading | Restored the Consequences heading and pushed the correction to the Pull Request branch |
| 9 | ChatGPT | Pull Request Self-review | Review the documentation changes and identify possible improvements | Five self-review points covering ADR structure, consistency, traceability, LLMOps and security | Evaluated the changes against the project requirements | Added self-review notes to the AI log |

### Student Reflection – Lab 7

Through Lab 7, I learned how to use AI to support software architecture documentation following the arc42 structure. AI helped save time when drafting documents, reviewing content and suggesting improvements. However, I could not use AI-generated results without checking them. The requirements, architectural decisions and diagrams needed to be compared with the materials from previous labs.

I also learned how GitHub and GitHub Actions can support automated documentation validation and change management. During the Docs-as-Code exercise, I intentionally changed the structure of an ADR file to create an error. The GitHub Actions workflow detected the missing required heading and failed the validation. After restoring the correct heading and pushing the correction, the workflow was triggered again for validation.

This exercise helped me understand the importance of automated checks in maintaining documentation quality. I also recognized that AI is only a supporting tool. I remain responsible for reviewing the generated content, verifying technical information and making the final architecture decisions.

### 7.1 Pull Request Self-review

**Pull Request:** [Test ADR Structure Validation](https://github.com/HuuPhuoc0211/imrs-architecture/pull/1)

**Review type:** Individual self-review

**Review comments:**

1. **ADR structure:** The workflow successfully detects an ADR file with a missing required section. Restoring the `Consequences` heading allows the validation to pass.

2. **Documentation consistency:** The ADR documents should use a consistent structure, including Status, Context, Decision and Consequences.

3. **Architecture traceability:** The SAD should maintain clear links between architectural requirements, ADR decisions, components and diagrams.

4. **LLMOps quality control:** Model and prompt changes should be evaluated using the Golden Set before deployment and require human approval.

5. **Security and privacy:** The system should enforce role-based access control during document retrieval to prevent unauthorized disclosure of medical information.

**Self-review conclusion:**

The pull request demonstrates that automated documentation checks can detect structural errors and verify the correction. Further review is needed to ensure architectural consistency, security and completeness.

### 7.2 Student Evaluation

The Lab 7 activities helped me understand the relationship between architecture documentation, AI-assisted review and automated quality control.

I learned that a good architecture document should not only describe the system but also maintain traceability between requirements, decisions, components and diagrams. The Docs-as-Code workflow provides an additional validation step to reduce documentation errors.

Although AI can help generate and review documentation, the final content must still be checked by the student to ensure that it accurately reflects the actual project.
