
# Reef — Software Architecture

## Overview

Reef is a native Apple ecosystem application designed to capture, organize and rediscover creative references.

Its architecture combines MVVM, protocol-oriented abstractions, specialized services, repository-based persistence and native platform integrations.

The system was designed to balance maintainability, testability, responsiveness and the specific requirements of creative workflows across macOS and iOS.

---

## 1. Architectural Planning

Before implementation began, the development team conducted collaborative planning sessions to establish the technical foundation of the application.

This process involved:

- Product and functional requirements analysis.
- Use case diagrams.
- Class diagrams and UML modeling.
- Definition of system responsibilities.
- Design of interfaces, contracts and protocols.
- Evaluation of alternative architectural approaches.
- Collaborative technical documentation.

Contracts, protocols and core classes were defined before their concrete implementations, providing a shared foundation for parallel development.

The initial architectural foundation remained stable throughout the development cycle, accommodating new features and technical requirements without requiring a fundamental architectural redesign.

### Architectural Alternatives

During the planning phase, the team evaluated different approaches.

| Approach | Evaluation |
|---|---|
| MVC | Considered as an alternative for organizing application responsibilities. |
| Protocol-Oriented Programming alone | Considered as an approach centered on abstraction and composition. |
| MVVM combined with protocol-oriented abstractions | Selected as the primary architectural approach. |

MVVM was selected primarily because of:

- Separation between the user interface and presentation logic.
- Reduced coupling between components.
- Familiarity with the pattern among the development team.

Protocol-oriented abstractions complemented MVVM by establishing explicit contracts and facilitating dependency substitution during testing.

---

## 2. Architectural Principles

The architecture is guided by the following principles:

| Principle | Application |
|---|---|
| Separation of Concerns | Distinct responsibilities for presentation, persistence and specialized services. |
| Low Coupling | Protocol-based communication at selected architectural boundaries. |
| Testability | Dependency injection and replaceable implementations. |
| Maintainability | Organized components with explicit responsibilities. |
| Native Integration | Platform-specific frameworks where required by the product experience. |
| Data Integrity | Versioned schemas, controlled persistence and recoverable operations. |
| Resource Efficiency | Separation of lightweight metadata from large media files. |
| Progressive Enhancement | Intelligent features that complement rather than replace core functionality. |

Reef follows a pragmatic layered architecture rather than a strict implementation of Clean Architecture.

---

## 3. System Architecture

Reef consists of three primary application targets:

- macOS application.
- iOS application.
- iOS Share Extension.

Domain models, versioned schemas and selected services are shared between targets, while presentation, application composition and persistence implementations remain platform-specific.

```mermaid
flowchart TB
    subgraph Mac["macOS Application"]
        AppDelegate["AppDelegate / Composition Root"]
        MacUI["SwiftUI + AppKit"]
        MacVM["Observable ViewModels"]
        MacRepo["DataRepository"]
        Services["Specialized Services"]
        Search["SearchIndex + SigLIP"]
        
        AppDelegate --> MacUI
        AppDelegate --> MacVM
        MacUI --> MacVM
        MacVM --> MacRepo
        MacVM --> Services
        MacVM --> Search
    end

    subgraph iOS["iOS Application"]
        IOSApp["ReefiOSApp"]
        IOSUI["SwiftUI + UIKit"]
        IOSVM["iOS ViewModels"]
        IOSRepo["IOSDataRepository"]

        IOSApp --> IOSUI
        IOSUI --> IOSVM
        IOSVM --> IOSRepo
    end

    subgraph Extension["Share Extension"]
        ShareUI["ShareView"]
        ShareVM["ShareViewModel"]
        Importer["ReferenceImporter"]

        ShareUI --> ShareVM
        ShareVM --> Importer
    end

    Shared["Shared Domain Models / Mapper / Schemas"]
    MacStore["macOS SwiftData Store"]
    IOSStore["App Group SwiftData Store"]
    Cloud["CloudKit"]
    LocalFiles["Internal Files"]
    ExternalFiles["External Files / Bookmarks"]

    MacRepo -.-> Shared
    IOSRepo -.-> Shared
    Importer -.-> Shared

    MacRepo --> MacStore
    IOSRepo --> IOSStore
    Importer --> IOSStore

    MacStore <--> Cloud
    IOSStore <--> Cloud

    MacRepo --> LocalFiles
    Services --> LocalFiles
    Services --> ExternalFiles
```

The diagram represents the implemented architecture and was reconstructed from the source code for documentation purposes.

The Share Extension writes to the shared App Group store without independently enabling CloudKit synchronization.

