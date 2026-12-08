from pathlib import Path

content = r"""# LAB 3: RUNTIME AND DYNAMIC BEHAVIOR MODELING
## Component & Connector (C&C) Views

**Course:** CMU-SE 403 – Software Architecture and Design  
**System:** Intelligent Medical Record System (IMRS)

---

## 1. Objectives

The objective of this lab is to model the runtime architecture of the Intelligent Medical Record System (IMRS) using a Component and Connector (C&C) View and a Sequence Diagram. The diagrams describe how the system receives an audio file, queues the processing task, performs Speech-to-Text (STT), and saves the transcription in a database.

This lab also compares synchronous REST processing with asynchronous queue-based processing, focusing on response time, concurrency, blocked threads, and queue latency.

## 2. Task 1 – Component and Connector (C&C) View

### 2.1. Diagram

After exporting the PlantUML source below, save the image as `cc-view.png` in the same folder as this Markdown file.

![Component and Connector View](cc-view.png)

### 2.2. PlantUML source

Save this source as `cc-view.puml`.

```plantuml
@startuml
title LAB 3 - Component and Connector View

left to right direction
skinparam componentStyle rectangle
skinparam shadowing false

actor "Doctor" as Doctor

component "Webclient\n(Browser)" as Webclient
component "API Gateway\n(Reverse Proxy)" as Gateway
queue "Message Queue\n(RabbitMQ)" as MQ
component "Transcription Worker\n(Python Service)" as Worker
database "Database\n(PostgreSQL)" as DB

Doctor --> Webclient : Upload audio file
Webclient --> Gateway : HTTP/REST\nPOST /audio/upload
Gateway --> MQ : AMQP\nPublish audio_uploaded
MQ --> Worker : AMQP\nDeliver audio task
Worker --> DB : SQL\nSave transcription

legend right
  |= Element |= Meaning |
  | Component | Runtime software component |
  | Queue | Message broker for asynchronous tasks |
  | Database | Persistent data storage |
  | HTTP/REST | Request from browser to API Gateway |
  | AMQP | Messaging protocol used with RabbitMQ |
  | SQL | Database communication |
endlegend

@enduml
```

### 2.3. Component and connector explanation

| Component / Connector | Responsibility |
|---|---|
| Doctor | User who uploads an audio recording. |
| Webclient (Browser) | Provides the interface for selecting and uploading an audio file. |
| API Gateway (Reverse Proxy) | Receives the upload request and publishes a processing task to the message queue. |
| Message Queue (RabbitMQ) | Holds messages until a worker can process them. |
| Transcription Worker (Python Service) | Retrieves an audio task and runs Speech-to-Text processing. |
| Database (PostgreSQL) | Stores the resulting transcription text. |
| HTTP/REST | Protocol/interface used for the browser-to-gateway request. |
| AMQP | Messaging protocol used for communication with RabbitMQ. |
| SQL | Used by the worker to store the transcription in the database. |

**Runtime flow:** Doctor → Webclient → API Gateway → RabbitMQ → Transcription Worker → PostgreSQL.

The connectors are labeled with their protocols or actions. If the instructor requires ports to be drawn as separate graphical symbols, add explicit provided/required ports to the components; the current diagram labels the communication paths and protocols at a high level.

## 3. Task 2 – Sequence Diagram for Asynchronous Audio Processing

### 3.1. Diagram

Export the PlantUML source below and save the image as `sequence-audio.png` in the same folder as this Markdown file.

![Sequence Diagram for Asynchronous Audio Processing](sequence-audio.png)

### 3.2. PlantUML source

Save this source as `sequence-audio.puml`.

```plantuml
@startuml
title LAB 3 - Asynchronous Audio Processing
autonumber

actor Doctor as Doc
boundary "API Gateway" as Gateway
queue "Audio Queue\n(RabbitMQ)" as MQ
control "STT Worker\n(Python + Whisper)" as Worker
database "Database\n(PostgreSQL)" as DB

== Upload audio ==

Doc -> Gateway : POST /audio/upload (file.wav)
activate Gateway

Gateway -> MQ : Publish audio_uploaded event
activate MQ

MQ --> Gateway : Acknowledge
deactivate MQ

Gateway --> Doc : 202 Accepted (Processing)
deactivate Gateway

note over Doc, DB
  The doctor receives the acknowledgment
  before speech-to-text processing finishes.
end note

== Background processing ==

MQ -> Worker : Deliver audio task
activate Worker

Worker -> Worker : Execute Whisper STT inference

Worker -> DB : Save transcription text
activate DB

DB --> Worker : Save successful
deactivate DB

Worker --> MQ : Acknowledge task completed
deactivate Worker

note over Worker, DB
  The transcription is saved
  after background processing.
end note

@enduml
```

### 3.3. Sequence explanation

1. **Upload request:** The doctor uploads `file.wav` through the browser. The gateway receives `POST /audio/upload`.
2. **Publish task:** The gateway publishes an `audio_uploaded` event to RabbitMQ.
3. **Queue acknowledgment:** RabbitMQ acknowledges receipt of the message. This indicates message acceptance, not completion of transcription.
4. **Immediate HTTP response:** The gateway returns `202 Accepted (Processing)` to the doctor. This means the request has been accepted for processing; it does not mean the transcription is already complete.
5. **Background processing:** The worker receives the queued task and runs Whisper STT inference.
6. **Save result:** The worker stores the transcription text in PostgreSQL.
7. **Task acknowledgment:** After successful processing and persistence, the worker acknowledges task completion to the queue in this conceptual sequence.

`activate` and `deactivate` show the periods during which participants are active. Solid arrows (`->`) show calls or messages; dashed arrows (`-->`) are used here for responses. The diagram is a model of the intended interaction, not a complete implementation of RabbitMQ retry, failure, or delivery semantics.

## 4. Task 3 – Performance Analysis

### 4.1. Synchronous REST processing

In a simple synchronous design, the request path may look like this:

```text
Doctor -> API Gateway -> STT processing -> PostgreSQL -> HTTP response
```

If the API waits for the complete Speech-to-Text operation before returning a response, the doctor must wait for the processing time as well as request handling, network transfer, and database work. For example, if STT takes eight seconds, the response that waits for the completed transcription may take at least approximately eight seconds, excluding other overhead. This is an illustrative example, not a measured result from the lab manual.

During the wait, a request-handling thread may remain occupied. Under high load, many long-running requests can occupy available threads, leaving fewer threads to accept or serve other requests. This can increase response time and reduce the number of requests the service can handle at once.

### 4.2. Asynchronous queue processing

With an asynchronous design, the request path becomes:

```text
Doctor -> API Gateway -> RabbitMQ
                  |
                  +----> HTTP 202 Accepted to Doctor

Background processing:
RabbitMQ -> Transcription Worker -> Whisper STT -> PostgreSQL
```

The gateway publishes a task to RabbitMQ and returns `202 Accepted` after the task has been accepted. The worker processes the task separately. This allows the HTTP request to finish without waiting for the complete STT operation.

The main improvement is generally **initial response time**, not necessarily the time required to produce the final transcription. If the doctor needs the final result, the application still needs a way to check task status or retrieve the completed transcription; that retrieval flow is outside the supplied sequence scenario.

### 4.3. Comparison

| Aspect | Synchronous REST | Asynchronous queue |
|---|---|---|
| Initial response time | May include the full STT processing time if the request waits for completion. | Can be shorter because the gateway responds after accepting the task. |
| Blocked threads | Request threads may remain occupied while waiting for STT. | Request threads can be released after enqueueing and responding. |
| Concurrency | Long-running requests can consume request-handling capacity. | Request acceptance and background processing are separated. |
| Queue latency | No intermediate queue in the simple synchronous flow. | Tasks may wait before a worker starts processing them. |
| Failure handling | Processing failures may affect the request that is waiting. | Requires explicit handling for retries, failed tasks, and acknowledgments. |
| Final result time | Depends on STT and storage time. | Still depends on queue waiting time, worker capacity, STT, and storage time. |

### 4.4. Key performance concepts

**Concurrency:** Concurrency is the ability to handle multiple tasks during overlapping periods. With a queue, the gateway can accept new requests while workers process earlier tasks. Actual throughput still depends on the number of workers, CPU/GPU resources, and configuration.

**Blocked Threads:** In a synchronous design, a request thread may wait for a long-running STT operation. That thread is occupied and may be unavailable to handle another request. In an asynchronous design, the request can finish after enqueueing the task, freeing request-handling capacity earlier. The background worker still consumes resources while processing.

**Queue Latency:** Queue latency is the time a task spends waiting in the queue before a worker starts processing it. Queue latency can increase when many audio files arrive, workers are slow, or there are too few workers. Therefore, adding a queue does not guarantee that every task finishes sooner.

### 4.5. Conclusion

Moving from synchronous REST processing to an asynchronous queue separates request acceptance from the time-consuming STT operation. The gateway can return `202 Accepted` after the task has been accepted instead of holding the HTTP request open until transcription is complete. This can reduce initial response time and reduce the time request threads spend waiting for heavy processing. However, the overall result depends on worker capacity, available resources, queue latency, and failure-handling policies. Performance monitoring should therefore consider both API response time and queue latency, rather than relying on response time alone.

## 5. Legend

| Symbol / term | Meaning |
|---|---|
| Component | A software unit active at runtime. |
| Queue | Holds asynchronous messages until they can be processed. |
| Database | Persistent storage for transcription results. |
| HTTP/REST | Request/response communication between browser and API gateway. |
| AMQP | Message protocol used with RabbitMQ. |
| SQL | Database query/command communication. |
| `->` | Message or call in the sequence diagram. |
| `-->` | Return/response message in the sequence diagram. |
| `activate` / `deactivate` | Start/end of a participant's activation period in the sequence diagram. |
| `202 Accepted` | HTTP status indicating that the request was accepted for processing, not that processing has finished. |

## 6. Conclusion

The C&C View identifies the runtime components and their communication paths. The Sequence Diagram shows the order in which the upload request is accepted, the task is queued, and the transcription is processed in the background. The asynchronous design can improve the doctor's initial response time and reduce blocked request threads, but it introduces queue latency and requires suitable task acknowledgment and failure-handling policies.

## 7. Files to submit

- `LAB3_DYNAMIC.md` — this report.
- `cc-view.puml` — PlantUML source for the C&C View.
- `cc-view.png` — exported C&C View image.
- `sequence-audio.puml` — PlantUML source for the Sequence Diagram.
- `sequence-audio.png` — exported Sequence Diagram image.
"""

path = Path("/mnt/data/LAB3_DYNAMIC.md")
path.write_text(content, encoding="utf-8")
print(f"Created: {path}")
