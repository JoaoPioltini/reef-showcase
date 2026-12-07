
# Reef — Engineering Challenges

## Overview

Building Reef involved more than implementing a set of product features. The development team faced engineering challenges related to native operating system restrictions, resource management, distributed persistence, artificial intelligence and software quality.

This document presents the technical challenges encountered throughout development, the approaches adopted to address them and the lessons learned from building a native Apple ecosystem application.

## Table of Contents

- [Memory and Storage Optimization](#1-memory-and-storage-optimization)
- [Database Evolution and Cloud Synchronization](#2-database-evolution-and-cloud-synchronization)
- [External File Access and macOS Sandbox](#3-external-file-access-and-macos-sandbox)
- [Native Drag-and-Drop](#4-native-drag-and-drop)
- [On-Device Artificial Intelligence](#5-on-device-artificial-intelligence)
- [Web Content Import](#6-web-content-import)
- [Data Integrity and Fault Recovery](#7-data-integrity-and-fault-recovery)
- [Engineering Workflow and Software Quality](#8-engineering-workflow-and-software-quality)

---

## 1. Memory and Storage Optimization

### Context

Creative reference libraries naturally contain large amounts of visual content, including high-resolution images, videos and documents.

As the library grows, efficiently storing, processing and displaying this content becomes increasingly important.

### Technical Challenge

During development, the team encountered challenges related to image processing and memory consumption.

Loading and processing visual content unnecessarily could increase resource usage, while storing original media directly in synchronized records could increase the user's cloud storage consumption.

The application needed to remain responsive without compromising access to original references.

### Engineering Approach

The team adopted several complementary strategies:

- Separation of original media from reference metadata.
- Dedicated thumbnails for visual presentation.
- Lazy loading of interface components.
- Asynchronous image processing.
- Reuse of previously processed visual content.
- On-demand access to original files.

Rather than treating every reference as a complete in-memory representation of its original content, the application uses lightweight representations for everyday browsing.

### Implementation

```mermaid
flowchart TD
    Original["Original Media"]
    Metadata["Reference Metadata"]
    Thumbnail["Generated Thumbnail"]
    Storage["Local File Storage"]
    Database["SwiftData"]
    Cloud["CloudKit"]
    Library["Lazy Library Interface"]
    Request["Original File Requested"]

    Original --> Storage
    Original --> Thumbnail
    Thumbnail --> Database
    Metadata --> Database
    Database <--> Cloud
    Database --> Library
    Library --> Request
    Request --> Storage
```

Original media is primarily stored in application-managed local storage on macOS.

Metadata and thumbnails are persisted separately, allowing the library to display references without loading their complete original content.

The interface was also adapted to use lazy and asynchronous processing, reducing unnecessary work and enabling the reuse of processed images.

### Outcome

These changes were designed to:

- Reduce unnecessary memory allocation.
- Avoid repeated image processing.
- Reduce the need to synchronize large media payloads.
- Improve interface responsiveness.
- Support the growth of reference libraries.

### Trade-offs

Separating original files from synchronized metadata introduces additional storage coordination responsibilities.

It also means that the availability of a synchronized reference does not necessarily guarantee access to its original file on another device.

---

## 2. Database Evolution and Cloud Synchronization

### Context

Reef's data model evolved throughout development as new product requirements emerged.

Features such as trash management, video references and improved thumbnail storage required changes to existing persistent entities.

### Technical Challenge

Updating persistent entities became a challenge when existing application data needed to remain compatible with newer versions of the application.

Changing a data model without an appropriate migration strategy can introduce compatibility problems and prevent existing stores from being opened correctly.

Cloud synchronization introduces additional complexity because multiple devices may interact with persistent data.

### Engineering Approach

The team introduced explicit schema versioning and a migration plan to manage the evolution of the application's data model.

Instead of treating the database schema as a static implementation detail, the team began treating it as a versioned contract.

### Implementation

The application maintains multiple historical schemas.

```mermaid
flowchart LR
    V1["Schema V1"]
    V11["Schema V1.1"]
    V2["Schema V2"]
    V3["Schema V3"]
    V4["Schema V4"]

    V1 --> V11 --> V2 --> V3 --> V4
```

| Version | Main Evolution |
|---|---|
| V1 | Initial persistence structure |
| V1.1 | Trash and deletion metadata |
| V2 | Dedicated thumbnail entities |
| V3 | Video reference payloads |
| V4 | Reference identifiers preserved in deletion history |

The `ReefMigrationPlan` defines the transitions between schema versions.

Structural migrations are complemented by application-level operations responsible for reorganizing existing media and legacy data.

### Cross-Device Media Transfer

The synchronization architecture also supports transferring images imported on iOS to macOS.

```mermaid
sequenceDiagram
    participant I as iOS Application
    participant S as SwiftData
    participant C as CloudKit
    participant M as macOS Application
    participant F as Local File Storage

    I->>S: Saves image and metadata
    S-->>C: Synchronizes records
    C-->>M: Delivers synchronized data
    M->>F: Materializes original image
    M->>M: Updates local file reference
    M->>M: Clears temporary image payload
```

The original image payload acts as a temporary transport mechanism rather than permanent cloud-based original file storage.

### Outcome

Explicit schema versioning established a foundation for:

- Controlled data model evolution.
- Compatibility with previous database versions.
- Preservation of existing user data during supported migrations.
- Continued development of persistence-dependent features.

### Trade-offs

Versioned schemas introduce maintenance responsibilities.

Cloud synchronization also requires validation beyond isolated persistence tests, particularly when considering multiple devices, offline behavior and distributed conflicts.

---

## 3. External File Access and macOS Sandbox

### Context

Reef allows users to organize documents that already exist within their creative workflows.

Duplicating every imported document would introduce unnecessary storage consumption and could disconnect references from their original files.

### Technical Challenge

Receiving the path of a file does not guarantee permanent authorization to access it.

The macOS App Sandbox restricts access to resources outside the application's container, affecting:

- File import.
- Document opening.
- Thumbnail generation.
- Quick Look previews.
- Drag-and-drop operations.
- File export.

A file URL identifies a resource but does not independently grant persistent access to it.

### Engineering Approach

The team established two different file management strategies.

| Reference Type | Storage Strategy |
|---|---|
| Images | Application-managed internal files |
| Videos | Application-managed internal files |
| External documents | Original files remain in their existing locations |
| Web references | URLs and associated metadata |

External documents are represented through metadata, their original URL and a locally stored Security-Scoped Bookmark.

This allows Reef to maintain references without unnecessarily duplicating documents.

### Implementation

The `ExternalFileAccessService` centralizes the management of external file authorization.

Its responsibilities include:

- Bookmark registration.
- Bookmark resolution.
- Access validation.
- Renewal of stale bookmarks.
- Creation of authorized access sessions.
- Resource release.

```mermaid
sequenceDiagram
    participant U as User
    participant R as Reef
    participant B as Bookmark Storage
    participant OS as macOS
    participant F as External File

    U->>R: Imports document
    R->>OS: Creates security-scoped bookmark
    R->>B: Stores bookmark locally

    Note over R,B: Application may restart

    U->>R: Requests document
    R->>B: Retrieves bookmark
    R->>OS: Resolves authorization
    R->>OS: Starts resource access
    R->>F: Performs authorized operation
    R->>OS: Stops resource access
```

Access is maintained for the duration of the relevant operation and released when the session ends.

### Outcome

This approach enables Reef to:

- Reopen authorized external documents.
- Preserve the user's original file organization.
- Avoid unnecessary document duplication.
- Generate previews when authorized access is available.
- Respect macOS Sandbox restrictions.

### Trade-offs

Bookmarks are local authorization artifacts.

External documents may become unavailable if their original files are removed, their locations become inaccessible or authorization can no longer be resolved.

Synchronizing document metadata does not transfer the original file or its local authorization to another device.

---

## 4. Native Drag-and-Drop

### Context

Reef was designed to integrate into existing creative workflows.

Users should be able to move references from their library into Finder and other applications without relying exclusively on traditional export dialogs.

### Technical Challenge

Native drag-and-drop involves more than transferring a file path.

When dragging an externally managed document, the application must ensure that the resource remains authorized during the drag operation.

Authorization acquired for an earlier operation may no longer be active when a new drag begins.

Additionally, exporting an individual reference and exporting an entire collection require different approaches.

### Engineering Approach

The team combined SwiftUI with native AppKit integrations to manage drag operations and file authorization.

For external documents, the solution was to acquire access when the drag begins and retain the authorization session throughout the operation.

### Implementation

```mermaid
sequenceDiagram
    participant U as User
    participant D as Drag Adapter
    participant A as ExternalFileAccessService
    participant OS as macOS
    participant T as Destination Application

    U->>D: Begins dragging reference
    D->>A: Requests access session
    A->>OS: Resolves bookmark
    A->>OS: Starts authorized access
    A-->>D: Returns active session
    D->>T: Provides native drag payload
    Note over D,A: Access session remains active
    T-->>D: Drag operation ends
    D->>A: Releases session
    A->>OS: Stops authorized access
```

For individual references, native drag adapters provide file URLs and appropriate pasteboard representations.

For collections, the application uses `NSFilePromiseProvider` and temporary staging to prepare exported content.

Collection export also handles:

- File name collisions.
- Original image and video files.
- Web location files.
- Temporary export directories.
- Publication after preparation completes.

### Outcome

The implementation supports native reference dragging and collection export while respecting the resource lifecycle imposed by macOS.

It also allows Reef to integrate more naturally with other applications used during creative work.

### Trade-offs

Native drag-and-drop introduces platform-specific complexity.

Collection export currently represents `LinkReference` objects as web location files, including references representing external documents.

Exporting the original bytes of every external document remains an opportunity for future improvement.

---

## 5. On-Device Artificial Intelligence

### Context

Traditional reference organization depends heavily on manual tagging, file names and user-provided descriptions.

The team wanted Reef to support reference discovery based on visual content and semantic relationships.

### Technical Challenge

Selecting an appropriate machine learning solution required balancing several factors:

- Visual recognition quality.
- Model size.
- Local execution.
- Commercial usage considerations.
- Integration with the Apple ecosystem.
- Computational requirements.

A model that performs well experimentally may not necessarily be appropriate for distribution within a consumer application.

### Model Evaluation

During development, the team explored multiple approaches.

| Approach | Evaluation |
|---|---|
| Apple Intelligence | Explored for image description and content understanding, but its recognition precision did not fully meet the team's expectations during evaluation. |
| CLIP-based models | Explored as an approach to visual and textual similarity. Availability and usage restrictions of the evaluated implementations were considered. |
| SigLIP | Selected based on the team's assessment of model size, capabilities and suitability for commercial application integration. |

The selection process considered practical product requirements rather than relying exclusively on model capabilities.

### Engineering Approach

The team adopted a hybrid search architecture.

Instead of making the entire search experience dependent on a single machine learning model, Reef combines multiple information sources.

```mermaid
flowchart TD
    Image["Image Reference"]

    Image --> OCR["Optical Character Recognition"]
    Image --> Color["Dominant Color Extraction"]
    Image --> AI["Generated Keywords"]
    Image --> SigLIP["SigLIP 2 Embeddings"]

    Metadata["Metadata and Notes"]

    OCR --> Index["Local Search Index"]
    Color --> Index
    AI --> Index
    SigLIP --> Index
    Metadata --> Index

    Query["User Query"]

    Query --> Lexical["Lexical Search - BM25"]
    Query --> Semantic["Semantic Search"]

    Index --> Lexical
    Index --> Semantic

    Lexical --> Fusion["Reciprocal Rank Fusion"]
    Semantic --> Fusion

    Fusion --> Results["Ranked References"]
```

### Implementation

The search system combines:

- Metadata and user notes.
- OCR through Apple's Vision framework.
- Dominant color extraction.
- Generated keywords when supported.
- SigLIP 2 image and text embeddings.
- BM25 lexical ranking.
- Vector similarity.
- Reciprocal Rank Fusion.

SigLIP 2 is executed locally through Core ML after an optional model download.

Model files are validated using SHA-256 hashes defined in a bundled manifest.

### Semantic Search

Image and text embeddings allow the application to compare visual content with textual queries.

This makes it possible to retrieve references based on semantic similarity rather than relying exclusively on exact keyword matches.

For example, a conceptual query such as:

> Minimalist architecture with warm colors

can use multiple search signals even when those exact words are absent from the reference title.

### Progressive Enhancement

An important engineering decision was to avoid making the entire search experience dependent on optional machine learning models.

Metadata search, OCR and color extraction remain available independently of SigLIP.

```mermaid
flowchart TD
    Search["Search Request"]
    Available{"Semantic Model Available?"}

    Search --> Available

    Available -->|Yes| Hybrid["Lexical + Semantic Search"]
    Available -->|No| Standard["Lexical Search"]

    Hybrid --> Results["Search Results"]
    Standard --> Results
```

### Outcome

The architecture supports:

- Semantic reference discovery.
- Visual similarity.
- Text recognition within images.
- Color-based discovery.
- Suggestions based on existing tags.
- Search functionality without mandatory model installation.

### Trade-offs

Local machine learning introduces model storage, indexing and computational costs.

Recognition quality also varies depending on image content and model capabilities.

The model evaluation described here reflects the team's development experience rather than a formal comparative benchmark.

---

## 6. Web Content Import

### Context

Creative inspiration frequently originates from websites, online portfolios, social platforms and other internet resources.

Reef needed to support capturing references from these environments without requiring users to manually download and organize every resource.

### Technical Challenge

Web content is inherently heterogeneous.

Different sources may provide:

- Direct image URLs.
- Video resources.
- HTML pages.
- Link metadata.
- Redirected resources.
- Clipboard representations.
- Temporary files.
- Incomplete or unexpected content.

A URL alone does not necessarily provide enough information to determine how a reference should be processed.

### Engineering Approach

The team separated content detection, metadata extraction and reference construction into specialized responsibilities.

Rather than implementing a single import operation for every web resource, the application uses an import pipeline that selects an appropriate processing strategy.

### Implementation

```mermaid
flowchart TD
    Input["Web URL or Shared Content"]
    Detection["Content Detection"]
    Classification{"Resource Type"}

    Input --> Detection
    Detection --> Classification

    Classification -->|Image| Image["Image Processing"]
    Classification -->|Video| Video["Video Processing"]
    Classification -->|Web Page| Metadata["Link Metadata Extraction"]
    Classification -->|Unsupported or Failed| Error["Import Failure Handling"]

    Image --> Reference["Domain Reference"]
    Video --> Reference
    Metadata --> Reference

    Reference --> Persistence["Persistence"]
    Persistence --> Library["Reference Library"]
```

The import architecture includes specialized components responsible for:

- Interpreting incoming content representations.
- Classifying resources.
- Downloading supported content.
- Extracting metadata.
- Generating previews.
- Constructing domain references.
- Persisting imported references.

### Outcome

The modular import pipeline provides a foundation for handling multiple content types without concentrating all processing logic in a single component.

It also makes individual import strategies easier to maintain and extend.

### Trade-offs

External content remains outside the application's control.

Changes to websites, unavailable resources, network failures and unsupported formats may affect import behavior.

The architecture must therefore accommodate failures rather than assume that every internet resource can be imported successfully.

---

## 7. Data Integrity and Fault Recovery

### Context

Reef manages structured database records alongside physical files.

Deleting a reference may involve database changes, local media, thumbnails, external bookmarks and synchronized records.

### Technical Challenge

Database operations and file system operations do not share a single atomic transaction.

A failure between these operations could leave:

- Unreferenced internal files.
- Incomplete cleanup operations.
- Inconsistent local storage.
- Files removed before database changes are confirmed.

Cloud synchronization introduces additional complexity because a deletion may originate on another device.

### Engineering Approach

The application separates logical deletion from physical file cleanup.

The implemented cleanup architecture uses durable deletion receipts and validation before removing application-managed resources.

### Implementation

```mermaid
flowchart TD
    Delete["Permanent Deletion Requested"]
    Receipt["Prepare Durable Cleanup Receipt"]
    Database["Commit Database Deletion"]
    Confirmed{"Deletion Confirmed?"}

    Delete --> Receipt
    Receipt --> Database
    Database --> Confirmed

    Confirmed -->|No| Stop["Do Not Remove Physical Files"]
    Confirmed -->|Yes| Validate["Validate File Ownership and References"]

    Validate --> Cleanup["Attempt Physical Cleanup"]
    Cleanup --> Success{"Cleanup Successful?"}

    Success -->|Yes| Complete["Complete Cleanup"]
    Success -->|No| Retry["Retain Pending Receipt"]
    Retry --> Validate
```

The cleanup mechanism distinguishes between:

- Recoverable trash.
- Permanent deletion.
- Physical file removal.
- Pending cleanup operations.
- Storage inventory.

For synchronized deletions, persistent history and preserved reference identifiers provide evidence for processing cleanup operations.

The absence of a database record alone is not considered sufficient authorization to delete a physical file.

Additional protections include validation of file identity, ownership and shared paths.

### Outcome

This design provides mechanisms for:

- Retrying failed cleanup operations.
- Reducing premature file deletion risks.
- Recovering from interrupted cleanup.
- Distinguishing diagnostic inventory from deletion authorization.

### Trade-offs

Durable cleanup introduces additional state and coordination responsibilities.

Real-world distributed failure scenarios still require integration testing across supported operating system versions and devices.

---

## 8. Engineering Workflow and Software Quality

### Context

Reef was developed collaboratively by a multidisciplinary team.

Multiple developers worked on different features while sharing the same application architecture and codebase.

Maintaining consistency across parallel development required both technical standards and effective collaboration.

### Development Workflow

The team adopted a feature-oriented Git workflow.

Individual functionalities were developed in dedicated branches before being integrated into the shared development branch.

GitHub was used for version control and collaboration, while GitHub Actions provided continuous integration.

```mermaid
flowchart TD
    FeatureA["Feature Branch A"]
    FeatureB["Feature Branch B"]
    FeatureC["Feature Branch C"]

    FeatureA --> Integration["Integration into dev"]
    FeatureB --> Integration
    FeatureC --> Integration

    Integration --> CI["GitHub Actions"]

    CI --> Environment["Environment Validation"]
    Environment --> Lint["SwiftLint"]
    Lint --> Format["SwiftFormat"]
    Format --> Build["macOS Build"]
    Build --> Analysis["Static Analysis"]
    Analysis --> Tests["Automated Tests"]

    Tests --> Result{"Validation Result"}

    Result -->|Passed| Success["Successful Validation"]
    Result -->|Failed| Fix["Investigate and Correct"]
```

### Continuous Integration

The implemented macOS CI workflow includes:

| Stage | Purpose |
|---|---|
| Environment validation | Verify development environment requirements |
| SwiftLint | Identify code quality and convention violations |
| SwiftFormat | Validate formatting consistency |
| Build | Verify that the macOS target compiles |
| Static analysis | Analyze selected code and import requirements |
| Automated tests | Validate covered application behavior |

The workflow runs through GitHub Actions using a self-hosted macOS runner.

### Testability

Protocol-oriented abstractions and dependency injection were introduced as architectural foundations to support testing.

The project includes XCTest and Swift Testing suites covering areas such as:

- Repository operations.
- Database migrations.
- File management.
- Import and export.
- External file authorization.
- Search components.
- User interface interactions.

### Challenges Encountered

Despite having a continuous integration pipeline, the team encountered situations where functionalities required additional adjustments after integration.

Insufficient code reviews and incomplete test coverage contributed to implementations that did not fully meet the expected behavior.

These experiences demonstrated an important distinction:

> Passing automated validation does not necessarily mean that a feature satisfies every product requirement.

Continuous integration can identify compilation errors, formatting violations and regressions covered by existing tests.

However, it cannot independently guarantee that all user interactions, edge cases and architectural expectations have been addressed.

### Process Improvements

Throughout development, the team reinforced its integration practices through:

- Additional validation before integration.
- Increased attention to code reviews.
- Expansion of relevant tests.
- Greater consideration of edge cases.
- Stronger communication between developers.

### Outcome

The development process evolved alongside the application.

The experience reinforced the importance of treating software quality as a continuous engineering responsibility rather than a final development stage.

### Remaining Opportunities

The existing workflow primarily validates the macOS target.

Future improvements could include:

- Automated iOS build and test validation.
- Broader user interface test coverage.
- Signed Sandbox integration tests.
- Real CloudKit synchronization tests.
- More consistent code review requirements.

---

## Engineering Summary

The development of Reef required balancing product requirements with technical constraints.

| Engineering Challenge | Adopted Approach |
|---|---|
| Memory consumption | Lazy loading, asynchronous processing and lightweight references |
| Cloud storage usage | Dedicated thumbnails and separation of original media |
| Database evolution | Versioned schemas and explicit migration plans |
| External file authorization | Security-Scoped Bookmarks |
| Native file interaction | AppKit adapters and resource access sessions |
| Intelligent discovery | Hybrid lexical and semantic search |
| Heterogeneous web content | Specialized import pipeline |
| Data integrity | Durable cleanup receipts and validation |
| Parallel development | Feature branches and continuous integration |
| Software quality | Automated testing and reinforced integration practices |

These challenges demonstrate that engineering decisions are not isolated from product development.

Storage strategies influence user experience. Operating system restrictions shape application behavior. Machine learning decisions affect distribution requirements. Development processes influence the reliability of the final product.

Reef represents the team's experience in navigating these relationships while transforming an initial product concept into a published application.

---

## Documentation Scope

This document combines the development team's account of the engineering process with a technical review of the implemented source code.

The technical diagrams were reconstructed for this public showcase.

Performance improvements are described qualitatively because comparative benchmark measurements were not provided.

The source code review inspected existing automated tests but did not execute them.

---

## Related Documentation

- [Software Architecture](ARCHITECTURE.md)
- [Architectural Decisions](DECISIONS.md)
- [Lessons Learned](LESSONS_LEARNED.md)

[Back to Reef Showcase](../README.md)