---

## 4. Architectural Layers

### Presentation Layer

Responsible for visual representation, user interaction and native interface behavior.

Technologies and components include:

- SwiftUI.
- AppKit.
- UIKit.
- Native floating panels.
- Drag-and-drop adapters.
- Quick Look integration.

SwiftUI provides declarative interface composition, while native frameworks handle interactions requiring deeper operating system integration.

### Presentation Logic

ViewModels coordinate user actions, application state and communication with repositories and services.

Examples include:

- LibraryViewModel.
- HUDViewModel.
- ReferenceImportViewModel.
- ShareViewModel.

Observable state allows the interface to react to changes without directly managing persistence operations.

### Application Services

Specialized services encapsulate operations such as:

- Reference import.
- Collection export.
- File management.
- External file authorization.
- Metadata extraction.
- Thumbnail generation.
- Semantic search.

### Domain Layer

The domain layer represents the primary concepts of the application:

- References.
- Images.
- Links.
- Videos.
- Tags.
- Collections.

The Reference protocol establishes a common contract for different reference types.

### Persistence Layer

Responsible for storing, retrieving and mapping application data.

Key components include:

- DataRepository.
- IOSDataRepository.
- Mapper.
- SwiftData entities.
- Versioned schemas.
- Migration plans.

---

## 5. Project Structure

The project is organized around architectural responsibilities.

```text
Reef/
├── Reef/
│   ├── App/
│   ├── Model/
│   ├── View/
│   ├── ViewModel/
│   ├── Protocols/
│   ├── Repository/
│   ├── Services/
│   │   ├── Import/
│   │   ├── Export/
│   │   ├── Storage/
│   │   ├── Media/
│   │   ├── Link/
│   │   └── SemanticSearch/
│   └── Utils/
├── Reef-iOS/
├── ReefShareExtension/
├── ReefTests/
├── ReefUITests/
├── Reef-iOSTests/
└── Reef-iOSUITests/
```

This simplified structure highlights the main architectural components rather than every directory in the repository.

Shared source files are included in multiple Xcode targets, reducing duplication of domain models, schemas and selected services.

---

## 6. Architectural and Design Patterns

### Model-View-ViewModel (MVVM)

MVVM separates interface composition from presentation logic and state management.

```mermaid
flowchart LR
    View["View"]
    VM["ViewModel"]
    Repo["Repository"]
    Services["Services"]
    Model["Domain Models"]

    View -->|User actions| VM
    VM -->|Observable state| View
    VM --> Repo
    VM --> Services
    Repo --> Model
    Services --> Model
```

The architecture uses MVVM as its primary organizational pattern while allowing localized native framework integrations within the presentation layer.

### Repository Pattern

The macOS application uses repository protocols to abstract persistence operations.

The Repository contract combines:

- ReferenceRepository.
- TagRepository.
- FolderRepository.

DataRepository implements these responsibilities using SwiftData and file storage services.

This abstraction allows ViewModels to operate without directly managing persistent entities and enables the use of alternative implementations during testing.

### Dependency Injection

Dependencies are primarily supplied through initializers.

The macOS AppDelegate acts as the main composition root, constructing repositories, services and ViewModels.

Benefits include:

- Explicit dependencies.
- Replaceable implementations.
- Improved testability.
- Reduced dependency on global state.

No external dependency injection framework is required.

### Protocol-Oriented Programming

Protocols establish contracts between selected components and enable polymorphism without requiring class inheritance.

This approach is particularly important for:

- Reference types.
- Repository contracts.
- Import services.
- Metadata extraction.
- Replaceable test dependencies.

### Data Mapper

The Mapper converts between persistent SwiftData entities and domain models.

This prevents persistence-specific representations from spreading throughout the presentation layer and centralizes validation of reference payloads.

### Adapter Pattern

Native AppKit components are integrated into SwiftUI through adapters such as NSViewRepresentable.

These adapters support behaviors including native drag-and-drop and floating panel interactions.

---

## 7. Data Flow and Concurrency

Application operations combine observable presentation state with asynchronous services and persistence.

```mermaid
sequenceDiagram
    participant U as User
    participant V as View
    participant VM as ViewModel
    participant R as Repository
    participant M as Mapper
    participant D as SwiftData

    U->>V: Interacts with interface
    V->>VM: Sends action
    VM->>R: Requests operation
    R->>D: Reads or writes entities
    D-->>R: Returns persisted data
    R->>M: Maps entities
    M-->>R: Domain models
    R-->>VM: Operation result
    VM-->>V: Updates observable state
```

