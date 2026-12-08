# CONTEXT PACK – INTELLIGENT MEDICAL RECORD SYSTEM

## 1. System Overview

Intelligent Medical Record System (IMRS) is an intelligent medical record management system designed for hospitals.

The system allows doctors to upload medical records in PDF and image formats, extract medical information, analyze records, and search for treatment protocols using an AI-powered chat interface.

The system also includes a Retrieval-Augmented Generation (RAG) subsystem to retrieve relevant information from internal medical documents and generate answers with source citations.

## 2. Technical and Business Constraints

| Constraint | Type | Description |
| --- | --- | --- |
| NVIDIA RTX 4090 GPU (24GB VRAM) | Technical | The system must operate using the available internal GPU. |
| Maximum budget of 15,000 USD | Business | The project must stay within the allocated budget. |
| Completion within 4 months | Business | The system must be completed and clinically tested within the deadline. |
| Patient data must remain inside the hospital network | Technical | No patient medical data can be sent outside the hospital network. |

## 3. Quality Attribute Scenarios (ASR)

### ASR-01: Performance

- Source: Doctor
- Stimulus: Doctor sends a treatment-protocol query.
- Artifact: AI Query / RAG System
- Environment: Peak operation with 100 concurrent connections.
- Response: The system retrieves relevant documents and starts streaming the response.
- Response Measure: TTFT < 1.5 seconds.

### ASR-02: Security

- Source: Unauthorized user
- Stimulus: The user attempts SQL Injection or Prompt Injection to access another patient's medical record.
- Artifact: Patient Medical Records / AI System
- Environment: Normal system operation.
- Response: The system detects, logs, and blocks the unauthorized request.
- Response Measure: 0% unauthorized data disclosure.

### ASR-03: Availability

- Source: Internal LLM Service
- Stimulus: The LLM service suddenly loses connection.
- Artifact: AI Analysis Service
- Environment: Online medical-record processing.
- Response: The system automatically switches to an offline backup model without crashing the main application.
- Response Measure: Recovery/fallback within 5 seconds and 0 application crash.

## 4. New RAG Feature

The RAG subsystem supports searching approximately 5,000 internal PDF documents.

Two document categories:

- Clinical treatment protocols: accessible only to doctors.
- Patient guidance documents: accessible to patients.

The RAG architecture includes:

1. Document ingestion.
2. Text extraction and chunking.
3. Embedding generation.
4. Vector storage with access-control metadata.
5. Semantic similarity search using Cosine Similarity.
6. Permission filtering based on user roles.
7. LLM response generation with source citations.

## 5. Architectural Priorities

- Protect patient privacy and sensitive medical data.
- Keep all data and AI processing inside the hospital network.
- Maintain acceptable response time under peak load.
- Enforce role-based access control.
- Support replacement of embedding models.
- Ensure availability through an internal fallback model.
- Keep the architecture maintainable and extensible.

## 6. Important Assumptions

All medical documents used in development and testing are simulated data.

The system uses internal infrastructure and does not depend on external cloud AI services for processing patient data.
