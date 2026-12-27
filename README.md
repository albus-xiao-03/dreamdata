<p align="center">
  <img src="./assets/logo.png" alt="DreamData Logo" width="200">
</p>

<h1 align="center">DreamData</h1>

<p align="center">
  <strong>A structured document and archival system for AI-assisted engineering.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-pre--development-blue" alt="Status">
  <img src="https://img.shields.io/badge/schema-1.0.0-8A2BE2" alt="Document Schema">
  <img src="https://img.shields.io/badge/core-Rust-orange" alt="Rust">
  <img src="https://img.shields.io/badge/interface-Swift-F05138" alt="Swift">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
</p>

---

## Overview

**DreamData** is an engineering document system designed to organize, validate, review, and preserve information generated throughout AI-assisted software development.

AI coding agents can generate specifications, implementation plans, design documents, review findings, and verification reports significantly faster than human developers can comfortably examine them.

As development continues across multiple agents, repositories, and sessions, maintaining the relationships between these documents becomes increasingly difficult.

Consider the following change in a specification containing several thousand lines.

```diff
- The parser MAY reject duplicate keys.
+ The parser MUST reject duplicate keys.
```

A single word changes an optional behavior into a binding requirement.

Understanding the engineering significance of this change requires answering several questions.

- Which review finding prompted the change?
- Who proposed the amendment?
- Who authorized its adoption?
- Which revision incorporated the amendment?
- Which implementation plan undertook the new requirement?
- What evidence establishes that the implementation satisfies it?

DreamData is designed to preserve the information necessary to answer these questions across document revisions, development environments, and AI coding agent sessions.

The project is designed around four fundamental principles.

- **Readability** — Engineering documents remain accessible to human readers through conventional Markdown and dedicated native interfaces.
- **Traceability** — Requirements, decisions, findings, amendments, implementations, and verification evidence retain identifiable relationships.
- **Integrity** — Historical content, document identities, and recorded decisions remain preserved throughout development.
- **Enforcement** — Document structures, relationships, and applicable engineering workflows follow explicitly defined and machine-verifiable requirements.

> [!IMPORTANT]
> DreamData is currently in pre-development.
> The foundational Hypotheses and project governance documents have been approved.
> A temporary native macOS review application is operational.
> The production Rust core, agent skills, and native user interface remain planned.

## Architecture

DreamData is designed around a common document language and three primary software components.

| Component | Language / Format | Responsibility |
| --- | --- | --- |
| Document Language | Annotated Markdown | Document identity, structure, relationships, and lifecycle |
| Core Engine | Rust | Parsing, validation, indexing, version management, and archival operations |
| Agent Skills | Agent-specific skills | Document generation, maintenance, and development workflows |
| Native Interface | Swift / SwiftUI | Document navigation, rendering, comparison, and human review |

```mermaid
flowchart TD
    Human["Human Developer"]

    subgraph Agents["AI Coding Agents"]
        Codex["OpenAI Codex"]
        Claude["Claude Code"]
        Antigravity["Google Antigravity"]
    end

    Skills["DreamData Agent Skills"]
    Interface["Native Interface · Swift"]

    subgraph Engine["DreamData Core · Rust"]
        Parser["Document Parser"]
        Validator["Validation Engine"]
        Index["Document and Relationship Index"]
        Archive["Archive Management"]
    end

    subgraph Storage["Persistent Storage"]
        Documents["Annotated Markdown"]
        History["Version History"]
        Database["SQL Database"]
    end

    Human <--> Interface

    Codex <--> Skills
    Claude <--> Skills
    Antigravity <--> Skills

    Skills <--> Engine
    Interface <--> Engine

    Parser <--> Documents
    Parser --> Validator
    Validator --> Index
    Index <--> Database
    Archive <--> History
    Archive <--> Documents
```

The diagram represents the intended architecture. Detailed component contracts and implementation boundaries will be established through their corresponding specifications.

### Document Language

The DreamData document language establishes a common representation for engineering records.

Documents use the nested file extension `.ddoc.md` and remain readable through conventional Markdown viewers.

Machine-readable declarations are embedded in HTML comments within the original Markdown source.

These declarations describe the document's identity, classification, structure, semantic entries, relationships, and recorded lifecycle.

