
# Reef — From Discovery to Launch

## Overview

Reef was developed during the Final Challenge at the Apple Developer Academy | Mackenzie by a multidisciplinary team combining software development, design and product strategy.

The project began with a shared ambition: to build a native macOS utility that addressed a meaningful problem and became part of people's everyday workflows.

Rather than starting with a predefined solution, the team investigated the Apple ecosystem, conducted user research, explored market opportunities and progressively refined its understanding of the problem.

The result was Reef, a creative reference library designed to help designers and creative professionals capture, organize and rediscover inspiration without interrupting their creative process.

### Project Highlights

| Indicator | Result |
|---|---|
| Target audience interviews | 15 |
| High-fidelity usability tests | 12 |
| Prototype stages | Low, medium and high fidelity |
| Distribution | Apple App Store |
| Mac App Store Utilities ranking | #2 achieved |
| Mac App Store paid apps ranking | #4 achieved |
| Product analytics | Firebase Analytics |
| Development methodology | Iterative, sprint-based development with Kanban |

---

## Table of Contents

- [Product Discovery](#1-product-discovery)
- [User Research](#2-user-research)
- [Market Research and Competitive Analysis](#3-market-research-and-competitive-analysis)
- [Target Audience](#4-target-audience)
- [Product Vision and Value Proposition](#5-product-vision-and-value-proposition)
- [Design and User Experience](#6-design-and-user-experience)
- [MVP and Product Prioritization](#7-mvp-and-product-prioritization)
- [Business Model and Pricing Strategy](#8-business-model-and-pricing-strategy)
- [Product Management](#9-product-management)
- [Launch and Market Reception](#10-launch-and-market-reception)
- [Product Analytics and Continuous Discovery](#11-product-analytics-and-continuous-discovery)
- [Future Product Direction](#12-future-product-direction)

---

## 1. Product Discovery

### Starting with a Problem, Not a Solution

The initial objective was to create a useful native macOS application that people would genuinely integrate into their daily routines.

At the beginning of the project, the team had not yet defined a specific audience or product concept.

The discovery process started with a broader investigation of the macOS ecosystem, existing applications, user behaviors and recurring difficulties.

Initial interviews focused on general Mac users.

As research progressed, recurring patterns led the team toward designers and creative professionals, whose workflows frequently involved collecting and revisiting visual references.

```mermaid
flowchart TD
    A["Initial Exploration of the macOS Ecosystem"]
    B["Interviews with General Mac Users"]
    C["Identification of Recurring Pain Points"]
    D["Focused Research with Creative Professionals"]
    E["Reference Management Problem"]
    F["Product Opportunity"]
    G["Reef"]

    A --> B --> C --> D --> E --> F --> G
```

### Problem Statement

Creative professionals frequently collect references from different applications, websites, documents and local files.

However, these references can become fragmented across multiple environments, making them increasingly difficult to organize and retrieve.

Finding previously saved inspiration often requires interrupting the current creative activity, switching applications and searching through different storage locations.

The opportunity was not simply to create another place to store references, but to improve the relationship between reference management and the creative workflow itself.

### Product Opportunity

How might we help creative professionals capture, organize and rediscover references without interrupting their creative process?

This question became a foundation for the development of Reef.

---

## 2. User Research

### Research Process

The team conducted 15 interviews with members of the target audience to better understand their behaviors, workflows and difficulties.

The research explored:

- How creative professionals discover inspiration.
- Where they save references.
- How they organize visual content.
- How they retrieve previously collected material.
- How reference management affects their creative workflows.
- Which tools and applications they use.

The interviews helped the team move from a broad utility application concept toward a more focused product opportunity.

### Key Findings

#### Reference Fragmentation

Creative references were distributed across different applications, websites, folders and storage systems.

This fragmentation made it difficult to maintain a consistent personal reference library.

#### Context Switching

Searching for references frequently required users to interrupt their current activity and navigate between multiple applications and windows.

Reference management could become a distraction from the creative work it was intended to support.

#### Organization and Retrieval

Saving a reference was only part of the problem.

As collections grew, finding previously saved content became increasingly difficult, particularly when users could not remember file names, locations or exact keywords.

### From Insights to Product Opportunities

| Research Insight | Product Opportunity |
|---|---|
| References distributed across multiple environments | Centralized reference library |
| Frequent context switching | Lightweight, accessible interface |
| Difficulty organizing references | Groups, tags and structured organization |
| Difficulty finding previously saved content | Semantic and visual search |
| Different devices used during creative activities | Cross-platform reference management |
| Manual organization effort | Intelligent tag suggestions |

These findings informed the product's direction and subsequent design decisions.

---

## 3. Market Research and Competitive Analysis

User research was complemented by an investigation of existing products and the broader reference management market.

The team analyzed competing applications to understand their capabilities, positioning, interaction models and potential limitations.

### Strategic Analysis

The research process included:

- Competitive analysis.
- SWOT analysis.
- Blue Ocean Strategy.
- Feature and positioning comparisons.
- Identification of underserved product opportunities.

The objective was not simply to reproduce existing solutions, but to understand where Reef could offer a differentiated experience.

### Identified Opportunities

The competitive research highlighted several characteristics that could contribute to Reef's positioning:

| Opportunity | Product Direction |
|---|---|
| Lightweight application experience | Minimize unnecessary interface and resource complexity |
| Reduced window switching | Make references accessible within the creative workflow |
| Non-intrusive interaction | Support rather than compete with the user's primary application |
| Scalability | Accommodate growing reference collections |
| Cross-platform experience | Extend reference management across Apple devices |
| Intelligent discovery | Reduce dependence on exact keywords and manual organization |

Within the competitive landscape explored by the team, cross-platform integration and AI-powered reference discovery were identified as promising differentiation opportunities.

### Blue Ocean Perspective

Reef's positioning was informed by the opportunity to combine reference organization, native workflow integration and intelligent discovery.

The following framework summarizes that product direction.

| Eliminate | Reduce |
|---|---|
| Unnecessary steps in reference capture | Context switching |
| Dependence on exact search keywords | Interface complexity |
| Fragmented reference management | Manual organization effort |

| Raise | Create |
|---|---|
| Accessibility of saved references | An integrated creative reference experience |
| Workflow continuity | Semantic and visual discovery |
| Native platform integration | Intelligent organization assistance |

This framework represents a retrospective synthesis of the product direction established during market research.

---

## 4. Target Audience

Reef was designed primarily for designers and creative professionals who regularly collect visual inspiration.

The team developed a persona to consolidate recurring characteristics identified during user research and guide product decisions.

### Primary Audience

- Designers.
- Visual creators.
- Creative professionals.
- Individuals who maintain personal inspiration libraries.

### Core User Needs

| Need | Description |
|---|---|
| Capture | Save inspiration with minimal interruption |
| Organization | Structure references as collections grow |
| Retrieval | Find previously saved content efficiently |
| Accessibility | Access references when they are needed |
| Workflow continuity | Remain focused on the primary creative activity |
| Flexibility | Organize different types of creative material |

The product was designed around these needs rather than around a predefined list of technical capabilities.

---

## 5. Product Vision and Value Proposition

### Product Vision

To make creative inspiration easier to capture, organize and rediscover while preserving the user's creative flow.

### Value Proposition

Reef brings creative references together in a lightweight, native workspace that supports the creative process rather than competing with it.

The product combines reference management, intelligent discovery and native Apple ecosystem integration.

### Product Pillars

#### Capture

Reduce friction when saving inspiration from different sources.

#### Organize

Provide flexible organization through groups, tags and reference metadata.

#### Rediscover

Help users find previously saved references through traditional and intelligent search mechanisms.

#### Integrate

Make references accessible within existing creative workflows through native interactions.

```mermaid
flowchart LR
    Capture["Capture"]
    Organize["Organize"]
    Rediscover["Rediscover"]
    Integrate["Use in Creative Workflow"]

    Capture --> Organize
    Organize --> Rediscover
    Rediscover --> Integrate
    Integrate --> Capture
```

### Product Differentiation

Reef's differentiation is based on the combination of:

- AI-powered semantic search.
- Intelligent tag suggestions.
- Cross-platform Apple ecosystem integration.
- Native drag-and-drop interactions.
- Lightweight interface design.
- Non-intrusive reference accessibility.

Rather than positioning itself as another application demanding the user's full attention, Reef was designed to complement the tools already present in the creative workflow.

---

## 6. Design and User Experience

### Iterative Design Process

The interface was developed through multiple stages of prototyping and validation.

Figma was used to explore interaction models, visual concepts and interface behavior before and throughout implementation.

The design process included:

- Low-fidelity prototypes.
- Medium-fidelity prototypes.
- High-fidelity prototypes.
- Usability testing.
- Feedback analysis.
- Iterative refinement.

```mermaid
flowchart TD
    Research["User Research"]
    Low["Low-Fidelity Prototype"]
    Test1["Usability Testing"]
    Medium["Medium-Fidelity Prototype"]
    Test2["Usability Testing"]
    High["High-Fidelity Prototype"]
    Test3["12 High-Fidelity Usability Tests"]
    Implementation["Product Implementation"]
    TestFlight["TestFlight Feedback"]
    Product["Product Refinement"]

    Research --> Low --> Test1
    Test1 --> Medium --> Test2
    Test2 --> High --> Test3
    Test3 --> Implementation
    Implementation --> TestFlight
    TestFlight --> Product

    Test1 -.-> Low
    Test2 -.-> Medium
    Test3 -.-> High
    Product -.-> Research
```

The process was iterative rather than strictly linear. Research and feedback continued to influence product decisions throughout development.

### Low-Fidelity Prototyping

The initial prototypes focused on exploring the application's structure and interaction concepts before committing to detailed visual decisions.

<!-- Optional: Add original low-fidelity prototype images. -->

### Medium-Fidelity Prototyping

The medium-fidelity stage refined the organization of interface elements, navigation and interaction behavior.

<!-- Optional: Add original medium-fidelity prototype images. -->

### High-Fidelity Prototyping

High-fidelity prototypes brought the experience closer to the intended final product.

The team conducted 12 usability tests during this stage, using feedback to refine the interface and interaction patterns.

<!-- Optional: Add original high-fidelity prototype images. -->

### Product Validation through TestFlight

TestFlight provided an additional feedback channel once the application became available in functional builds.

Feedback from actual application usage complemented the findings obtained through prototype testing.

### Experience Principles

The design process was guided by the following principles:

| Principle | Product Application |
|---|---|
| Low friction | Minimize the effort required to capture references |
| Non-intrusive interaction | Preserve focus on the user's primary creative activity |
| Accessibility | Make saved inspiration readily available |
| Native experience | Respect Apple platform interaction conventions |
| Progressive complexity | Support larger collections without overwhelming users |

The final interface emerged from the combination of user research, prototype validation, technical implementation and continuous feedback.

---

## 7. MVP and Product Prioritization

The development team adopted an MVP-oriented approach to product planning.

Rather than attempting to implement every identified opportunity simultaneously, the team prioritized the capabilities required to establish a functional and valuable reference management experience.

### Core Product Capabilities

The product backlog was organized around capabilities such as:

- Reference capture.
- Reference persistence.
- Library visualization.
- Groups and tags.
- Reference retrieval.
- Native file interactions.
- Cross-device synchronization.
- Intelligent discovery.

### Prioritization Process

The team used a Kanban board to organize the backlog and establish development priorities.

Priorities evolved throughout the project as new information became available through:

- User research.
- Usability testing.
- Technical investigations.
- Implementation constraints.
- Product feedback.
- Emerging opportunities.

```mermaid
flowchart LR
    Research["Research and Feedback"]
    Backlog["Product Backlog"]
    Priority["Prioritization"]
    Sprint["Development Sprint"]
    Validation["Product Validation"]

    Research --> Backlog
    Backlog --> Priority
    Priority --> Sprint
    Sprint --> Validation
    Validation --> Research
```

This approach allowed the team to maintain a clear product direction while adapting the implementation to new findings.

The MVP served as a foundation for continued development rather than a fixed specification that could not evolve.

---

## 8. Business Model and Pricing Strategy

Reef was developed with commercial product considerations alongside its technical and design objectives.

The team explored a pricing strategy that would balance accessibility, early adoption and long-term sustainability.

### Initial Pricing Strategy

During the launch presentation, the team introduced Reef at an initial price of BRL 15, with all available features included.

The introductory pricing strategy was intended to:

- Reduce the initial barrier to adoption.
- Encourage early users to experience the product.
- Collect real-world product feedback.
- Understand how customers use the application.
- Support future pricing decisions with additional evidence.

### Proposed Long-Term Business Model

The team presented a future hybrid monetization strategy combining a one-time purchase with an optional subscription.

| Offering | Proposed Price | Value Proposition |
|---|---|---|
| Introductory Reef | BRL 15 | Access to the available product features during the initial launch period |
| Reef | BRL 30, one-time purchase | Core macOS reference capture and organization |
| Reef Plus | BRL 5 per month | iCloud synchronization and AI-powered search |

The proposed model separates the core reference management experience from additional capabilities that extend the product's value.

```mermaid
flowchart TD
    Launch["Introductory Launch"]
    Early["Early Adoption"]
    Feedback["Product Usage and Feedback"]
    Learning["Business Model Validation"]

    Launch --> Early --> Feedback --> Learning

    Learning --> Base["Proposed Core Product"]
    Learning --> Plus["Proposed Reef Plus"]

    Base --> Purchase["One-Time Purchase"]
    Plus --> Subscription["Optional Subscription"]
```

### Strategic Rationale

The pricing proposal was designed to allow users to own the core application through a one-time purchase while offering additional capabilities through an optional recurring plan.

The introductory launch period was also intended to provide an opportunity to learn about actual product usage before committing to a long-term monetization structure.

### Business Model Validation

The long-term pricing structure remains a proposed strategy rather than a validated business model.

Further evaluation should consider:

- Customer willingness to pay.
- Conversion rates.
- Feature adoption.
- Customer retention.
- Operating and distribution costs.
- Subscription demand.
- Long-term product sustainability.

The proposed Reef Plus offering should not be interpreted as confirmation that the subscription is currently available.

---

## 9. Product Management

Reef was developed collaboratively through an iterative product management process.

The team combined Kanban-based task organization with sprint planning and frequent communication.

### Development Organization

The workflow included:

- Product backlog management.
- Sprint planning.
- Kanban-based task tracking.
- Frequent daily meetings.
- Continuous prioritization.
- Cross-functional collaboration.
- Incremental product validation.

### Team Collaboration

Responsibilities evolved naturally throughout development according to product priorities, individual capabilities and technical requirements.

Rather than establishing completely isolated areas of ownership, the team collaborated across development, design and product decisions.

This allowed the project to benefit from different perspectives while maintaining a shared product vision.

### Development Cycle

```mermaid
flowchart LR
    Backlog["Backlog"]
    Planning["Sprint Planning"]
    Development["Development"]
    Integration["Integration and Validation"]
    Feedback["Feedback"]
    Review["Priority Review"]

    Backlog --> Planning
    Planning --> Development
    Development --> Integration
    Integration --> Feedback
    Feedback --> Review
    Review --> Backlog
```

Product management and engineering practices evolved together throughout the project.

For additional information about technical collaboration, continuous integration and software quality, see the [Engineering documentation](ENGINEERING.md).

---

## 10. Launch and Market Reception

Reef was published on the Apple App Store, transforming the project from a research and development initiative into a publicly available product.

### Initial Market Reception

During its initial release period, Reef achieved the following Mac App Store rankings:

| Category | Position Achieved |
|---|---|
| Utilities | #2 |
| Overall Paid Apps | #4 |

These positions were achieved before the execution of a structured marketing campaign.

The initial market reception provided an encouraging signal of product visibility and early interest.

<!-- Optional: Add original App Store ranking screenshots. -->

### Launch Strategy

The initial launch focused on making the product available, observing user behavior and collecting feedback.

Rather than immediately executing a comprehensive marketing strategy, the team prioritized learning from real-world product usage.

### Product Availability

<div align="center">

<a href="https://apps.apple.com/br/app/reef-reference-library/id6800039120">
  <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" width="180" alt="Download Reef on the App Store">
</a>

[View Reef on the App Store](https://apps.apple.com/br/app/reef-reference-library/id6800039120)

</div>

### Marketing Direction

A comprehensive marketing strategy remains an area of future development.

The team intends to use product analytics, customer feedback and early market observations to inform subsequent positioning, communication and acquisition initiatives.

The initial App Store rankings represent early market signals rather than definitive evidence of long-term product-market fit.

---

## 11. Product Analytics and Continuous Discovery

Publishing Reef introduced a new stage of product discovery.

While interviews and usability tests helped the team understand user needs before launch, product analytics created an opportunity to observe how users interact with the actual application.

### Analytics Infrastructure

Reef integrates Firebase Analytics and Crashlytics to support product analysis and application reliability monitoring.

The collected information includes signals related to:

- Imported reference formats.
- Feature usage.
- Application interactions.
- Crash reports.
- Application stability.

### From Data to Product Decisions

| Observed Signal | Potential Product Decision |
|---|---|
| Imported reference formats | Prioritize support and improvements for frequently used content types |
| Feature usage | Identify valuable capabilities and opportunities for refinement |
| Interaction patterns | Investigate workflow friction and usability improvements |
| Crash reports | Prioritize reliability and stability fixes |
| TestFlight feedback | Validate issues and identify unmet user needs |
| App Store performance | Inform positioning and future acquisition strategies |

```mermaid
flowchart TD
    Usage["Real Product Usage"]
    Analytics["Firebase Analytics"]
    Crashes["Crashlytics"]
    Feedback["User Feedback"]

    Usage --> Analytics
    Usage --> Crashes
    Usage --> Feedback

    Analytics --> Insights["Product Insights"]
    Crashes --> Insights
    Feedback --> Insights

    Insights --> Priorities["Product Prioritization"]
    Priorities --> Improvements["Product Improvements"]
    Improvements --> Usage
```

### Continuous Product Discovery

The team's approach recognizes that product discovery does not end when an application is published.

Real-world usage can reveal behaviors, requirements and opportunities that were not apparent during initial research or prototype testing.

Analytics and qualitative feedback provide complementary perspectives for future product decisions.

---

## 12. Future Product Direction

The publication of Reef represents an important milestone rather than the conclusion of its product development journey.

Future opportunities include:

### Product Experience

- Further reducing friction in reference capture.
- Refining organization and retrieval workflows.
- Improving intelligent search and tag suggestions.
- Strengthening the cross-platform experience.

### Business Development

- Validating willingness to pay.
- Evaluating the proposed monetization strategy.
- Understanding feature adoption and retention.
- Developing a sustainable commercial model.

### Marketing and Growth

- Establishing a structured marketing strategy.
- Refining product positioning.
- Identifying effective acquisition channels.
- Expanding awareness among creative communities.

### Continuous Validation

- Collecting additional qualitative feedback.
- Analyzing product usage.
- Monitoring application reliability.
- Prioritizing improvements based on evidence.

These opportunities represent potential directions for product evolution rather than committed features or delivery dates.

---

## Product Development Summary

Reef's development followed a journey from problem discovery to a publicly available product.

```mermaid
flowchart LR
    Discovery["Discovery"]
    Research["Research"]
    Strategy["Product Strategy"]
    Design["Design"]
    Development["Development"]
    Validation["Validation"]
    Launch["Launch"]
    Learning["Continuous Learning"]

    Discovery --> Research
    Research --> Strategy
    Strategy --> Design
    Design --> Development
    Development --> Validation
    Validation --> Launch
    Launch --> Learning
    Learning -.-> Strategy
```

| Stage | Activities |
|---|---|
| Discovery | macOS ecosystem investigation and problem identification |
| User Research | 15 target audience interviews |
| Market Research | Competitive analysis, SWOT and Blue Ocean Strategy |
| Product Strategy | Target audience, positioning and value proposition |
| Design | Iterative Figma prototypes |
| Validation | Usability testing and TestFlight feedback |
| Development | MVP prioritization, Kanban and sprint planning |
| Business | Introductory pricing and proposed monetization strategy |
| Launch | Public App Store distribution |
| Continuous Learning | Product analytics, crash monitoring and feedback |

Reef represents the team's experience in connecting user needs, market opportunities, design decisions, software engineering and commercial considerations.

More than the development of an application, the project provided an opportunity to experience the complete process of transforming an identified problem into a real product.

---

## Documentation Scope

This document reflects the development team's account of the product discovery, research, design, development and launch processes.

Research findings are summarized qualitatively.

App Store rankings represent positions achieved during the initial release period rather than current or sustained rankings.

The long-term pricing and subscription model represents a proposal presented during the product pitch.

Diagrams and strategic summaries were reconstructed for this public showcase.

---

## Related Documentation

- [Software Architecture](ARCHITECTURE.md)
- [Engineering Challenges](ENGINEERING.md)
- [Lessons Learned](LESSONS_LEARNED.md)

[Back to Reef Showcase](../README.md)