The macOS repository uses Swift actors to serialize access to its persistence context.

ViewModels use MainActor isolation where appropriate to coordinate interface state.

Additional mechanisms include:

- Cancellation of outdated queries.
- Validation of asynchronous query results.
- Optimistic interface updates.
- Rollback when persistence fails.
- Targeted updates to individual reference properties.

Actor isolation protects specific execution boundaries but does not provide automatic atomicity across the database, file system and cloud synchronization.

---

## 8. Persistence and Synchronization

Reef uses SwiftData for structured persistence and CloudKit for synchronization.

The storage architecture distinguishes four categories of data:

| Category | Storage Strategy |
|---|---|
| Reference metadata | SwiftData and CloudKit |
| Thumbnails | Dedicated persistent entities |
| Original media | Primarily local file storage on macOS |
| External documents | Original file location and local security-scoped bookmarks |
| Derived search data | Local search index |

Separating large media files from frequently accessed metadata avoids loading the entire library's original files into memory during normal browsing.

### Schema Evolution

The application maintains historical schemas and explicit migration plans.

| Schema | Evolution |
|---|---|
| V1 | Initial data model |
| V1.1 | Trash and deletion metadata |
| V2 | Dedicated thumbnail entities |
| V3 | Video reference payloads |
| V4 | Preservation of reference identifiers in deletion history |

Structural migrations are complemented by application-level data migrations when existing media needs to be reorganized.

### Cross-Platform Synchronization

Images imported on iOS can be transferred through SwiftData and CloudKit before being materialized into local macOS storage.

```mermaid
sequenceDiagram
    participant I as iOS Import
    participant S as iOS SwiftData
    participant C as CloudKit
    participant M as macOS SwiftData
    participant R as DataRepository
    participant F as Local Storage

    I->>S: Saves metadata, image and thumbnail
    S-->>C: Synchronizes records
    C-->>M: Imports records
    M-->>R: Processes pending imports
    R->>F: Materializes original image
    R->>M: Updates local file path
    R->>M: Clears temporary image payload
```

An important architectural distinction is that synchronizing a reference does not necessarily guarantee that its original file is available on every device.

---

## 9. File Management and Native Integration

Creative workflows require more than structured database records.

Reef supports different storage strategies for internal media and externally managed documents.

### External File Access

macOS App Sandbox restricts unrestricted access to files outside the application's container.

Reef uses Security-Scoped Bookmarks to maintain authorized access to user-selected documents without requiring unnecessary copies.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant S as ExternalFileAccessService
    participant B as Local Bookmark
    participant OS as macOS
    participant F as Original File

    C->>S: Requests file access
    S->>B: Loads bookmark
    S->>OS: Resolves security scope
    S->>OS: Starts authorized access
    S-->>C: Returns access session
    C->>F: Performs file operation
    C->>S: Releases access session
    S->>OS: Stops authorized access
```

Access sessions remain active for the duration of the relevant operation and are released explicitly or when the session is deallocated.

This mechanism supports operations such as:

- Opening external documents.
- Generating thumbnails.
- Quick Look previews.
- Native drag-and-drop.

### Import Pipeline

The import pipeline separates input interpretation, reference construction and persistence.

```mermaid
flowchart TD
    Input["Finder / Clipboard / URL"]
    Drop["DropImportService"]
    Type{"Content Type"}

    Input --> Drop --> Type

    Type --> Image["Image"]
    Type --> Video["Video"]
    Type --> Document["External Document"]
    Type --> Link["Web Link"]

    Document --> Bookmark["Security-Scoped Bookmark"]

    Image --> Domain["Domain Reference"]
    Video --> Domain
    Bookmark --> Domain
    Link --> Domain

    Domain --> VM["ReferenceImportViewModel"]
    VM --> Library["LibraryViewModel"]
    Library --> Repo["DataRepository"]
    Repo --> UI["Library Update"]
