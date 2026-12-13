<p align="center">
  <img src="assets/logo.png" width="300" alt="DreamData" />
</p>

<h1 align="center">DreamData</h1>

<p align="center">
  <strong>Structured knowledge for AI-assisted engineering.</strong>
</p>

<p align="center">
  <code>.ddoc.md</code> ·
  <code>Schema 1.0.0</code> ·
  <code>Rust</code> ·
  <code>Swift</code>
</p>

<p align="center">
  🧬 Document Language &nbsp;·&nbsp;
  🔍 Traceability &nbsp;·&nbsp;
  🗄️ Digital Archive
</p>

---

> **🚧 Pre-development**
>
> The universal document governance and its addendum have been
> approved. A native macOS review prototype is operational.
> Formal document templates and specifications are under development.

## ⚡ The human bottleneck

AI agents can generate information significantly faster than humans
can comfortably consume it.

An agent writes a specification. Another proposes an implementation
plan. An independent reviewer identifies twelve findings. The original
agent revises the plan, and the cycle continues.

A few iterations later, you're staring at thousands of lines of
Markdown.

```diff
- The parser MAY reject duplicate keys.
+ The parser MUST reject duplicate keys.
```

One word changed.

Which finding prompted it? Who proposed the amendment? Was it
approved? Did the implementation follow it? Where is the verification
evidence?

And, more importantly, how many other changes did you miss?

**DreamData** is an engineering system designed to make AI-generated
information structured, traceable, and reviewable across documents,
agents, and development sessions.

Its objective is to make a disciplined engineering methodology
machine-enforceable while keeping its decisions accessible to humans.

## 🎯 Design objectives

| Objective | What DreamData aims to achieve |
| --- | --- |
| 🧠 Human readability | Reduce the effort required to navigate and review extensive engineering documents. |
| 🧬 Structural consistency | Establish a common document language across agents, models, and providers. |
| 🔗 Traceability | Connect requirements, decisions, findings, amendments, implementations, and evidence. |
| 🛡️ Integrity | Preserve historical content, explicit decisions, and the identity of every revision. |
| ⚙️ Enforcement | Validate document structure, relationships, and applicable workflow requirements automatically. |
| 🗄️ Preservation | Archive documents, development environments, original prompts, and resulting outputs. |

## 🧬 The DreamData document language

DreamData introduces a structured, Markdown-compatible document
format with the nested suffix `.ddoc.md`.

The document remains readable in conventional Markdown viewers.
Machine-readable declarations are embedded inside Markdown comments,
allowing DreamData to interpret the document's structure, identity,
relationships, and recorded history.

### Archive identity

Every DreamData document has an explicit classification code.

```text
DD-S-1-R-3.ddoc.md
```

| Component | Meaning |
| --- | --- |
| `DD` | Project — DreamData |
| `S` | Top class — Specification |
| `1` | Specification number |
| `R` | Second class — Actual document revision |
| `3` | Revision number |

The same specification family can contain multiple independently
identifiable artifacts.

```text
DD-S-1-R-1.ddoc.md    Original specification
DD-S-1-C-1.ddoc.md    Independent review
DD-S-1-A-1.ddoc.md    Proposed amendment
DD-S-1-R-2.ddoc.md    Revised specification
```

Explicit relationships record how these artifacts are connected
and which proposed changes were actually incorporated.

### Entry identity

DreamData extends traceability beyond files and sections.

Individual requirements, invariants, decisions, findings, and other
semantic entries can have their own stable identities.

```text
Parser-INV-1
```

| Field | Value | Responsibility |
| --- | --- | --- |
| `context` | `Parser` | Logical subject |
| `entry` | `INV` | Declared entry type — Invariant |
| `number` | `1` | Identity within the context and entry type |
| `parent` | Declared node | Structural placement |

An entry can move between sections in a subsequent revision while
retaining its logical identity.

