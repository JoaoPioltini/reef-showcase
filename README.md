
<div align="center">

  <img src="https://github.com/user-attachments/assets/6e85c0b4-7f56-4b1f-bbd7-9cdad8a27ab0" width="120" alt="Reef Logo" />

  # Reef

  **Your references. Your inspiration. Your creative space.**

  A native Apple ecosystem application designed to capture,
  organize and rediscover creative references.

  ![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white)
  ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?logo=swift&logoColor=white)
  ![AppKit](https://img.shields.io/badge/AppKit-147EFB?logo=apple&logoColor=white)
  ![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)
  ![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)
  ![SwiftData](https://img.shields.io/badge/SwiftData-F05138?logo=swift&logoColor=white)
  ![CloudKit](https://img.shields.io/badge/CloudKit-147EFB?logo=icloud&logoColor=white)
  ![Core ML](https://img.shields.io/badge/Core_ML-000000?logo=apple&logoColor=white)

  [About](#about) •
  [Features](#features) •
  [Experience](#product-experience) •
  [Technology](#technology-stack) •
  [Documentation](#documentation) •
  [Team](#team)

  <img width="100%" alt="Reef Overview" src="https://github.com/user-attachments/assets/42c8f9bc-7265-4e36-830e-4778f38b8555" />

</div>

---

## About

Creative inspiration can come from anywhere. However, saving,
organizing and finding references across different platforms
can become a fragmented experience.

Reef was created to bring these references together in a
single workspace, allowing users to build their own
creative library without interrupting their workflow.

More than a reference manager, Reef explores how technology
can support the creative process, making inspiration easier
to capture, organize and rediscover.

Reef is available for at the macOS and iOS App Store.

Developed during the Final Challenge at the **Apple Developer Academy | Mackenzie**.

## Project Highlights

<div align="center">

| User Research | Usability Testing | Mac App Store Utilities | Mac App Store Paid Apps |
|:---:|:---:|:---:|:---:|
| **15 interviews** | **12 high-fidelity tests** | **#2** | **#4** |

</div>

The App Store rankings were achieved during the initial release period, before the execution of a structured marketing campaign.

## Features

- **Reference Management** — Collect and organize images,
  links, videos, documents and other creative references.

- **Personal Organization** — Structure your library
  using folders, tags and metadata.

- **Intelligent Discovery** — Explore AI-powered embeddings,
  semantic search and intelligent tag suggestions.

- **Drag and Drop** — Integrate references into existing
  creative workflows through native system interactions.

- **Cross-Device Synchronization** — Keep reference data
  synchronized across Apple devices using CloudKit.

- **Native Experience** — Built with Swift, SwiftUI and AppKit
  to integrate naturally with the Apple ecosystem.

## Product Experience

### Capture

Effortlessly capture creative references without interrupting your workflow.

<img width="100%" alt="Capture references" src="https://github.com/user-attachments/assets/8f392bd1-ac44-4f93-b7f0-46c57962bc5c" />

### Organize

Build your personal creative library using tags, notes and collections.

<img width="100%" alt="Organize references" src="https://github.com/user-attachments/assets/15458d37-9331-4858-a8aa-c7504fd77878" />

### Rediscover

Find previously saved references whenever inspiration strikes.

<img width="100%" alt="Rediscover references" src="https://github.com/user-attachments/assets/c83efc98-eb61-4e13-b142-dd7314917190" />

### Creative Workflow

Bring your references into other applications through native drag-and-drop interactions.

<img width="100%" alt="Creative workflow" src="https://github.com/user-attachments/assets/93d2a965-4be4-4ad9-b68b-2692ba89fe56" />

## Architecture

Reef was designed with maintainability, scalability and
separation of concerns in mind.

The project combines MVVM, layered architecture and
Protocol-Oriented Programming to establish clear
responsibilities between its components.

The architecture was planned before the implementation
of the main features, providing a foundation for the
continuous evolution of the application.

### Architectural Principles

- Separation of concerns
- Protocol-oriented abstractions
- Dependency injection
- Modular responsibilities
- Repository-based data access
- Testability and maintainability
- Extensible data models

**[Explore the software architecture →](./docs/ARCHITECTURE.md)**

## Technology Stack

### Application Development

| Technology | Purpose |
|---|---|
| Swift | Core programming language |
| SwiftUI | Declarative user interface |
| AppKit | Native macOS interactions, floating panels and drag-and-drop |
| UIKit | Native iOS integrations |
| Swift Concurrency | Asynchronous operations and actor isolation |

### Data and Storage

| Technology | Purpose |
|---|---|
| SwiftData | Structured data persistence |
| CloudKit | Cross-device data synchronization |
| FileManager | Local file storage and management |
| Security-Scoped Bookmarks | Authorized access to external documents |
| App Groups | Shared persistence between iOS targets |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Core ML | On-device machine learning inference |
| Vision | Optical character recognition |
| SigLIP 2 | Image and text embeddings |
| Foundation Models | Intelligent keyword generation on supported systems |
| BM25 | Lexical search ranking |
| Reciprocal Rank Fusion | Hybrid search ranking |

### Engineering and Analytics

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub Actions | Continuous integration |
| XCTest | Automated testing |
| Swift Testing | Automated testing |
| SwiftLint | Code quality and conventions |
| SwiftFormat | Code formatting |
| Firebase Analytics | Product usage analytics |
| Firebase Crashlytics | Crash reporting and stability monitoring |
| TestFlight | Beta distribution and product validation |

### Design and Product

| Tool | Purpose |
|---|---|
| Figma | Interface design and interactive prototyping |
| Kanban | Backlog management and task prioritization |

## Engineering

Reef was developed with a focus on building a sustainable
software foundation rather than simply delivering
individual features.

Throughout development, the team faced technical challenges
involving data persistence, file management, native system
integration, artificial intelligence and application architecture.

### Engineering Challenges

- Memory and storage optimization
- External file access within the macOS Sandbox
- Security-Scoped Bookmarks
- Native drag-and-drop interactions
- Data model evolution and schema migrations
- Local persistence and cloud synchronization
- On-device semantic search
- Heterogeneous web content import
- Data integrity and fault recovery
- Regression prevention and automated testing

**[Explore the engineering challenges →](./docs/ENGINEERING.md)**

## Beyond the Code

Reef was developed as a product, not just as an application.

The development process considered user needs, market
opportunities, product positioning, design and business
strategy alongside technical implementation.

The team followed an iterative, research-driven process,
combining qualitative interviews, market analysis,
prototyping, usability testing and product analytics.

### Product Development

- Product discovery
- User interviews and persona development
- Competitive analysis
- SWOT analysis
- Blue Ocean Strategy
- Iterative design and prototyping
- Usability testing
- MVP definition and prioritization
- Business model and pricing strategy
- Product analytics
- Marketing planning

**[Explore the product development journey →](./docs/PRODUCT.md)**

## Documentation

This repository documents the technical and product
development journey behind Reef.

| Document | Description |
|---|---|
| [Software Architecture](./docs/ARCHITECTURE.md) | System architecture, design patterns, persistence and architectural principles |
| [Engineering Challenges](./docs/ENGINEERING.md) | Technical challenges, implemented solutions and engineering trade-offs |
| [Product Development](./docs/PRODUCT.md) | Product discovery, market research, design, business strategy and launch |

## Team

Reef was developed during the Final Challenge at the
Apple Developer Academy | Mackenzie by a multidisciplinary team,
bringing together software development, design and product strategy.

Throughout the project, collaboration, active listening
and shared decision-making played an essential role
in shaping the final product.

| Team Member | Role | GitHub | LinkedIn |
|---|---|---|---|
| João Pedro Pioltini de Oliveira | Developer | [@JoaoPioltini](https://github.com/JoaoPioltini) | [LinkedIn](https://www.linkedin.com/in/joaopioltini/) |
| Gabriel Santos Gonçalves | Designer | [@gsgonca](https://github.com/gsgonca) | [LinkedIn](https://www.linkedin.com/in/gabriel-s-gon%C3%A7alves/) |
| André Contarelli Lima | Developer | [@AndreContarelli](https://github.com/AndreContarelli) | [LinkedIn](https://www.linkedin.com/in/andrecontarelli/) |
| Thomas Pinheiro Grandi | Developer | [@ThomasPGR](https://github.com/ThomasPGR) | [LinkedIn](https://www.linkedin.com/in/thomas-pinheiro-grandin-704bb6297/) |
| Francisco Losada Totaro | Developer | [@LosadaT](https://github.com/LosadaT) | [LinkedIn](https://www.linkedin.com/in/francisco-losada-totaro/) |

---

## Download

Reef: Reference Library is available on the App Store.

Explore a new way to capture, organize and rediscover
your creative references.

<div align="center">

<a href="https://apps.apple.com/br/app/reef-reference-library/id6800039120">
  <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" width="180" alt="Download Reef on the App Store">
</a>

[View Reef on the App Store](https://apps.apple.com/br/app/reef-reference-library/id6800039120)

</div>

---

## Project Status

The Final Challenge development cycle has been completed,
marking an important milestone in Reef's journey from
concept to a published application.

This repository serves as a public showcase of the product,
documenting its development process, software architecture,
engineering challenges and product strategy.

Beyond the final application, Reef represents the
collaborative effort of transforming an identified problem
into a real product.

---

<div align="center">

**Reef — Your references. Your inspiration. Your creative space.**

Made with care by the Reef Team.

</div>