```

### Native Export

Individual references support native dragging through AppKit integrations.

Collection export uses NSFilePromiseProvider and temporary staging to prepare exported content before publishing it to the destination.

Collection export currently treats LinkReference objects as web location files, including references representing external documents.

### Data Integrity and Cleanup

The application distinguishes between:

- Recoverable trash.
- Permanent deletion.
- Physical file cleanup.
- Storage inventory.

Durable cleanup receipts allow failed deletion operations to be retried.

The cleanup process verifies reference relationships and file ownership before removing application-managed files, rather than treating missing database records as sufficient authorization for deletion.

---

## 10. Intelligent Search Architecture

Reef implements a hybrid, primarily on-device search system that combines multiple sources of information.

The search architecture includes:

- Reference metadata.
- User notes.
- Optical Character Recognition.
- Dominant color extraction.
- Generated image keywords, when supported.
- Optional SigLIP 2 embeddings.

```mermaid
flowchart TD
    Library["Reference Library"]

    Library --> Text["Metadata and Notes"]
    Library --> Image["Image / Thumbnail"]

    Image --> OCR["Vision OCR"]
    Image --> Color["Color Extraction"]
    Image --> Keywords["Foundation Models"]
    Image --> Embeddings["SigLIP 2 / Core ML"]

    Text --> Index["Local Search Index"]
    OCR --> Index
    Color --> Index
    Keywords --> Index
    Embeddings --> Index

    Query["User Query"] --> Lexical["BM25 Ranking"]
    Query --> Vector["Vector Similarity"]

    Index --> Lexical
    Index --> Vector

    Lexical --> Fusion["Reciprocal Rank Fusion"]
    Vector --> Fusion

    Fusion --> Results["Ranked References"]
    Index --> Tags["Tag Suggestions"]
```

### Hybrid Ranking

Lexical relevance is calculated using BM25.

When semantic embeddings are enabled, vector similarity provides an additional ranking signal.

Reciprocal Rank Fusion combines lexical and semantic rankings, while color-related signals influence result ordering.

### Local Machine Learning

SigLIP 2 image and text encoders are executed through Core ML following an optional model download.

Model files are validated against SHA-256 hashes defined in a bundled manifest.

Apple Foundation Models provide additional image keywords when supported by the operating system.

The search system remains functional without these optional models through metadata, OCR, color extraction and lexical ranking.

---

## 11. Testing and Continuous Integration

The project includes unit, integration and interface tests using XCTest and Swift Testing.

Tested areas include:

- Repository operations.
- Schema migrations.
- Reference import.
- File management.
- External file authorization.
- Collection export.
- Search ranking.
- Native interface interactions.
- iOS persistence.

The macOS continuous integration workflow uses GitHub Actions and a self-hosted macOS runner.

```mermaid
flowchart LR
    Code["Code Changes"]
    Environment["Environment Validation"]
    Lint["SwiftLint"]
    Format["SwiftFormat"]
    Build["macOS Build"]
    Analysis["Static Analysis"]
    Tests["Automated Tests"]

    Code --> Environment
    Environment --> Lint
    Lint --> Format
    Format --> Build
    Build --> Analysis
    Analysis --> Tests
```

Protocol-based abstractions and dependency injection support isolated testing through replaceable dependencies and test doubles.

The existing CI workflow primarily validates macOS. Broader automated iOS, signed Sandbox and real CloudKit validation remain opportunities for improvement.

---

## 12. Architectural Trade-offs

Every architectural decision introduces benefits and limitations.

| Decision | Benefit | Trade-off |
|---|---|---|
| MVVM | Separation of interface and presentation logic | ViewModels can accumulate coordination responsibilities |
| Protocol-based abstractions | Testability and replaceable implementations | Additional contracts and maintenance |
| Platform-specific repositories | Adaptation to platform requirements | Different persistence implementations |
| Local original files | Reduced dependence on cloud storage for large media | Originals are not universally available across devices |
| Security-Scoped Bookmarks | Access without duplicating external documents | Authorization lifecycle and device-specific bookmarks |
| Native framework integration | Richer operating system interactions | Increased platform-specific complexity |
| Local semantic search | On-device inference and progressive enhancement | Model storage and indexing costs |
| Versioned schemas | Controlled data model evolution | Historical schema maintenance |

These trade-offs reflect the balance between product requirements, platform constraints and engineering complexity.

---

## 13. Future Improvements

Potential architectural improvements include:

- Expanding automated test coverage.
- Strengthening iOS continuous integration.
- Improving diagnostics for synchronization failures.
- Validating large-library performance and scalability.
- Expanding signed Sandbox and CloudKit integration tests.
- Reducing coordination complexity in larger ViewModels.
- Improving cross-device availability of original media.
- Extending collection export support for external documents.

These opportunities represent possible future evolution rather than features currently guaranteed by the architecture.

---

## 14. Documentation Scope

This document combines the development team's architectural planning with a technical review of the implemented source code.

The architecture diagrams were reconstructed for this public showcase and are not the original planning diagrams.

The technical review was based on source code inspection. Automated tests were inspected but not executed as part of that review.

---

[Back to Reef Showcase](../README.md)