The document language remains independent of any particular coding agent, rendering engine, or storage implementation.

### Core Engine

The DreamData core is planned as a native Rust implementation responsible for interpreting and managing DreamData documents.

Its intended responsibilities include:

- Parsing annotated Markdown sources.
- Validating document structures and metadata.
- Applying document-specific content profiles.
- Resolving document and entry references.
- Maintaining document and relationship indexes.
- Validating lifecycle transitions.
- Preserving historical document versions.
- Managing archival and retrieval operations.
- Providing structured access to document history.

The core is intended to provide consistent document semantics across human-facing applications and AI coding agent integrations.

### Agent Skills

DreamData agent skills are intended to enable AI coding agents to participate in a common document-oriented development workflow.

Their responsibilities include:

- Generating documents under the applicable governance.
- Selecting the appropriate document classification and content profile.
- Maintaining explicit relationships between engineering records.
- Preserving document identities and historical content.
- Producing independent reviews and amendment proposals.
- Recording development progress and verification results.
- Organizing development workspaces.

Agent-specific integrations may vary according to the capabilities and execution environments of individual coding agents.

The underlying document requirements remain consistent across providers.

### Native Interface

The production native interface is planned as a Swift and SwiftUI application for human interaction with DreamData documents.

Its intended capabilities include:

- Native Markdown rendering.
- Metadata-driven document presentation.
- Hierarchical document navigation.
- Context and entry filtering.
- Cross-document reference navigation.
- Revision comparison.
- Inline review comments.
- Approval and Progress history inspection.
- Human-authorized lifecycle operations.
- Access to archived engineering records.

The interface is designed to reduce the effort required to examine extensive engineering documents while retaining access to their exact original sources.

## Document Language

### Archive Identity

Every DreamData document receives an explicit archive identity.

A typical document filename may take the following form.

```text
DD-S-1-R-3.ddoc.md
```

| Component | Meaning |
| --- | --- |
| `DD` | Project — DreamData |
| `S` | Top class — Specification |
| `1` | Specification family number |
| `R` | Second class — Revision |
| `3` | Revision number |
| `.ddoc.md` | DreamData document extension |

The first three components identify the document family.

The remaining two components identify a particular series and its independently allocated number within that family.

A specification family may contain multiple independently identifiable documents.

```text
DD-S-1-R-1.ddoc.md    Original specification
DD-S-1-C-1.ddoc.md    Independent review
DD-S-1-A-1.ddoc.md    Amendment proposal
DD-S-1-R-2.ddoc.md    Revised specification
DD-S-1-C-2.ddoc.md    Subsequent review
```

Explicit relationships establish which documents were reviewed, which changes were proposed, and which amendments were incorporated.

Document classification numbers, schema versions, development milestones, and product release versions follow independent numbering systems.

### Document Classification

DreamData defines a common classification system for engineering documents.

| Top Class | Classification | Responsibility |
| --- | --- | --- |
| `H` | Hypothesis | Foundational DreamData document governance |
| `S` | Specification | Required behavior and acceptance criteria |
| `I` | Implementation Plan | Implementation obligations, sequencing, and verification |
| `D` | Design Document | Design decisions, constraints, and trade-offs |
| `T` | Test Plan | Verification procedures and expected observations |
| `V` | Verification Report | Actual execution results and conclusions |
| `O` | Operational Guide | Operational procedures and recovery |
| `G` | Governance Document | Authority, obligations, compliance, and change control |
| `P` | Prompt Document | Reusable instructions and execution boundaries |
| `N` | Notes | Observations, investigations, and decisions |
| `E` | Evidence Record | Supporting material and its provenance |
| `L` | Local Only | Environment-local work and handoff records |

Each eligible document family supports three independently numbered series.

| Second Class | Classification | Responsibility |
| --- | --- | --- |
| `R` | Revision | Actual document content |
| `C` | Comments | Independent assessment and review findings |
| `A` | Amendment | Proposed changes awaiting disposition |

The `H` classification is reserved for DreamData releases and follows additional creation and preservation restrictions.

### Document Structure

DreamData documents follow an explicitly declared source structure.

