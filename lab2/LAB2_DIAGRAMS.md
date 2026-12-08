# LAB 2: STATIC STRUCTURAL MODELING

## 1. Layered View

File: `layered-view.puml`

![Layered View](images/layered-view.png)

The Layered View separates the system into Presentation, Business Logic, Persistence, and Database layers.

The Presentation Layer handles user interaction. The Business Logic Layer processes medical records and queries. The Persistence Layer provides access to data stores, while the Database Layer stores structured and vector data.

The one-way dependency structure helps reduce coupling between layers and supports maintainability.

## 2. RecordParser Class Diagram

File: `record-parser-class.puml`

![RecordParser Class Diagram](images/record-parser-class.png)

The class diagram contains PatientRecord, RecordParser, and MedicalEntities.

PatientRecord represents the medical record being processed. RecordParser extracts medical entities from the record, and MedicalEntities stores the extraction results and confidence scores.

The dependency relationships show how RecordParser uses PatientRecord and produces MedicalEntities.

## 3. Data Model

File: `data-model.puml`

![Data Model](images/data-model.png)

The data model contains Patient, MedicalRecord, and AILog.

Patient represents a patient. MedicalRecord stores information about medical records, while AILog stores AI query and response information.

Primary keys identify records uniquely. Foreign keys represent relationships between entities, and multiplicities describe how many records may be associated with each entity.

## 4. Legend

- `-` means private attribute or method.
- `+` means public attribute or method.
- `..>` means dependency.
- `||` means one.
- `o{` means zero or many.
- `PK` means Primary Key.
- `FK` means Foreign Key.

## 5. Modifiability Analysis

The layered architecture improves modifiability by separating user-interface responsibilities, business processing, persistence, and database access. For example, changes to the user interface can be implemented mainly in the Presentation Layer without requiring every database component to change. The one-way dependency structure also helps prevent circular dependencies.

The class diagram separates medical-record data from parsing logic and extraction results. If the extraction algorithm changes, the implementation of RecordParser can be updated while keeping PatientRecord and MedicalEntities interfaces stable where possible. The data model separates patient information, medical records, and AI logs, making each type of information easier to manage and evolve independently.