| Reference | Resolution |
| --- | --- |
| `DD-S-1#Parser-INV-1` | The logical invariant across revisions |
| `DD-S-1-R-3#Parser-INV-1` | The exact invariant in revision 3 |
| `DD-S-1-R-4#Parser-INV-1` | The exact invariant in revision 4 |

A reviewer can follow the evolution of a requirement while preserving
the precise wording used in an earlier decision.

### Document structure

Each document follows an explicitly declared structure.

| Region | Responsibility |
| --- | --- |
| **Archive** | Identity, classification, ownership, purpose, and relationships |
| **Status** | Independent Approval and Progress histories |
| **Declaration table** | Contexts, entry definitions, structural nodes, and semantic identities |
| **Additional metadata** | Optional structured annotations |
| **Body** | Human-readable Markdown associated with declared nodes |

The governance model follows a declaration-before-use principle.
Structural and semantic nodes are declared before their appearance
in the document body.

## 🔗 From review to implementation

Consider an engineering workflow involving multiple independent agents.

```mermaid
flowchart TD
    S1["📄 Specification · R1"]
    C1["🔍 Independent Review · C1"]
    A1["🧩 Amendment Proposal · A1"]
    S2["📄 Specification · R2"]
    I1["⚙️ Implementation Plan"]
    V1["🧪 Verification Report"]
    E1["📎 Evidence Record"]

    C1 -->|reviews| S1
    A1 -->|answers| C1
    A1 -->|proposes| S1
    S2 -->|incorporates| A1
    S2 -->|supersedes| S1
    I1 -->|requires| S2
    V1 -->|verifies| I1
    V1 -->|cites| E1
```

*Illustrative relationship graph.*

Each relationship has a defined meaning and direction. A proposed
amendment remains distinguishable from an adopted change. A verification
report records what was examined, while its contents establish the
outcome.

This allows a reviewer to ask precise questions.

- Which requirements remain unresolved?
- Which findings have corresponding amendment proposals?
- Which proposed changes were actually incorporated?
- Which implementation plan depends on an obsolete specification?
- What evidence supports a particular verification result?

These are the kinds of queries the future DreamData database is
designed to support.

## 🛡️ Integrity and lifecycle

### Immutable content

Generating a document fixes its content under an archive identity.

A content change requires a new classified version. Previous versions
remain available for inspection and historical references.

Eligible documents permit controlled, append-only status events.
Released Hypothesis documents are protected in their entirety and
can change only through a new DreamData release.

### Independent status histories

DreamData maintains two independent dimensions of status.

| History | Question |
| --- | --- |
| **Approval** | What decision has been made about this document? |
| **Progress** | Where does the associated work currently stand? |

For example, an implementation plan can simultaneously be:

```yaml
Approval: approved
Progress: paused
```

An approved verification report can also document a failed test.

Each history records its own ordered events, including the actor,
timestamp, grounds, and applicable supporting relationships.

Required intermediate transitions must be recorded individually.

## 📚 Governance

DreamData uses its own document model to define its governing rules.

The reserved **Hypothesis (`H`)** classification establishes the
foundation on which subsequent specifications are written.

| Governance document | Responsibility |
| --- | --- |
| `DD-H-0-R-1` | Universal document structure, syntax, classification, identity, references, metadata, and status rules |
| `DD-H-1-R-1` | Document-specific templates, content obligations, relationships, lifecycle requirements, and decision criteria |

The universal governance establishes the language. Individual
document profiles establish how that language applies to different
engineering activities.

<details>
<summary><strong>📂 Document classification reference</strong></summary>

### Top classes

| Code | Classification |
| --- | --- |
| `H` | Hypothesis — reserved for DreamData |
| `S` | Specification |
| `I` | Implementation plan |
| `D` | Design document |
| `T` | Test plan |
| `V` | Verification report |
| `O` | Operational guide |
| `G` | Governance document |
| `P` | Prompt document |
| `N` | Notes |
| `E` | Evidence record |
| `L` | Local Only |

### Second classes

| Code | Classification |
| --- | --- |
| `R` | Actual document revision |
| `C` | Comments and independent review |
| `A` | Amendment proposal |