| Region | Responsibility |
| --- | --- |
| Archive | Identity, classification, ownership, purpose, and relationships |
| Status | Independent Approval and Progress histories |
| Declaration Table | Contexts, entry definitions, structural nodes, and semantic identities |
| Additional Metadata | Optional structured annotations |
| Body | Human-readable Markdown associated with declared nodes |

Structural and semantic nodes are declared before their appearance in the document body.

Each declared node corresponds to an identifiable source span.

This allows DreamData to associate rendered content with its original source, resolve references, and validate structural consistency.

### Entry Identity

DreamData extends document traceability to individual semantic entries.

A requirement, decision, finding, or verification criterion may receive its own stable identity.

For example, a parser requirement may be identified as follows.

```text
Parser-Req-1
```

| Field | Value | Responsibility |
| --- | --- | --- |
| `context` | `Parser` | Logical subject |
| `entry` | `Req` | Declared entry type |
| `number` | `1` | Identity within the context and entry type |
| `parent` | Declared node | Structural placement |

Logical identity and structural placement are independent.

An entry may move between sections in a subsequent revision while retaining its logical identity.

| Reference | Resolution |
| --- | --- |
| `DD-S-1#Parser-Req-1` | Logical requirement across revisions |
| `DD-S-1-R-3#Parser-Req-1` | Exact requirement in revision 3 |
| `DD-S-1-R-4#Parser-Req-1` | Exact requirement in revision 4 |

This distinction allows reviewers to follow the evolution of a requirement while preserving the exact wording applicable to an earlier decision.

## Document Relationships

DreamData establishes explicit, directional relationships between engineering records.

Each relationship carries a defined responsibility.

| Relationship | Meaning |
| --- | --- |
| `follows` | Identifies governing authority |
| `requires` | Identifies a prerequisite |
| `references` | Identifies informational material |
| `elaborates` | Provides additional detail about existing material |
| `plans` | Undertakes identified implementation obligations |
| `prescribes` | Defines verification procedures for identified targets |
| `verifies` | Records verification performed against a target |
| `reviews` | Identifies the subject of an independent assessment |
| `proposes` | Identifies the baseline of an amendment |
| `answers` | Responds to a request, question, or finding |
| `incorporates` | Identifies amendment material actually adopted |
| `supersedes` | Identifies an actual predecessor being replaced |
| `derives` | Identifies the origin of adopted material |
| `cites` | Identifies supporting evidence |

Relationships are recorded by their originating document and resolve to exact archive identities or declared nodes.

Incoming relationships can subsequently be derived from these records.

A typical engineering workflow may establish the following relationship graph.

```mermaid
flowchart TD
    S1["Specification · R1"]
    C1["Independent Review · C1"]
    A1["Amendment Proposal · A1"]
    S2["Specification · R2"]
    I1["Implementation Plan"]
    T1["Test Plan"]
    V1["Verification Report"]
    E1["Evidence Record"]

    C1 -->|reviews| S1
    A1 -->|answers| C1
    A1 -->|proposes| S1

    S2 -->|incorporates| A1
    S2 -->|supersedes| S1

    I1 -->|plans| S2
    T1 -->|prescribes| S2

    V1 -->|follows| T1
    V1 -->|verifies| S2
    V1 -->|cites| E1
```

The relationship graph allows DreamData to preserve the distinction between proposed changes, authorized decisions, adopted content, implementation obligations, and observed verification results.

## Review and Amendment Workflow

Independent reviews and amendment proposals are first-class engineering records within DreamData.

A reviewer can identify a defect without modifying the document under review.

A separate amendment can propose one or more changes addressing that finding.

The responsible authority can evaluate those changes individually and authorize their adoption into a subsequent revision.

### Partial Adoption

Consider an implementation plan that verifies the preservation of a database by comparing its row count before and after a rejected operation.

An independent reviewer identifies that replacing one row with another could leave the total row count unchanged.

An amendment proposes two changes.

| Change | Proposal |
| --- | --- |
| `Import-Chg-1` | Replace the row-count comparison with complete snapshot comparison |
| `Import-Chg-2` | Introduce a separate performance measurement |

The owner authorizes only the first change.

