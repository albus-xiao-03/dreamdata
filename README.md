<p align="center">
  <img src="./assets/logo.png" alt="DreamData logo" width="200">
</p>

<h1 align="center">DreamData</h1>

<p align="center">
  <strong>A structured document and archival system for AI-assisted engineering.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-Core%20design-blue" alt="Rust Core in design">
  <img src="https://img.shields.io/badge/schema-1.0.0-8A2BE2" alt="Document schema 1.0.0">
  <img src="https://img.shields.io/badge/core-Rust-orange" alt="Core language: Rust">
  <img src="https://img.shields.io/badge/interface-Swift-F05138" alt="Interface language: Swift">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

> [!IMPORTANT]
> **Core in design.** This repository contains the document language, governance, specifications, and an implementation plan.
>
> The Rust Core, agent skills, and production Swift interface are planned. There is no installable Core build on `main` yet.

[Worked example](#worked-example) · [Document language](#document-language) · [Architecture](#architecture) · [Git and archival](#git-and-archival) · [Governance](#governance) · [Roadmap](#roadmap)

## Overview

**DreamData** gives engineering teams a way to trace a requirement through revisions, review findings, implementation plans, and verification evidence.

An AI coding agent can rewrite a specification faster than a reviewer can read it. When a requirement moves, changes, or disappears, which parts of the implementation plan still apply? Which tests need another look?

DreamData gives each document version and each declared entry an address. Authors record relationships between those addresses in Markdown.

The planned Rust Core will use them to compare revisions, identify affected work, and reconstruct what a project required at a particular Git commit.

## Worked example

**Does a test planned for one revision cover the next?**

DreamData's Rust Core specification changed while its implementation plan was awaiting review. The requirement kept its entry code. The acceptance criterion changed.

1. [Specification R1](./docs/specifications/DD-S-1-R-1.ddoc.md#decide-the-push-as-a-unit) required the Core to accept or reject all reference updates received in a Git push together.
2. [Implementation plan R1](./docs/implementation-plans/DD-I-1-R-1.ddoc.md#decide-the-push-as-a-unit) maps that requirement to a planned test for competing pushes and interrupted publication.
3. The [R2 draft](./docs/specifications/DD-S-1-R-2.ddoc.md#decide-the-push-as-a-unit) keeps the code `Receive-Req-1` and explicitly includes document registrations in the same atomic decision.

These entries come from the plan's `related_files` list.

```yaml
  - relation: plans
    archive: "DD-S-1-R-1#Receive-Req-1"
  - relation: requires
    archive: "DD-S-1-R-1#Receive-Crit-1"
  - relation: prescribes
    archive: "DD-S-1-R-1#Receive-Req-1"
```

The [R2 acceptance criterion](./docs/specifications/DD-S-1-R-2.ddoc.md#race-and-interrupt-pushes) distinguishes two cases.

| Case | Expected result under R2 |
| --- | --- |
| Two otherwise valid pushes race to introduce the same document identity in separate commits | Exactly one introduction succeeds |
| Two compatible Git references share the same introducing commit | Both references can point to history containing a single registration |

**The plan still targets R1.**

In its raw source, `ScopeReceive-Map-1` points to `Acceptance-Check-33`. That planned check addresses competing pushes and interruptions. A reviewer still needs to assess whether the plan covers both R2 cases.

These document-level links record the plan's original basis. The specification's successor leaves those links intact.

```mermaid
flowchart TD
    Plan["DD-I-1-R-1 · Plan"] -->|follows| Old["DD-S-1-R-1 · Revoked specification"]
    New["DD-S-1-R-2 · Draft specification"] -->|supersedes| Old
    New -->|references| Proposal["DD-H-0-A-1 · Proposal"]
    Proposal -->|proposes| Base["DD-H-0-R-1 · Universal rules"]
    New -->|follows| Base
```

## Document language

A DreamData file ends in `.ddoc.md`. Open it in a Markdown viewer to read the document. Open the raw source to inspect the structured declarations embedded in HTML comments.

The declarations identify the document, its relationships, its status histories, and its sections and entries. Markers connect each declared node to an exact passage in the source.

### Document and entry identities

In `DD-S-1-R-2.ddoc.md`, `DD` identifies the project, `S-1` identifies specification family 1, and `R-2` identifies its second revision.

Eligible families have independently numbered series for revisions (`R`), comments and reviews (`C`), and amendment proposals (`A`).

A higher number alone does not establish replacement. The successor records that relationship with `supersedes`.

| Address | Meaning |
| --- | --- |
| `DD-S-1#Receive-Req-1` | Logical requirement across revisions |
| `DD-S-1-R-1#Receive-Req-1` | Exact R1 requirement targeted by the plan |
| `DD-S-1-R-2#Receive-Req-1` | Corresponding requirement in R2 |

An entry keeps its code when it moves to another section.

A logical address helps readers follow it across revisions. Every `related_files` target must pin an exact version and may select a declared node within it.

### Reviews, amendments, and evidence

A reviewer can record a finding without editing the document under review. An amendment can propose several changes, and the receiving revision can identify exactly which changes it adopts.

In the [amendment example](./hypothesis/DD-H-1-R-1.ddoc.md#find-a-weak-comparison), a reviewer observes that replacing a database row can leave the row count unchanged.

The amendment proposes comparing full snapshots and measuring performance. The owner authorizes only the snapshot comparison. The revised plan records that specific change with `incorporates`.

| Archive relationship | What the target identifies |
| --- | --- |
| `follows` | Governing authority |
| `requires` | A prerequisite |
| `references` | Information supplied for context |
| `elaborates` | Material explained in greater detail |
| `derives` | Origin of adopted content |
| `supersedes` | A predecessor being replaced |
| `reviews` | The document assessed by a review |
| `proposes` | The baseline an amendment would change |
| `answers` | A request, question, or finding addressed |
| `incorporates` | Amendment material actually adopted |
| `plans` | An obligation the author plans to implement |
| `prescribes` | A target selected for verification |
| `verifies` | A target actually checked, regardless of outcome |
| `cites` | Evidence supporting a claim |

### Approval and progress

Each version has two independently numbered event histories.

| History | Question | Initial state |
| --- | --- | --- |
| Approval | What decision has been made about this exact version? | `unreviewed` |
| Progress | How far has the work described by this version advanced? | `drafted` |

The last valid event in each history determines its current state.

An approved verification report can accurately document a failed test. The test result remains a failure.

For an eligible non-Hypothesis document, each authorized update appends one event to one history, preserving every earlier byte. Updates to the same file are serialized across both histories.

DreamData reserves Hypotheses (`H`) for its releases. A release freezes the entire Hypothesis, including both histories. Any change requires a new release and a fresh archive identity.

## Architecture

The proposed `dreamdata-core` library, command-line interface, and native bindings would share a single Rust implementation of the document rules.

The Core would apply deterministic rules. Given identical inputs and evaluation context, it must produce identical decisions.

AI models, embeddings, and agent runtimes are excluded from the Core.

| Component | Planned responsibility |
| --- | --- |
| Rust Core | Parse and validate documents, resolve relationships, manage Git and archival storage, and answer historical queries |
| Agent skills | Help coding agents author, review, and maintain documents |
| Swift and SwiftUI interface | Present exact sources, compare revisions, navigate relationships, and support authorized decisions |

Reviewers could save their place in an exact snapshot and see which entries moved or changed in a later revision.

A checkpoint records reading progress for that snapshot. It grants no approval or review credit on another snapshot.

## Git and archival

The [Rust Core R2 draft](./docs/specifications/DD-S-1-R-2.ddoc.md) proposes a native Git service with one authoritative repository per registered project.

Project activation would create a managed repository from an authorized source and configure a `dreamdata` remote in the original repository.

Contributors would use ordinary Git clients over HTTPS. The Core would leave an existing `origin` untouched and require no separate Git installation on the server.

### Accepting shared history

Shared documents would enter the archive through initial project activation or an accepted Git push.

Previews and document management calls cannot register a shared document independently.

```mermaid
flowchart TD
    Initial["Initial project history"] --> Validate
    Push["Git push over HTTPS"] --> Validate
    Validate["Check history, documents and authority"] --> Preserve["Stage and verify archive copies"]
    Preserve --> Decide{"Accept as one unit?"}
    Decide -->|No| Prior["Keep previous accepted state"]
    Decide -->|Yes| Publish["Publish one recoverable snapshot"]
    Publish --> Git["Managed Git history"]
    Publish --> Archive["Independent archive"]
    Publish --> SQL["Rebuildable SQL indexes"]
```

The Core would examine the entire proposed history, including intermediate commits and every merge parent.

It would reject non-fast-forward rewrites of accepted branch history, even for code-only changes.

One decision would cover every reference update received in a push, even when the client does not request an atomic push.

On acceptance, Git references, document registrations, archive records, and matching query results would become visible together.

If the connection drops before a reply arrives, the outcome is uncertain to the caller. The Core must resolve it from the durable record before a retry can duplicate an operation.

Losing the reply cannot undo acceptance.

### When protection begins

The approved [DD-H-0-R-1](./hypothesis/DD-H-0-R-1.ddoc.md#content-versions) protects content from generation, including drafts.

It leaves open the exact point at which preliminary authoring becomes generation. Changing protected content requires a fresh archive identity.

[DD-H-0-A-1](./hypothesis/DD-H-0-A-1.ddoc.md) is an unreleased proposal from DreamData's release authority.

It would define generation for eligible new non-Hypothesis versions as the Core's first durable acceptance of their exact introductory source and initial histories.

| Stage | Proposed behavior |
| --- | --- |
| Authoring | Correct a new candidate repeatedly under one unused identity. Saving, previewing, or committing locally reserves no identity. |
| Self-review | Complete review before submission and keep intermediate drafts out of the submitted history. |
| Shared acceptance | Register the version when the Core accepts its introduction during project activation or a push. |
| Rejection | Preserve the previous accepted state. The rejected submission creates no registration. |
| Local Only (`L`) | Register offline in local custody. Keep these records and their companions out of Git and routine publication. |

Under this rule, each eligible shared identity would have exactly one introducing commit across all branches.

That commit would add only the document and have one parent, except at the repository root.

Each later status append would occupy its own single-parent commit. Several compliant commits could travel together in one push.

**Registration protects the source.**

A conforming draft could enter the archive while still `unreviewed`. Acceptance alone grants no approval or permission to begin implementation.

> [!IMPORTANT]
> The registration rule requires an authorized DreamData release that adopts it with compatible governing documents.
>
> Approving the proposal or the specification alone cannot activate it. Previously generated versions retain their original protection.

### Retirement and historical reconstruction

R2 would allow a project to retire an eligible shared document from a specific development tree after authorizing removal and verifying independent retrieval.

Retirement takes effect with the accepted removal commit. It requires no successor, preserves both histories, and leaves the identity reserved.

The draft's [historical reconstruction test](./docs/specifications/DD-S-1-R-2.ddoc.md#reconstruct-a-file-absent-at-the-first-visible-tip) proposes four commits in a single push under rules that permit this sequence.

| Commit | Change | Expected state of the first document |
| --- | --- | --- |
| `C1` | Introduce a document | Present and `unreviewed` |
| `C2` | Request approval review | Present and `pending` |
| `C3` | Add a second document that references an entry in the first | Present and referenced |
| `C4` | Retire the first document | Absent from this tree, still `pending` and retrievable |

The final tree contains no copy of the first document.

The proposed test simulates losing the original repository, the managed repository, and all derived indexes.

The independent archive must still reproduce the exact source and histories at each commit and resolve the surviving reference.

All four commits share one acceptance decision. If preservation fails, none of them may be published.

## Governance

These tables summarize the histories recorded on `main` as of December 30, 2026.

The source documents retain the full decisions and their grounds.

### Approved documents

| Document | Scope | Approval | Progress |
| --- | --- | --- | --- |
| [DD-H-0-R-1](./hypothesis/DD-H-0-R-1.ddoc.md) | Universal document structure and syntax | `approved` | `finished` |
| [DD-H-1-R-1](./hypothesis/DD-H-1-R-1.ddoc.md) | Document templates and obligations | `approved` | `active` |
| [DD-G-0-R-1](./docs/governances/DD-G-0-R-1.ddoc.md) | Project authority, decisions, and release governance | `approved` | `active` |
| [DD-G-1-R-2](./docs/governances/DD-G-1-R-2.ddoc.md) | Development, repository operations, testing, and handoff | `approved` | `active` |

The Hypotheses define the language. Project governance applies to DreamData's own development.

The approval of `DD-G-1-R-2` covers `0.1.0-alpha` development. Its requirement of one logical change to one file per development commit applies to work on DreamData itself.

### Proposals, plans, and earlier revisions

| Document | Scope | Approval | Progress |
| --- | --- | --- | --- |
| [DD-H-0-A-1](./hypothesis/DD-H-0-A-1.ddoc.md) | Proposed registration rule | `unreviewed` | `drafted` |
| [DD-S-1-R-2](./docs/specifications/DD-S-1-R-2.ddoc.md) | Rust Core successor specification | `unreviewed` | `drafted` |
| [DD-I-1-R-1](./docs/implementation-plans/DD-I-1-R-1.ddoc.md) | Implementation plan targeting `DD-S-1-R-1` | `pending` | `drafted` |
| [DD-S-1-R-1](./docs/specifications/DD-S-1-R-1.ddoc.md) | Earlier Rust Core specification | `revoked` | `terminated` |
| [DD-G-1-R-1](./docs/governances/DD-G-1-R-1.ddoc.md) | Earlier development policy | `revoked` | `terminated` |

## Roadmap

The document schema is `1.0.0`. The experimental product target is `0.1.0-alpha`.

Product release qualification requires a separate decision.

| Specification family | Deliverable | Status |
| --- | --- | --- |
| `DD-S-1` | Rust Core, Git service, archive, and review tools | R2 specification drafted |
| `DD-S-2` | Agent skills for authoring and maintaining documents | Planned |
| `DD-S-3` | Production Swift and SwiftUI application | Planned |

The separate macOS prototype `dreamdata-predev` supports navigation, search, source inspection, and review of both status histories. Its source is outside this checkout.

### ORBITAL integration

[ORBITAL](https://github.com/albus-xiao-03/orbital) uses DreamData's document format for its governance drafts.

Future integration could connect an agent's assignment to the exact specification, review findings, implementation plan, and verification evidence behind it.

The projects maintain independent architectures and roadmaps.

## License

DreamData is distributed under the [MIT License](./LICENSE).

Copyright © 2026 albus.xiao