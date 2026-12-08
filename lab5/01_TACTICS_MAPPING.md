# LAB 5 – ARCHITECTURAL TACTICS MAPPING

## 1. Introduction

This document identifies and analyzes architectural tactics for the Intelligent Medical Record System (IMRS).

IMRS integrates Retrieval-Augmented Generation (RAG) to help doctors and patients search for information from approximately 5,000 internal PDF documents.

The selected tactics focus on performance, security, availability, maintainability and resource utilization.

## 2. Architectural Drivers

| ID | Architectural Driver | Requirement |
| --- | --- | --- |
| AD-06 | Performance | TTFT must be less than 1.5 seconds |
| AD-07 | Security | Prevent unauthorized access and information disclosure |
| AD-08 | Availability | Switch to a fallback LLM within 5 seconds |
| AD-09 | Maintainability | Components should be independently maintainable |
| AD-10 | Resource Constraint | Use NVIDIA RTX 4090 24GB |
| AD-11 | Privacy | Medical data must remain inside the hospital network |

## 3. Tactics Mapping

| Quality Attribute | Architectural Tactic | Applied Component | Purpose |
| --- | --- | --- | --- |
| Performance | Caching | Response Cache | Reduce repeated processing |
| Performance | Efficient Retrieval | Qdrant | Retrieve relevant documents quickly |
| Performance | Concurrency | Backend API | Handle multiple requests |
| Performance | Dynamic Batching | LLM Inference | Process multiple requests together |
| Performance | Streaming | Response Formatter | Return generated tokens progressively |
| Performance | Rate Limiting | API Gateway | Control excessive requests |
| Availability | Circuit Breaker | LLM Client | Prevent repeated calls to failed LLM |
| Availability | Fallback | Fallback LLM | Continue processing when primary LLM fails |
| Availability | Retry | LLM Client | Retry temporary failures with limits |
| Security | Authentication | Authentication Service | Verify user identity |
| Security | Authorization | Access Control Service | Enforce user permissions |
| Security | Audit Logging | Audit Service | Record important security events |
| Security | Input Validation | Query Validator | Validate user requests |
| Maintainability | Modularity | RAG Services | Separate system responsibilities |
| Maintainability | Loose Coupling | Embedding Service | Allow embedding model replacement |
| Privacy | Data Protection | PIIRedactor | Mask sensitive information when necessary |
| Privacy | Network Isolation | Internal Deployment | Keep medical data within hospital infrastructure |

## 4. Detailed Tactic Analysis

### 4.1 Performance Tactics

### Caching

Response Cache stores suitable previous query results to reduce repeated processing. Cached responses must be scoped by user permissions and document version to avoid unauthorized information disclosure.

### Efficient Retrieval

Qdrant is used to store embeddings and retrieve relevant document chunks through vector similarity search.

### Concurrency

Backend API supports multiple requests. Asynchronous processing and controlled queues help manage concurrent workloads.

### Dynamic Batching

Dynamic Batching groups incoming inference requests into batches. It can improve GPU utilization and throughput when multiple requests arrive together.

### Streaming

The system returns generated tokens progressively instead of waiting for the entire answer to be generated.

### Rate Limiting

Rate Limiting controls excessive requests and helps protect the system from overload.

### 4.2 Availability Tactics

### Circuit Breaker

Circuit Breaker monitors failures from the primary LLM.

It has three states:

- CLOSED: Requests can access the primary LLM.
- OPEN: Requests are redirected to the fallback model.
- HALF-OPEN: The system tests whether the primary LLM has recovered.

### Fallback LLM

When the primary LLM becomes unavailable, the system uses an internal fallback model to continue processing requests.

### Retry

The system retries temporary failures with a limited retry count and timeout.

### 4.3 Security Tactics

### Authentication

Users must authenticate before accessing the system.

### Authorization

The system checks user roles and document permissions on the server side. Permission filters must be applied before retrieved content is included in the LLM context.

### Audit Logging

Important activities such as login, access denial and sensitive document access are recorded.

### Input Validation

User queries are validated to reduce risks from malicious input and prompt injection.

### 4.4 Maintainability Tactics

### Modularity

The system is divided into independent components such as Query API, Embedding Service, Document Retriever and LLM Client.

### Loose Coupling

Embedding Service is separated from RAG Query Service so that the embedding model can be replaced without redesigning the entire system.

### 4.5 Privacy Tactics

### PII Redaction

Sensitive personal information is masked when required by the system's data-handling policy.

### Internal Network Deployment

Medical documents and inference requests remain within the hospital's internal network. Public cloud AI services are not used for medical data processing.

## 5. Tactic Evaluation

| Tactic | Expected Benefit | Potential Trade-off |
| --- | --- | --- |
| Caching | Reduce repeated processing | Requires cache invalidation and permission isolation |
| Qdrant Retrieval | Efficient document search | Requires index and metadata management |
| Dynamic Batching | Improve inference throughput | May increase queue waiting time |
| Streaming | Improve perceived responsiveness | Requires streaming connection management |
| Circuit Breaker | Prevent repeated failed calls | Requires state and threshold configuration |
| Fallback LLM | Improve availability | Fallback model may have lower answer quality |
| Authorization | Prevent unauthorized access | Adds permission-checking overhead |
| Modularity | Easier maintenance | Requires clear service interfaces |

## 6. Conclusion

The selected architectural tactics address the main quality requirements of IMRS.

Performance is improved through efficient retrieval, caching, streaming and Dynamic Batching. Availability is supported through Circuit Breaker and Fallback LLM. Security and privacy are addressed through authentication, authorization, audit logging, input validation and internal deployment.

These tactics must be validated through implementation and testing before the system can be considered compliant with its quality targets.