```mermaid
flowchart TD
    Original["Implementation Plan · R1"]
    Finding["Review Finding · Import-F-1"]

    subgraph Amendment["Amendment Proposal · A1"]
        Change1["Import-Chg-1"]
        Change2["Import-Chg-2"]
    end

    Decision["Owner Decision"]
    Revised["Implementation Plan · R2"]
    Outstanding["Unadopted Change"]

    Finding -->|reviews| Original
    Amendment -->|proposes| Original
    Amendment -->|answers| Finding

    Change1 --> Decision
    Change2 --> Decision

    Decision -->|Authorized| Revised
    Decision -->|Outside adopted scope| Outstanding

    Revised -->|supersedes| Original
    Revised -->|incorporates| Change1
```

The receiving revision records the exact amendment material incorporated into its content.

```yaml
related_files:
  - relation: supersedes
    archive: DEMO-I-1-R-1
  - relation: plans
    archive: "DEMO-S-1-R-1#Import-Req-1"
  - relation: requires
    archive: "DEMO-D-1-R-1#Import-Choice-1"
  - relation: incorporates
    archive: "DEMO-I-1-A-1#Import-Chg-1"
```

The original implementation plan, independent review, amendment proposal, and receiving revision retain their respective identities.

The second proposal remains outside the adopted revision.

Subsequent verification can independently establish whether the adopted change was implemented and whether its behavior satisfies the applicable requirements.

