# LAB 5 – C4 ARCHITECTURE DIAGRAMS

## 1. Introduction

This document describes the software architecture of Intelligent Medical Record System (IMRS) using the C4 Model and PlantUML.

The architecture includes three C4 levels:

- Level 1: System Context.
- Level 2: Container Diagram.
- Level 3: Component Diagram.

It also includes a Sequence Diagram for LLM failure handling and a Deployment View.

## 2. C4 Level 1 – System Context

### 2.1 Description

The System Context diagram describes the relationship between IMRS and its users and supporting systems.

Main elements:

- Doctor: Searches clinical protocols.
- Patient: Searches patient guidance documents.
- IMRS: Main intelligent medical information system.
- Medical PDF Repository: Stores approximately 5,000 internal PDF documents.
- Internal LLM: Generates answers based on retrieved information.

### 2.2 Diagram

![C4 Level 1 - System Context](./images/C4_Level1_System_Context.png)

### 2.3 Explanation

Doctors and patients interact with IMRS through the system interface. IMRS retrieves relevant information from the internal PDF repository and sends the appropriate context to the Internal LLM to generate answers.

## 3. C4 Level 2 – Container Diagram

### 3.1 Description

The Container Diagram describes the main technical containers inside IMRS.

| Container | Responsibility |
| --- | --- |
| Web Application | Provides the user interface |
| Backend API | Receives and processes requests |
| Access Control | Checks user identity and permissions |
| RAG Query Service | Coordinates retrieval and answer generation |
| Embedding Service | Converts questions into vectors |
| Qdrant | Stores and searches document embeddings |
| PIIRedactor | Masks sensitive personal information when required |
| PDF Repository | Stores internal PDF documents |
| Internal LLM | Generates natural-language answers |

### 3.2 Diagram

![C4 Level 2 - Container Diagram](./images/C4_Level2_Container.png)

### 3.3 Explanation

The Web Application communicates with the Backend API. The Access Control component verifies user permissions before the RAG Query Service processes the request.

The Embedding Service converts the question into a vector for retrieval. Qdrant searches relevant document chunks. The system prepares context, applies PII protection when required and sends the context to the Internal LLM.

## 4. C4 Level 3 – Component Diagram

### 4.1 Description

The Component Diagram describes the internal components of the RAG Query Service.

| Component | Responsibility |
| --- | --- |
| Query API | Receives user questions |
| Query Validator | Validates user input |
| Query Embedder | Converts questions into vectors |
| Access Filter | Applies document permission filters |
| Document Retriever | Retrieves relevant document chunks |
| Context Builder | Builds context for the LLM |
| PII Redactor | Masks sensitive information when required |
| LLM Client | Communicates with the Internal LLM |
| Response Formatter | Formats answers and references |

### 4.2 Diagram

![C4 Level 3 - Component Diagram](./images/C4_Level3_Component.png)

### 4.3 Explanation

The Query API receives the question and passes it to Query Validator. The Query Embedder converts the validated question into a vector.

The Access Filter provides trusted permission information to Document Retriever. The retriever applies the permission filter when searching Qdrant.

The retrieved documents are passed to Context Builder and PII Redactor before being sent to the LLM Client. Finally, Response Formatter prepares the answer and document references.

**Security requirement:** Access permissions must be enforced on the server side before document content enters the LLM context.

## 5. Sequence Diagram – LLM Failure Handling

### 5.1 Description

This sequence diagram describes how IMRS handles a failure of the primary LLM.

The system uses Circuit Breaker and Fallback LLM to maintain availability.

### 5.2 Diagram

![alt text](images/LLM_Failure_Sequence.png)

### 5.3 Explanation

The Circuit Breaker has three states:

- CLOSED: The primary LLM receives normal requests.
- OPEN: Requests are redirected to the fallback LLM.
- HALF-OPEN: The system checks whether the primary LLM has recovered.

If the primary LLM fails repeatedly, the Circuit Breaker changes to OPEN and redirects requests to the fallback model.

The system aims to switch to the fallback model within 5 seconds without crashing the main application.

## 6. Deployment View

### 6.1 Description

The Deployment View describes how IMRS components are deployed inside the hospital network.

The deployment contains three main nodes:

1. Application Server: Hosts Web Application, Backend API, RAG Query Service and Circuit Breaker.
2. GPU Server: Hosts Primary LLM and Fallback LLM Worker. The primary inference hardware uses NVIDIA RTX 4090 24GB.
3. Database Server: Hosts Qdrant and the Medical PDF Repository.

### 6.2 Diagram

![alt text](image.png)

### 6.3 Explanation

Users access IMRS through HTTPS. The Application Server handles requests and communicates with the GPU Server and Database Server.

All medical documents and inference processing remain inside the hospital internal network. Medical data must not be transferred to public cloud AI services.

## 7. Architecture Diagram Review

| Diagram | Main Purpose |
| --- | --- |
| C4 Level 1 | Describes users and system boundaries |
| C4 Level 2 | Describes technical containers |
| C4 Level 3 | Describes internal RAG components |
| Sequence Diagram | Describes LLM failure handling |
| Deployment View | Describes physical deployment |

## 8. Conclusion

The diagrams provide different levels of detail for understanding the IMRS architecture.

The C4 diagrams describe the system context, technical containers and internal components. The Sequence Diagram explains the failure-handling process, while the Deployment View shows the deployment environment.

Together, these diagrams provide a foundation for implementation, testing and future maintenance of IMRS.