</details>

## 🖥️ Pre-development

### `dreamdata-predev`

DreamData already has a temporary native macOS review application
built with Swift and SwiftUI.

It was developed to support the review of DreamData's own formal
documents during the governance and specification stages.

| Feature | Availability |
| --- | --- |
| Native Markdown rendering | 🟢 Implemented |
| Document outline and search | 🟢 Implemented |
| Context and entry filtering | 🟢 Implemented |
| Archive metadata inspection | 🟢 Implemented |
| Independent status history inspection | 🟢 Implemented |
| Cross-document reference navigation | 🟢 Implemented |
| Exact source inspection and quotation | 🟢 Implemented |
| Structural validation and diagnostics | 🟢 Implemented |

The application operates on local files in read-only mode. Its
validation coverage is limited to the supported governance rules
and the information available in the selected document snapshot.

The production rendering engine remains a separate development
milestone.

## ⚙️ Planned architecture

DreamData is intended to combine a structured document language,
native review tools, automated authoring requirements, and a
version-aware database.

| Component | Technology | Responsibility |
| --- | --- | --- |
| Document language | Markdown + structured metadata | Portable, human-readable engineering records |
| Core engine | Rust | Parsing, validation, indexing, and archival logic |
| Native interface | Swift / SwiftUI | Reading, navigation, comparison, and review |
| Version control | Git-style workspace | Snapshot capture and revision management |
| Database | SQL-backed storage | Structured queries, relationships, and historical records |
| Agent integration | Agent skills | Consistent document generation and workspace organization |

The database is intended to expose a familiar Git-style interface
to development agents while preserving the additional semantics
required for document-level and entry-level history.

## 🚀 Milestones & progress

### Phase 0 — Governance and pre-development

| Milestone | Deliverable | Status |
| --- | --- | --- |
| Universal governance | `DD-H-0-R-1` | 🟢 Approved |
| Governance addendum | Logical contexts, entry definitions, identity, and structural placement | 🟢 Approved |
| Hypothesis template | Formal requirements for H documents | 🟢 Approved |
| Predevelopment reader | `dreamdata-predev` | 🔵 Operational prototype |
| Formal universal Hypothesis | `DD-H-0-R-1.ddoc.md` | 🟡 Draft |
| Document templates and obligations | Remaining `DD-H-1-R-1` governance | 🟡 Under review |

### Development roadmap

| Milestone | Objective | Status |
| --- | --- | --- |
| **R1** · Document structures | Establish formal specifications and implementation document structures under the approved governance. | ⚪ Planned |
| **R2** · Apple rendering engine | Develop the production native reader with metadata-driven rendering, review, comments, and initial Git integration. | ⚪ Planned |
| **R3** · Authoring skills | Enforce consistent document generation across AI agents and providers. | ⚪ Planned |
| **R4** · Document database | Implement the Rust core, structured storage, validation, revision history, and relationship queries. | ⚪ Planned |
| **R5** · Workspace skills | Enforce a consistent, flat workspace organization through agent skills. | ⚪ Planned |
| **R6** · Sandbox archive | Extend the database to preserve development environments and their associated outputs. | ⚪ Planned |
| **R7** · Prompt archive | Preserve original user prompts and associate them with resulting decisions, documents, and implementations. | ⚪ Planned |

> Roadmap milestones describe intended development scope.
> Document schema versions, archive revisions, development milestones,
> and product releases follow independent numbering systems.

## 🌐 Ecosystem

DreamData is designed as an independent system with future native
integration into **ORBITAL**, an AI-assisted engineering cockpit.

The integration is intended to connect agent execution, document
review, development environments, and historical records within
a unified engineering workflow.

---

<p align="center">
  <strong>DreamData</strong>
  <br/>
  <sub>Absorbing chaos into order.</sub>
  <br/><br/>
  <code>Document Language</code> ·
  <code>Engineering Governance</code> ·
  <code>Digital Archive</code>
</p>