The complete illustrative workflow is documented in the [Hypothesis Appendix](./hypothesis/DD-H-1-R-1.ddoc.md#find-a-weak-comparison).

## Document Lifecycle

### Independent Status Histories

DreamData maintains two independent dimensions of document status.

| History | Responsibility |
| --- | --- |
| Approval | Records decisions concerning the exact document version |
| Progress | Records the progress of the work associated with that version |

Each history maintains its own ordered sequence of events.

#### Approval

```mermaid
stateDiagram-v2
    [*] --> unreviewed
    unreviewed --> pending

    pending --> approved
    pending --> rejected
    pending --> withdrawn

    approved --> revoked

    rejected --> pending
    withdrawn --> pending
    revoked --> pending
```

#### Progress

```mermaid
stateDiagram-v2
    [*] --> drafted

    drafted --> active
    drafted --> terminated

    active --> paused
    active --> blocked
    active --> finished
    active --> terminated

    paused --> active
    paused --> terminated

    blocked --> active
    blocked --> terminated

    finished --> [*]
    terminated --> [*]
```

These diagrams describe the permitted direct transitions for eligible non-H documents under the current governance.

Each transition remains subject to its applicable authorization, decision grounds, and document-specific criteria.

Approval and Progress can represent different aspects of the same engineering activity.

| Approval | Progress | Example |
| --- | --- | --- |
| `pending` | `drafted` | A generated document awaits review |
| `approved` | `active` | An approved implementation plan is being executed |
| `approved` | `paused` | Authorized work has been temporarily suspended |
| `approved` | `blocked` | Authorized work is waiting for a prerequisite |
| `approved` | `finished` | The approved undertaking has been completed |

A verification report describing a failed test may also receive approval when its observations and conclusions are accurate.

### Event History

Each status event records the circumstances of an individual decision or transition.

Required information includes:

- Independent sequence number.
- Resulting state.
- UTC timestamp.
- Actor identity.
- Decision or transition grounds.
- Applicable supporting relationships.

Every required intermediate transition must occur and be recorded independently.

The current state of each history is derived from its final valid event.

## Document Integrity

### Immutable Content

Generating a DreamData document establishes its content under a specific archive identity.

Subsequent content changes require a new eligible revision.

This requirement applies to approved documents, drafts, independent reviews, amendment proposals, and Local Only records.

Historical versions remain available for inspection and reference.

### Append-Only Status Operations

Eligible documents permit controlled status updates.

Each authorized operation appends one genuine event to one selected history while preserving all previously recorded material.

```mermaid
flowchart TD
    Request["Status Update Request"]
    Source["Load Existing Source"]
    Validate{"Valid and Authorized?"}
    Reject["Reject Operation"]
    Append["Insert One Status Event"]
    Preserve{"Original Bytes Preserved?"}
    Save["Save Updated Source"]
    Unchanged["Retain Original Source"]

    Request --> Source
    Source --> Validate

    Validate -->|No| Reject
    Validate -->|Yes| Append

    Append --> Preserve

    Preserve -->|Yes| Save
    Preserve -->|No| Reject

    Reject --> Unchanged
```

The governing requirements prohibit:

- Rewriting previously recorded events.
- Skipping required intermediate transitions.
- Combining multiple transitions into one operation.
- Concurrent status appends to the same document.
- Modifying immutable content through a status operation.
- Replacing historical actor attribution.

A necessary historical correction requires a fresh eligible document identity and an explicit relationship to the original record.

### Hypothesis Protection

Hypotheses establish the foundational governance of DreamData.

A DreamData release fixes the complete contents of each supplied Hypothesis, including its Approval and Progress histories.

Users may read and reference existing Hypotheses.

Changes to released Hypotheses require a new DreamData release and a fresh archive identity.

### Local Only Material

The `L` classification supports temporary work, environment-local records, and authorized development handoffs.

Local Only documents and their companions remain excluded from routine publication, repository commits, and automatic remote ingestion.

Material promoted into a shared document must be self-contained and independently usable.

The original local record remains preserved.

## Document Database and Archival

DreamData is intended to combine version-aware document storage with structured relational queries.

The planned storage architecture includes:

- Original annotated Markdown sources.
- Historical document versions.
- Document and entry identities.
- Typed relationship records.
- Independent lifecycle histories.
- Version-aware document comparison.
- Structured validation results.
- Archival and retrieval operations.

A Git-style workspace is intended to provide familiar version management operations for developers and coding agents.

SQL-backed storage is intended to support structured queries across documents, relationships, and historical records.

Potential queries include:

- Which requirements have no associated implementation plan?
- Which findings remain unresolved?
- Which amendment changes were incorporated into a particular revision?
- Which implementation plans depend on superseded specifications?
- Which verification reports establish coverage of a particular requirement?
- Which decisions were applicable when a development activity occurred?

The original annotated Markdown remains the authoritative document source.

Indexes, rendered views, and derived relationship graphs must remain consistent with their corresponding archived sources.

Longer-term archival objectives include preserving development environments, original user prompts, and their associated engineering outputs.

## Governance

DreamData uses its own document language to define its foundational rules and project development requirements.

### Hypotheses

The Hypothesis documents establish the universal and document-specific governance of the DreamData language.

| Document | Responsibility |
| --- | --- |
| [DD-H-0-R-1](./hypothesis/DD-H-0-R-1.ddoc.md) | Universal document structure, syntax, classification, metadata, identity, references, status histories, and preservation |
| [DD-H-1-R-1](./hypothesis/DD-H-1-R-1.ddoc.md) | Document-specific templates, content obligations, relationships, lifecycle requirements, and conformance criteria |

The universal Hypothesis establishes the shared document language.

The document-specific Hypothesis defines how that language applies to individual engineering activities and document classifications.

### Project Governance

DreamData maintains a separate project governance hierarchy under the applicable Hypotheses.

| Document | Responsibility |
| --- | --- |
| [DD-G-0-R-1](./docs/governances/DD-G-0-R-1.ddoc.md) | Project-wide authority, delegation, decision history, accountability, verification, and release governance |
| [DD-G-1-R-1](./docs/governances/DD-G-1-R-1.ddoc.md) | Development workspaces, repository operations, implementation, dependencies, testing, document integrity, and handoff |

Project governance establishes the responsibilities and operating requirements applicable to DreamData's own development.

Other projects using the DreamData document language may establish their own project governance within the boundaries of the applicable Hypotheses.

## Architectural Boundaries

DreamData separates document interpretation, storage, authoring assistance, presentation, and decision authority into distinct responsibilities.

| Responsibility | Component / Authority |
| --- | --- |
| Universal document syntax | `DD-H-0` |
| Document-specific content requirements | `DD-H-1` |
| Project authority and release decisions | `DD-G-0` |
| Development procedures | `DD-G-1` |
| Markdown parsing | Rust core |
| Structural validation | Rust core |
| Reference resolution | Rust core |
| Lifecycle transition validation | Rust core |
| Document indexing and archival | Rust core |
| Structured relationship queries | Document database |
| AI-assisted document generation | Agent skills |
| Agent development workflows | Agent skills |
| Document rendering and navigation | Native interface |
| Interactive comparison and review | Native interface |
| Approval and delegated decisions | Authorized decision maker |
| DreamData release authorization | Project owner |

Machine validation establishes conformity with the requirements that can be evaluated from the available source and evidence.

Human decisions, substantive engineering judgments, and operational authorization retain their respective authority requirements.

## Pre-development

### `dreamdata-predev`

A temporary native macOS application has been developed to support the review of DreamData's own engineering documents during pre-development.

The application is implemented using Swift and SwiftUI.

Its established capabilities include:

- Native Markdown rendering.
- Document outline navigation.
- Full-text search.
- Context and entry filtering.
- Archive metadata inspection.
- Independent Approval and Progress history inspection.
- Cross-document reference navigation.
- Exact source inspection and quotation.
- Structural validation and diagnostics.

The prototype provides a practical environment for evaluating DreamData's document language and human review requirements.

Its validation coverage is limited to the supported governance requirements and the information available in the selected document snapshot.

The production native interface is a separate development undertaking.

## Development Status

DreamData is currently in pre-development.

The foundational governance has been approved for experimental adoption under the intended `0.1.0-alpha` release.

### Governance Status

| Document | Approval | Progress |
| --- | --- | --- |
| `DD-H-0-R-1` | Approved | Finished |
| `DD-H-1-R-1` | Approved | Active |
| `DD-G-0-R-1` | Approved | Active |
| `DD-G-1-R-1` | Approved | Active |

Approval establishes acceptance of the applicable document revision.

Detailed examination and additional verification may continue independently under the corresponding Progress history.

> [!NOTE]
> The current document schema is `1.0.0`.
> The intended experimental product release is `0.1.0-alpha`.
> Schema compatibility, document approval, verification completion, and product release qualification are evaluated independently.

### Development Roadmap

The initial production development sequence consists of three planned specifications.

| Specification | Deliverable | Status |
| --- | --- | --- |
| `DD-S-1-R-1` | Rust core engine | Planned |
| `DD-S-2-R-1` | Agent skills | Planned |
| `DD-S-3-R-1` | Production native user interface | Planned |

#### `DD-S-1-R-1` — Rust Core Engine

Establish the core document processing infrastructure and the common implementation of DreamData's document semantics.

The intended scope includes parsing, validation, relationship resolution, lifecycle management, and the foundations of version-aware archival storage.

#### `DD-S-2-R-1` — Agent Skills

Establish the agent-facing capabilities required to generate, maintain, review, and manage DreamData documents across AI-assisted development workflows.

#### `DD-S-3-R-1` — Native User Interface

Establish the production human-facing application for document reading, navigation, comparison, review, and authorized lifecycle operations.

Detailed requirements, implementation boundaries, and acceptance criteria will be established through the corresponding specifications.

Installation instructions, configuration references, and operational documentation will be provided as implementation progresses.

## Integration with ORBITAL

DreamData is designed as an independent engineering document system with planned integration into [ORBITAL](https://github.com/albus-xiao-03/orbital).

ORBITAL provides the intended infrastructure for coordinating AI coding agents across isolated development environments.

DreamData provides the intended document infrastructure for preserving the specifications, decisions, reviews, amendments, and verification evidence associated with those activities.

Potential integration capabilities include:

- Document-oriented development assignments.
- Cross-agent review and amendment workflows.
- Traceability between development tasks and governing specifications.
- Preservation of development progress and verification evidence.
- Development session and environment archival.
- Long-term preservation of engineering decisions.

Both projects retain independent architectures, governance, and development roadmaps.

## Development Guidelines

Development activities are subject to the applicable Hypotheses and project governance documents.

Contributors and AI coding agents should review the following documents before undertaking applicable development activities.

- [DD-H-0-R-1 — Universal Document Structure and Syntax](./hypothesis/DD-H-0-R-1.ddoc.md)
- [DD-H-1-R-1 — Document Templates and Obligations](./hypothesis/DD-H-1-R-1.ddoc.md)
- [DD-G-0-R-1 — DreamData Project-Wide Governance Framework](./docs/governances/DD-G-0-R-1.ddoc.md)
- [DD-G-1-R-1 — DreamData Development Governance](./docs/governances/DD-G-1-R-1.ddoc.md)

## License

DreamData is distributed under the [MIT License](./LICENSE).

Copyright © 2026 albus.xiao