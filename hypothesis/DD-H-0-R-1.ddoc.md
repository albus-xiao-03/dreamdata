<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-H-0-R-1
meanings:
  Project: DreamData
  TopClass: Hypothesis
  TopClassVersion: 0
  SecondClass: Revision
  SecondClassVersion: 1
title: "Universal document structure and syntax"
purpose: "Define the shared source format, classification, metadata, references, version rules and validation of DreamData documents."
owner: "Albus Xiao"
created_at: "2026-12-13T21:14:39Z"
related_files:
  - relation: follows
    archive: DD-H-1-R-1
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-13T21:14:39Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "6b1f080f-ebf8-83e9-ae31-3d05c4d2d1c2"
ground: "The document has been generated. No approval review has been requested for this version."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-26T22:16:30Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The owner requests approval of this exact initialized revision for inclusion in DreamData 0.1.0-alpha. The review covers the universal document structure, syntax, classification, metadata, status histories, reference rules, logical entry model and source preservation requirements."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2026-12-26T22:21:15Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The owner explicitly approves this exact revision as the universal document governance baseline for DreamData 0.1.0-alpha. The approval includes the logical entry model and the previously accepted governance addendum. This decision authorizes reliance on the revision within the experimental release scope. Qualification for a stable product release remains a separate decision."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-13T21:14:39Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "6b1f080f-ebf8-83e9-ae31-3d05c4d2d1c2"
ground: "The source has been generated. Verification of this version has not started."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-26T22:18:35Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Verification of the initialized Hypothesis has begun for DreamData 0.1.0-alpha. The examination covers structural validity, consistency with the approved governance and addendum, declaration integrity, rule coverage, reference resolution and compatibility with the document-specific profiles."
related_files:
  - relation: references
    archive: DD-H-1-R-1
-->

<!-- dreamdata:status
sequence: 3
state: finished
changed_at: "2026-12-26T22:24:15Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Verification of this exact governance revision is complete. The universal source structure, archive identity, declaration model, status histories, reference rules, logical entry semantics and governing-term coverage have been examined. Material conflicts have been resolved. The revision is ready for inclusion in DreamData 0.1.0-alpha. Implementation of downstream tooling and qualification for a stable product release remain outside this completion decision."
related_files:
  - relation: references
    archive: DD-H-1-R-1
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  PUR: "Purpose and intended outcomes"
  SCP: "Boundaries and delegated authority"
  CLS: "Classification, naming and allocation"
  SRC: "Source order, syntax and preservation"
  ARC: "File identity and descriptive metadata"
  CAT: "Optional file annotations"
  LNK: "Target addresses and relationship semantics"
  LOC: "Local work, transfer and promotion"
  STS: "Independent histories, states and actors"
  CHG: "Immutability, succession and journal operations"
  MDL: "Logical identity and structural declarations"
  BDY: "Visible spans, writing and rendering"
entries:
  T: {meaning: Term, role: term}
  E: {meaning: Example, role: example}
nodes:
  - {code: DOC, type: document, parent: null, title: "Universal document structure and syntax"}
  - {code: SEC-1, type: section, parent: DOC, role: purpose, title: "Purpose"}
  - {code: PUR-T-1, type: entry, parent: SEC-1, context: PUR, entry: T, number: 1, title: "Readable source"}
  - {code: PUR-T-2, type: entry, parent: SEC-1, context: PUR, entry: T, number: 2, title: "Traceable decisions"}
  - {code: PUR-T-3, type: entry, parent: SEC-1, context: PUR, entry: T, number: 3, title: "Portable records"}
  - {code: SEC-2, type: section, parent: DOC, role: scope, title: "Scope"}
  - {code: SCP-T-1, type: entry, parent: SEC-2, context: SCP, entry: T, number: 1, title: "Classification and versions"}
  - {code: SCP-T-2, type: entry, parent: SEC-2, context: SCP, entry: T, number: 2, title: "Source and metadata"}
  - {code: SCP-T-3, type: entry, parent: SEC-2, context: SCP, entry: T, number: 3, title: "References and local work"}
  - {code: SCP-T-4, type: entry, parent: SEC-2, context: SCP, entry: T, number: 4, title: "Status histories"}
  - {code: SCP-T-5, type: entry, parent: SEC-2, context: SCP, entry: T, number: 5, title: "Structure and presentation"}
  - {code: SCP-T-6, type: entry, parent: SEC-2, context: SCP, entry: T, number: 6, title: "Limits of illustrations"}
  - {code: SCP-T-7, type: entry, parent: SEC-2, context: SCP, entry: T, number: 7, title: "Required content"}
  - {code: SCP-T-8, type: entry, parent: SEC-2, context: SCP, entry: T, number: 8, title: "Section templates"}
  - {code: SCP-T-9, type: entry, parent: SEC-2, context: SCP, entry: T, number: 9, title: "Specialized fields"}
  - {code: SCP-T-10, type: entry, parent: SEC-2, context: SCP, entry: T, number: 10, title: "Required relationships"}
  - {code: SCP-T-11, type: entry, parent: SEC-2, context: SCP, entry: T, number: 11, title: "Lifecycle decisions"}
  - {code: SCP-T-12, type: entry, parent: SEC-2, context: SCP, entry: T, number: 12, title: "Content validation"}
  - {code: SEC-3, type: section, parent: DOC, role: rule_group, title: "Classification and file identity"}
  - {code: CLS-T-1, type: entry, parent: SEC-3, context: CLS, entry: T, number: 1, title: "Archive grammar"}
  - {code: CLS-T-2, type: entry, parent: SEC-3, context: CLS, entry: T, number: 2, title: "Top classes"}
  - {code: CLS-T-3, type: entry, parent: SEC-3, context: CLS, entry: T, number: 3, title: "Second classes"}
  - {code: CLS-T-4, type: entry, parent: SEC-3, context: CLS, entry: T, number: 4, title: "Reserved Hypotheses"}
  - {code: CLS-T-5, type: entry, parent: SEC-3, context: CLS, entry: T, number: 5, title: "Number allocation"}
  - {code: CLS-T-6, type: entry, parent: SEC-3, context: CLS, entry: T, number: 6, title: "Canonical filename"}
  - {code: SEC-4, type: section, parent: DOC, role: rule_group, title: "Annotated Markdown"}
  - {code: SRC-T-1, type: entry, parent: SEC-4, context: SRC, entry: T, number: 1, title: "Region order"}
  - {code: SRC-T-2, type: entry, parent: SEC-4, context: SRC, entry: T, number: 2, title: "Directive recognition"}
  - {code: SRC-T-3, type: entry, parent: SEC-4, context: SRC, entry: T, number: 3, title: "Comment envelope"}
  - {code: SRC-T-4, type: entry, parent: SEC-4, context: SRC, entry: T, number: 4, title: "Escaping payload strings"}
  - {code: SRC-T-5, type: entry, parent: SEC-4, context: SRC, entry: T, number: 5, title: "Restricted YAML"}
  - {code: SRC-T-6, type: entry, parent: SEC-4, context: SRC, entry: T, number: 6, title: "Preserve the source"}
  - {code: SEC-5, type: section, parent: DOC, role: rule_group, title: "Archive and additional metadata"}
  - {code: ARC-T-1, type: entry, parent: SEC-5, context: ARC, entry: T, number: 1, title: "Closed record"}
  - {code: ARC-T-2, type: entry, parent: SEC-5, context: ARC, entry: T, number: 2, title: "Structured meanings"}
  - {code: CAT-T-1, type: entry, parent: SEC-5, context: CAT, entry: T, number: 1, title: "Optional annotations"}
  - {code: CAT-T-2, type: entry, parent: SEC-5, context: CAT, entry: T, number: 2, title: "Authority of core metadata"}
  - {code: SEC-6, type: section, parent: DOC, role: rule_group, title: "References and relationships"}
  - {code: LNK-T-1, type: entry, parent: SEC-6, context: LNK, entry: T, number: 1, title: "Target addresses"}
  - {code: LNK-T-2, type: entry, parent: SEC-6, context: LNK, entry: T, number: 2, title: "Direction and record shape"}
  - {code: LNK-T-3, type: entry, parent: SEC-6, context: LNK, entry: T, number: 3, title: "Archive verbs"}
  - {code: LNK-T-4, type: entry, parent: SEC-6, context: LNK, entry: T, number: 4, title: "Event verbs"}
  - {code: LNK-T-5, type: entry, parent: SEC-6, context: LNK, entry: T, number: 5, title: "Vocabulary changes"}
  - {code: SEC-7, type: section, parent: DOC, role: rule_group, title: "Local Only material"}
  - {code: LOC-T-1, type: entry, parent: SEC-7, context: LOC, entry: T, number: 1, title: "Local custody"}
  - {code: LOC-T-2, type: entry, parent: SEC-7, context: LOC, entry: T, number: 2, title: "Independence of recipients"}
  - {code: LOC-T-3, type: entry, parent: SEC-7, context: LOC, entry: T, number: 3, title: "Outgoing references"}
  - {code: LOC-T-4, type: entry, parent: SEC-7, context: LOC, entry: T, number: 4, title: "Promotion"}
  - {code: SEC-8, type: section, parent: DOC, role: rule_group, title: "Approval and Progress"}
  - {code: STS-T-1, type: entry, parent: SEC-8, context: STS, entry: T, number: 1, title: "Bounded histories"}
  - {code: STS-T-2, type: entry, parent: SEC-8, context: STS, entry: T, number: 2, title: "Initial and current states"}
  - {code: STS-T-3, type: entry, parent: SEC-8, context: STS, entry: T, number: 3, title: "Event fields"}
  - {code: STS-T-4, type: entry, parent: SEC-8, context: STS, entry: T, number: 4, title: "Actor record"}
  - {code: STS-T-5, type: entry, parent: SEC-8, context: STS, entry: T, number: 5, title: "Approval vocabulary"}
  - {code: STS-T-6, type: entry, parent: SEC-8, context: STS, entry: T, number: 6, title: "Progress vocabulary"}
  - {code: STS-T-7, type: entry, parent: SEC-8, context: STS, entry: T, number: 7, title: "Direct transitions"}
  - {code: SEC-9, type: section, parent: DOC, role: rule_group, title: "Immutability and new versions"}
  - {code: CHG-T-1, type: entry, parent: SEC-9, context: CHG, entry: T, number: 1, title: "Content versions"}
  - {code: CHG-T-2, type: entry, parent: SEC-9, context: CHG, entry: T, number: 2, title: "Release boundary"}
  - {code: CHG-T-3, type: entry, parent: SEC-9, context: CHG, entry: T, number: 3, title: "Single insertion"}
  - {code: CHG-T-4, type: entry, parent: SEC-9, context: CHG, entry: T, number: 4, title: "Serialized writes"}
  - {code: CHG-T-5, type: entry, parent: SEC-9, context: CHG, entry: T, number: 5, title: "Append validation"}
  - {code: CHG-T-6, type: entry, parent: SEC-9, context: CHG, entry: T, number: 6, title: "Immutable-content digest"}
  - {code: CHG-T-7, type: entry, parent: SEC-9, context: CHG, entry: T, number: 7, title: "Historical correction"}
  - {code: CHG-T-8, type: entry, parent: SEC-9, context: CHG, entry: T, number: 8, title: "Schema migration"}
  - {code: SEC-10, type: section, parent: DOC, role: rule_group, title: "Logical identity and structural placement"}
  - {code: MDL-T-1, type: entry, parent: SEC-10, context: MDL, entry: T, number: 1, title: "Declaration table"}
  - {code: MDL-T-2, type: entry, parent: SEC-10, context: MDL, entry: T, number: 2, title: "Node fields"}
  - {code: MDL-T-3, type: entry, parent: SEC-10, context: MDL, entry: T, number: 3, title: "Parent tree"}
  - {code: MDL-T-4, type: entry, parent: SEC-10, context: MDL, entry: T, number: 4, title: "Logical context"}
  - {code: MDL-T-5, type: entry, parent: SEC-10, context: MDL, entry: T, number: 5, title: "Entry type"}
  - {code: MDL-T-6, type: entry, parent: SEC-10, context: MDL, entry: T, number: 6, title: "Component names"}
  - {code: MDL-T-7, type: entry, parent: SEC-10, context: MDL, entry: T, number: 7, title: "Entry identity"}
  - {code: MDL-T-8, type: entry, parent: SEC-10, context: MDL, entry: T, number: 8, title: "Stable successors"}
  - {code: MDL-T-9, type: entry, parent: SEC-10, context: MDL, entry: T, number: 9, title: "Explicit associations"}
  - {code: SEC-11, type: section, parent: DOC, role: rule_group, title: "Visible body and rendering"}
  - {code: BDY-T-1, type: entry, parent: SEC-11, context: BDY, entry: T, number: 1, title: "Spans and titles"}
  - {code: BDY-T-2, type: entry, parent: SEC-11, context: BDY, entry: T, number: 2, title: "Heading depth"}
  - {code: BDY-T-3, type: entry, parent: SEC-11, context: BDY, entry: T, number: 3, title: "Normative language"}
  - {code: BDY-T-4, type: entry, parent: SEC-11, context: BDY, entry: T, number: 4, title: "Readable source and views"}
  - {code: BDY-T-5, type: entry, parent: SEC-11, context: BDY, entry: T, number: 5, title: "Comment anchors"}
  - {code: SEC-12, type: section, parent: DOC, role: compatibility, title: "Compatibility and changes"}
  - {code: SEC-13, type: section, parent: DOC, role: conformance, title: "Conformance"}
  - {code: SEC-14, type: section, parent: DOC, role: appendix, title: "Appendix"}
  - {code: CLS-E-1, type: entry, parent: SEC-14, context: CLS, entry: E, number: 1, title: "Families, series and filenames"}
  - {code: CHG-E-1, type: entry, parent: SEC-14, context: CHG, entry: E, number: 1, title: "Which identity changes"}
  - {code: MDL-E-1, type: entry, parent: SEC-14, context: MDL, entry: E, number: 1, title: "Local names and symbols"}
  - {code: MDL-E-2, type: entry, parent: SEC-14, context: MDL, entry: E, number: 2, title: "One context across sections"}
  - {code: MDL-E-3, type: entry, parent: SEC-14, context: MDL, entry: E, number: 3, title: "An explicit target"}
  - {code: LNK-E-1, type: entry, parent: SEC-14, context: LNK, entry: E, number: 1, title: "Logical and exact references"}
  - {code: SRC-E-1, type: entry, parent: SEC-14, context: SRC, entry: E, number: 1, title: "Escaped comment terminator"}
  - {code: SRC-E-2, type: entry, parent: SEC-14, context: SRC, entry: E, number: 2, title: "Complete Notes snapshot"}
  - {code: STS-E-1, type: entry, parent: SEC-14, context: STS, entry: E, number: 1, title: "Actor categories"}
  - {code: LNK-E-2, type: entry, parent: SEC-14, context: LNK, entry: E, number: 2, title: "Revised comments"}
  - {code: CHG-E-2, type: entry, parent: SEC-14, context: CHG, entry: E, number: 2, title: "Resume independent verification"}
  - {code: CHG-E-3, type: entry, parent: SEC-14, context: CHG, entry: E, number: 3, title: "Correct a historical attribution"}
  - {code: CHG-E-4, type: entry, parent: SEC-14, context: CHG, entry: E, number: 4, title: "Rejected operations"}
-->

<!-- dreamdata:additional
annotations:
  generating_tools: [Codex]
-->

<!-- dreamdata:begin
code: DOC
-->

# Universal document structure and syntax

Generation fixes each version’s content, eligible non-H files allow one genuine event in one history per operation, and only a new DreamData release can change a Hypothesis.

<!-- dreamdata:begin
code: SEC-1
-->

## Purpose

<!-- dreamdata:begin
code: PUR-T-1
-->

### Readable source

`PUR-T-1` · People and tools need to read the same file.

Readers can use ordinary Markdown while DreamData recovers the complete structure and metadata.

<!-- dreamdata:end
code: PUR-T-1
-->

<!-- dreamdata:begin
code: PUR-T-2
-->

### Traceable decisions

`PUR-T-2` · Reviewers need to distinguish content, approval, work and amendment adoption.

Each decision can be traced to its exact version, evidence and actor without rewriting history.

<!-- dreamdata:end
code: PUR-T-2
-->

<!-- dreamdata:begin
code: PUR-T-3
-->

### Portable records

`PUR-T-3` · Projects need stable identities and self-contained records across environments and releases.

References retain their meaning and published work remains usable independently of local material.

<!-- dreamdata:end
code: PUR-T-3
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Scope

<!-- dreamdata:begin
code: SCP-T-1
-->

### Classification and versions

`SCP-T-1` · included · File identity, naming, allocation, replacement and release boundaries.

Serves `PUR-T-2`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-1
-->

<!-- dreamdata:begin
code: SCP-T-2
-->

### Source and metadata

`SCP-T-2` · included · The shared language, basic information, source regions, archive, annotations, parsing and preservation.

Serves `PUR-T-1`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-2
-->

<!-- dreamdata:begin
code: SCP-T-3
-->

### References and local work

`SCP-T-3` · included · Addressing, relationships, transfer and independence of material in every region.

Serves `PUR-T-2`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-3
-->

<!-- dreamdata:begin
code: SCP-T-4
-->

### Status histories

`SCP-T-4` · included · Approval and Progress records, actor attribution, transitions, insertion and integrity checks.

Serves `PUR-T-2`

<!-- dreamdata:end
code: SCP-T-4
-->

<!-- dreamdata:begin
code: SCP-T-5
-->

### Structure and presentation

`SCP-T-5` · included · Declarations, logical identity, nesting, writing, rendering and universal validation at every depth.

Serves `PUR-T-1`, `PUR-T-2`

<!-- dreamdata:end
code: SCP-T-5
-->

<!-- dreamdata:begin
code: SCP-T-6
-->

### Limits of illustrations

`SCP-T-6` · excluded · Prescribing document contents from syntax or relationship illustrations.

Serves `PUR-T-1`

<!-- dreamdata:end
code: SCP-T-6
-->

<!-- dreamdata:begin
code: SCP-T-7
-->

### Required content

`SCP-T-7` · delegated · The information each document type must contain.

Serves `PUR-T-1`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-7
-->

<!-- dreamdata:begin
code: SCP-T-8
-->

### Section templates

`SCP-T-8` · delegated · Section templates for specifications, implementation plans, reviews, amendments and handoffs.

Serves `PUR-T-1`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-8
-->

<!-- dreamdata:begin
code: SCP-T-9
-->

### Specialized fields

`SCP-T-9` · delegated · Type-specific entry attributes, handoff fields and annotation requirements.

Serves `PUR-T-1`, `PUR-T-3`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-9
-->

<!-- dreamdata:begin
code: SCP-T-10
-->

### Required relationships

`SCP-T-10` · delegated · Which links, entry associations and coverage records each type must supply.

Serves `PUR-T-2`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-10
-->

<!-- dreamdata:begin
code: SCP-T-11
-->

### Lifecycle decisions

`SCP-T-11` · delegated · Permitted direct transitions, their conditions and the approval and completion criteria for each type.

Serves `PUR-T-2`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-11
-->

<!-- dreamdata:begin
code: SCP-T-12
-->

### Content validation

`SCP-T-12` · delegated · Document-specific workflows, semantic obligations and content validation profiles.

Serves `PUR-T-1`, `PUR-T-2`

Delegated to `DD-H-1-R-1`

<!-- dreamdata:end
code: SCP-T-12
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Classification and file identity

<!-- dreamdata:begin
code: CLS-T-1
-->

### Archive grammar

`CLS-T-1` · A file receives an identity.

Applies within `SCP-T-1`

Its archive code MUST have the form `ProjectShorten-TopClass-TopClassNumber-SecondClass-SecondClassNumber`. The first three components identify a document family. The last two select a series and its number. The file MUST expand its project and classification symbols. `DD` means DreamData.

<!-- dreamdata:end
code: CLS-T-1
-->

<!-- dreamdata:begin
code: CLS-T-2
-->

### Top classes

`CLS-T-2` · A project assigns a top class.

Applies within `SCP-T-1`

It MUST use the following meanings for the defined symbols and explicitly define any new symbol.

- `H` Hypothesis, reserved for DreamData releases
- `S` Specification
- `I` Implementation plan
- `D` Design document
- `T` Test plan
- `V` Verification report
- `O` Operational guide
- `G` Governance document
- `P` Prompt document
- `N` Notes
- `E` Evidence record
- `L` Local Only

<!-- dreamdata:end
code: CLS-T-2
-->

<!-- dreamdata:begin
code: CLS-T-3
-->

### Second classes

`CLS-T-3` · A file is classified within a family.

Applies within `SCP-T-1`

It MUST use one of three fixed series.

- `R` Revision is the actual document, including an actual document still in draft.
- `C` Comments is a separate comments or review file.
- `A` Amendment is a separate proposal for changes awaiting incorporation. Concrete amendments and PR-ish fix proposals belong here.

<!-- dreamdata:end
code: CLS-T-3
-->

<!-- dreamdata:begin
code: CLS-T-4
-->

### Reserved Hypotheses

`CLS-T-4` · An operation concerns `H`.

Applies within `SCP-T-1`

Only a DreamData release MAY supply an `H` file. Other projects MUST NOT use or redefine `H`. DreamData MUST reject user creation in every series, including initial creation, revision, companion creation, copying to a new identity, import, promotion, migration and reclassification. Users MAY read and reference existing Hypotheses under the general reference rules.

<!-- dreamdata:end
code: CLS-T-4
-->

<!-- dreamdata:begin
code: CLS-T-5
-->

### Number allocation

`CLS-T-5` · A family or series number is assigned.

Applies within `SCP-T-1`

Both numbers MUST be non-negative integers. Allocation normally starts at 1. Zero MAY identify a special case, typically a general rule governing subsequent files. Allocate family numbers independently per project and top class, and `R`, `C` and `A` independently per family. Removed identities MUST NOT be reused. Classification numbers, schema versions, project milestones, releases and Git commits remain distinct.

<!-- dreamdata:end
code: CLS-T-5
-->

<!-- dreamdata:begin
code: CLS-T-6
-->

### Canonical filename

`CLS-T-6` · A file is named or validated.

Applies within `SCP-T-1`

The filename MUST equal the exact case-sensitive bare archive code followed by `.ddoc.md`, giving `ProjectShorten-TopClass-TopClassNumber-SecondClass-SecondClassNumber.ddoc.md`. The nested suffix identifies a candidate and preserves the Markdown extension. Validators MUST check the filename, archive comment and all document rules together. Plain `.md` and alternate suffixes fail.

<!-- dreamdata:end
code: CLS-T-6
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Annotated Markdown

<!-- dreamdata:begin
code: SRC-T-1
-->

### Region order

`SRC-T-1` · A source file is assembled or read.

Applies within `SCP-T-2`

It MUST contain, in order, one `dreamdata:archive` comment, one bounded status region, one `dreamdata:table` comment, at most one `dreamdata:additional` comment and the entire visible body inside its declared root. Omit the additional region when unused.

<!-- dreamdata:end
code: SRC-T-1
-->

<!-- dreamdata:begin
code: SRC-T-2
-->

### Directive recognition

`SRC-T-2` · A reader identifies annotations.

Applies within `SCP-T-2`

It MUST parse Markdown structure first and recognize only standalone, top-level HTML comments in the exact `dreamdata:` namespace by complete directive name. Inline, indented and fenced code are literal. Directives inside lists, blockquotes or other containers are outside the initial authoring profile. Ordinary comments remain ordinary. See [CommonMark HTML blocks](https://spec.commonmark.org/current/#html-blocks).

<!-- dreamdata:end
code: SRC-T-2
-->

<!-- dreamdata:begin
code: SRC-T-3
-->

### Comment envelope

`SRC-T-3` · A directive is written or decoded.

Applies within `SCP-T-2`

It MUST be a valid multiline HTML comment. Start at column zero with `<!--`, a space and the complete directive name. Put the payload, if required, on following lines and `-->` alone on the closing line. Separate directives and surrounding Markdown with blank lines. No extra outer blank line is needed at a file boundary. Validate the raw envelope before decoding YAML. Reject nested openers and premature or malformed closers. See [HTML comment syntax](https://html.spec.whatwg.org/multipage/syntax.html#comments).

<!-- dreamdata:end
code: SRC-T-3
-->

<!-- dreamdata:begin
code: SRC-T-4
-->

### Escaping payload strings

`SRC-T-4` · An annotation string contains an angle bracket.

Applies within `SCP-T-2`

It MUST use a YAML double-quoted string with `\u003C` for `<` and `\u003E` for `>`. Quoting alone cannot protect an HTML comment terminator.

<!-- dreamdata:end
code: SRC-T-4
-->

<!-- dreamdata:begin
code: SRC-T-5
-->

### Restricted YAML

`SRC-T-5` · A data directive is parsed.

Applies within `SCP-T-2`

Its payload MUST be a restricted YAML mapping with explicit value types. Reject duplicate keys, aliases, merge keys, custom tags, conflicting declarations and title or classification mismatches. The six status boundaries MUST carry no payload, fields or values.

<!-- dreamdata:end
code: SRC-T-5
-->

<!-- dreamdata:begin
code: SRC-T-6
-->

### Preserve the source

`SRC-T-6` · A reader, renderer or editor processes source.

Applies within `SCP-T-2`

It MUST read metadata from the original annotated Markdown before rendering or sanitizing, hide structural comments in ordinary output and preserve source instead of rebuilding it from HTML. Preserve ordinary comments, unchanged text and permitted unknown annotations in successors. Detect missing or damaged annotations. Report malformed or unknown directives visibly, preserve unsupported reserved directives and never reinterpret them, discard them silently, silently rewrite unsupported schemas or reconstruct missing identities.

**Rationale** Editors that discard comments can destroy the structure.

<!-- dreamdata:end
code: SRC-T-6
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Archive and additional metadata

<!-- dreamdata:begin
code: ARC-T-1
-->

### Closed record

`ARC-T-1` · The owning file is generated.

Applies within `SCP-T-2`

The immutable archive MUST contain exactly the nine mandatory case-sensitive fields below. Nested mappings accept only defined keys. Missing and extra keys fail at every level. Permitted empty values do not permit omission. Extensions, optional annotations and digests MUST NOT appear anywhere in the archive.

- `format` is `dreamdata`.
- `schema` is the general syntax and metadata version string, initially `"1.0.0"`.
- `archive` is the authoritative five-part code without suffix or fragment.
- `meanings` expands that code.
- `title` matches the declared root title and visible H1.
- `purpose` states this file’s specific purpose.
- `owner` identifies the accountable human or team.
- `created_at` gives this generated version’s UTC creation time.
- `related_files` lists typed file-level relationships to exact versions or their declared nodes. Use `[]` for none.

<!-- dreamdata:end
code: ARC-T-1
-->

<!-- dreamdata:begin
code: ARC-T-2
-->

### Structured meanings

`ARC-T-2` · The classification is expanded.

Applies within `SCP-T-2`

`meanings` MUST contain exactly these case-sensitive keys in agreement with the authoritative code.

- `Project` is the nonempty expanded project name.
- `TopClass` is the nonempty expanded top class name.
- `TopClassVersion` is the integer `TopClassNumber` identifying the family.
- `SecondClass` is the nonempty expanded second class name.
- `SecondClassVersion` is the integer `SecondClassNumber` in that series.

The names are strings. Both integers are non-negative. Reject free text, lists, the former `project/top_class/second_class` mapping, wrong casing, types or values, and extra or missing keys. The version labels do not change numbering semantics.

<!-- dreamdata:end
code: ARC-T-2
-->

<!-- dreamdata:begin
code: CAT-T-1
-->

### Optional annotations

`CAT-T-1` · A file carries optional annotations.

Applies within `SCP-T-2`

It MAY have one immutable `dreamdata:additional` catalog with an `annotations` mapping immediately after the table and before the body. File annotations belong exclusively here, including contributors, generating tools, tags, external sources, project releases and milestones. Names and values are extensible within restricted YAML. Without annotations the body MUST follow the table directly. Never infer a release from document numbers.

<!-- dreamdata:end
code: CAT-T-1
-->

<!-- dreamdata:begin
code: CAT-T-2
-->

### Authority of core metadata

`CAT-T-2` · A catalog is validated or preserved.

Applies within `SCP-T-2`

The catalog MUST NOT override or redefine any archive field, supply a missing archive field or accept an invalid field moved out of the archive. It MUST NOT alter declarations, introduce undeclared nodes, replace events or bypass reference restrictions. Reject malformed, repeated or misplaced catalogs and any such bypass. Preserve permitted unknown keys as annotation data without inferring core semantics.

<!-- dreamdata:end
code: CAT-T-2
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:begin
code: SEC-6
-->

## References and relationships

<!-- dreamdata:begin
code: LNK-T-1
-->

### Target addresses

`LNK-T-1` · A file or node is addressed.

Applies within `SCP-T-3`

An exact address MUST use the bare five-part archive code, optionally followed by `#` and a code declared in that exact version. `archive-code#entry-code` selects an entry. A logical `family-code#entry-code` MAY track the same entry across revisions. Every `related_files` target MUST pin an exact version, including comments and amendments. No companion edit number is needed. Printed section numbers alone and local event sequences cannot identify target nodes.

<!-- dreamdata:end
code: LNK-T-1
-->

<!-- dreamdata:begin
code: LNK-T-2
-->

### Direction and record shape

`LNK-T-2` · A relationship is stored.

Applies within `SCP-T-3`

Each record MUST contain exactly `relation` for the case-sensitive verb and `archive` for the exact target. Direction runs from the owning file or individual event to the target. Store separate records for separate responsibilities. Derive incoming views. Reject unknown verbs, case differences, aliases, inverse spellings, `related_to` and floating targets.

<!-- dreamdata:end
code: LNK-T-2
-->

<!-- dreamdata:begin
code: LNK-T-3
-->

### Archive verbs

`LNK-T-3` · A relationship describes immutable content at generation.

Applies within `SCP-T-3`

The file MUST use only this archive catalog. A declared entry can narrow adoption or coverage.

- `supersedes` identifies a predecessor actually replaced within the same document identity.
- `derives` identifies an origin of adopted content, including the original for a necessary correction.
- `follows` identifies governing authority.
- `requires` identifies a prerequisite.
- `references` identifies a file or declared entry cited for information.
- `elaborates` identifies material explained in greater detail.
- `plans` identifies obligations whose implementation the source plans.
- `prescribes` identifies the target whose verification the source plans.
- `verifies` identifies a target for which verification was performed, without asserting an outcome.
- `reviews` identifies the document assessed by comments.
- `proposes` identifies the baseline for proposed amendment changes.
- `answers` identifies a request, question or finding answered.
- `incorporates` identifies amendment material actually adopted.
- `cites` identifies evidence supporting a claim.

Classification, approval, implementation progress and amendment incorporation are distinct. Record approval, completion and amendment disposition in the relevant histories.

<!-- dreamdata:end
code: LNK-T-3
-->

<!-- dreamdata:begin
code: LNK-T-4
-->

### Event verbs

`LNK-T-4` · A relationship supports one status change.

Applies within `SCP-T-3`

The event MUST use only the following verbs, with the same record, addressing and compatibility rules. Shared verbs take their source from placement. Event links never alter the archive.

- `references` identifies information relevant to the change.
- `requires` identifies a prerequisite relevant to the event.
- `answers` identifies a request, question or finding addressed.
- `cites` identifies supporting evidence for this event.
- `promotes` identifies the independent non-L recipient of material from the L source and occurs only in that source’s promotion event.

<!-- dreamdata:end
code: LNK-T-4
-->

<!-- dreamdata:begin
code: LNK-T-5
-->

### Vocabulary changes

`LNK-T-5` · A later Hypothesis changes a relationship name.

Applies within `SCP-T-3`

The engine MUST interpret a historical spelling under the schema that defined it. Agent skills MUST notify agents of the schema change and current spelling. A former name MUST NOT become a current alias.

<!-- dreamdata:end
code: LNK-T-5
-->

<!-- dreamdata:end
code: SEC-6
-->

<!-- dreamdata:begin
code: SEC-7
-->

## Local Only material

<!-- dreamdata:begin
code: LOC-T-1
-->

### Local custody

`LOC-T-1` · Temporary work is classified `L`.

Applies within `SCP-T-3`

The same immutable-version and journal rules MUST apply. Keep files, histories and their `C` and `A` companions local. Exclude them from commits, automatic remote ingestion or export and routine publication. A user MAY direct transfer for an environment handoff. Temporary status grants no automatic deletion authority.

<!-- dreamdata:end
code: LOC-T-1
-->

<!-- dreamdata:begin
code: LOC-T-2
-->

### Independence of recipients

`LOC-T-2` · Any non-L file adopts material from an L file.

Applies within `SCP-T-3`

It MUST contain all adopted material and the context needed to understand and use it independently. Review MUST establish usability without the local source. This covers every source and receiving series.

<!-- dreamdata:end
code: LOC-T-2
-->

<!-- dreamdata:begin
code: LOC-T-3
-->

### Outgoing references

`LOC-T-3` · A reference occurs anywhere in a file.

Applies within `SCP-T-3`

A non-L file MUST NOT depend on, cite, link to or include by reference any L file or entry. Soft citation directs a reader or tool elsewhere instead of including the material used. Reject actual direct and indirect references throughout archive, events, declarations, catalog and body, including provenance, paths, URLs and aliases. Literal classification and syntax illustrations are not outgoing references. L files MAY reference L and non-L files under general rules.

<!-- dreamdata:end
code: LOC-T-3
-->

<!-- dreamdata:begin
code: LOC-T-4
-->

### Promotion

`LOC-T-4` · Local work is promoted.

Applies within `SCP-T-3`

Promotion MUST preserve the original and create a new eligible non-L, non-H file with its own declarations and self-contained content. Only a genuine permitted source status change MAY record `promotes` toward the recipient. A link alone cannot authorize an append or modify the source archive.

<!-- dreamdata:end
code: LOC-T-4
-->

<!-- dreamdata:end
code: SEC-7
-->

<!-- dreamdata:begin
code: SEC-8
-->

## Approval and Progress

<!-- dreamdata:begin
code: STS-T-1
-->

### Bounded histories

`STS-T-1` · The status region is read.

Applies within `SCP-T-4`

One `dreamdata:status:begin` and `dreamdata:status:end` pair MUST contain only whitespace and two sub-blocks in order. First use `dreamdata:approval:begin` and `dreamdata:approval:end`, then `dreamdata:progress:begin` and `dreamdata:progress:end`. Each contains only whitespace and one or more `dreamdata:status` entries. Each boundary is a separate payload-free multiline comment. Nest logical spans only. Reject absent, duplicate, crossed, mismatched, misplaced or incorrectly nested groups and entries. Boundaries and sequences need no node rows.

<!-- dreamdata:end
code: STS-T-1
-->

<!-- dreamdata:begin
code: STS-T-2
-->

### Initial and current states

`STS-T-2` · A version is generated or its states are read.

Applies within `SCP-T-4`

Generation MUST explicitly record sequence 1 in each independent history, Approval `unreviewed` and Progress `drafted`. Neither is implicit. Derive each current state from its own final valid event. Updating one leaves the other unchanged. There MUST NOT be a third sub-block or combined mutable status. Progress concerns the work identified by the file’s purpose and content. Completion does not imply approval.

<!-- dreamdata:end
code: STS-T-2
-->

<!-- dreamdata:begin
code: STS-T-3
-->

### Event fields

`STS-T-3` · A state is recorded.

Applies within `SCP-T-4`

A `dreamdata:status` mapping MUST appear in exactly one matching sub-block and contain the six required fields below. Only the optional immutable-content digest defined under `CHG-T-6` may supplement them.

- `sequence` is a consecutive positive integer within that history and determines order.
- `state` is a case-sensitive member of its enclosing vocabulary.
- `changed_at` is the UTC time of the actual change.
- `actor` is the inline record of who acted.
- `ground` explains the action and its basis, including owner approval when relevant.
- `related_files` contains the exact typed event targets or explicit YAML `null` when absent.

Infer the category from the enclosing block. Reject event-level `type` and obsolete `event`, `reason` and `corrects_sequence` fields.

<!-- dreamdata:end
code: STS-T-3
-->

<!-- dreamdata:begin
code: STS-T-4
-->

### Actor record

`STS-T-4` · An event attributes an action.

Applies within `SCP-T-4`

Its inline `actor` MUST be independent of a mutable registry and contain exactly four case-sensitive fields.

- `type` is `human` for a person acting directly, `agent` for AI acting through an identifiable execution context or `system` for a non-agent service or automation.
- `id` is a stable, unique, nonempty string. A product name alone is insufficient.
- `name` is a nonempty human-readable string.
- `session_id` is the real nonempty originating session string or explicit `null` if unavailable or inapplicable.

Keep the same actor ID across sessions. Change only the session identifier to reflect a new session. Never fabricate it. Identity alone grants no approval authority. Reject unknown types, incorrect field types, empty required strings and missing or extra keys.

<!-- dreamdata:end
code: STS-T-4
-->

<!-- dreamdata:begin
code: STS-T-5
-->

### Approval vocabulary

`STS-T-5` · An Approval event is interpreted.

Applies within `SCP-T-4`

Its state MUST have one of these meanings.

- `unreviewed` means no approval review has been requested.
- `pending` means review was requested and a decision is awaited.
- `approved` means approval was granted for this exact immutable version.
- `rejected` means approval was explicitly refused.
- `revoked` means a previously granted approval was rescinded.
- `withdrawn` means the request was cancelled before decision.

<!-- dreamdata:end
code: STS-T-5
-->

<!-- dreamdata:begin
code: STS-T-6
-->

### Progress vocabulary

`STS-T-6` · A Progress event is interpreted.

Applies within `SCP-T-4`

Its state MUST have one of these meanings.

- `drafted` means the immutable version exists and work has not started.
- `active` means work is underway. Starting or resuming work records this state and explains why in `ground`.
- `paused` means a deliberate temporary suspension.
- `blocked` means an unmet prerequisite or external condition prevents work.
- `finished` means the associated work is complete.
- `terminated` means work stopped without completion.

Express replacement through the archive verb `supersedes`.

<!-- dreamdata:end
code: STS-T-6
-->

<!-- dreamdata:begin
code: STS-T-7
-->

### Direct transitions

`STS-T-7` · A history advances or is validated.

Applies within `SCP-T-4`

Every adjacent pair MUST represent a permitted direct transition from the last state in that history under the applicable type rules. Each required intermediate state MUST actually occur and be recorded in its own operation before the next transition. Reject skips. State vocabularies express meanings and do not establish a universal path.

<!-- dreamdata:end
code: STS-T-7
-->

<!-- dreamdata:end
code: SEC-8
-->

<!-- dreamdata:begin
code: SEC-9
-->

## Immutability and new versions

<!-- dreamdata:begin
code: CHG-T-1
-->

### Content versions

`CHG-T-1` · A version is generated or immutable material changes.

Applies within `SCP-T-1`

Generation MUST fix the archive and its relationships, declarations, optional catalog, body and markers immediately, even for drafts, paused work and Local Only files. Any permitted addition, move, removal, rename, typo correction, catalog or relationship change requires a separate file with a fresh unused code. Preserve each prior version. A preferred-version view MAY be derived without rewriting history. Use `supersedes` for actual replacement. A higher comments or amendment number alone implies no replacement.

<!-- dreamdata:end
code: CHG-T-1
-->

<!-- dreamdata:begin
code: CHG-T-2
-->

### Release boundary

`CHG-T-2` · A change would affect an H file.

Applies within `SCP-T-1`

A DreamData release MUST fix the entire H file, including both histories. Reject user edits, status appends and successors. Any change requires a new DreamData release and a fresh unused archive code. Preserve the original.

<!-- dreamdata:end
code: CHG-T-2
-->

<!-- dreamdata:begin
code: CHG-T-3
-->

### Single insertion

`CHG-T-3` · An eligible non-H file receives an in-place update.

Applies within `SCP-T-4`

The operation MUST insert exactly one complete genuine event immediately before the selected history’s end marker under the same archive code. Preserve all earlier bytes and order. A later action records its own actor and circumstances. Never edit, remove, move, reorder or correct recorded events or attribution. Events cannot introduce or replace content, declarations, requirements, findings or plans.

<!-- dreamdata:end
code: CHG-T-3
-->

<!-- dreamdata:begin
code: CHG-T-4
-->

### Serialized writes

`CHG-T-4` · Updates are submitted to one file.

Applies within `SCP-T-4`

DreamData MUST permit at most one append at a time. Reject multiple updates in one request, whether to one or both histories, and reject a competing append even to the other history. Independent reading and numbering confer no concurrent write access.

<!-- dreamdata:end
code: CHG-T-4
-->

<!-- dreamdata:begin
code: CHG-T-5
-->

### Append validation

`CHG-T-5` · A candidate append is compared with the last saved version.

Applies within `SCP-T-4`

It MUST be reproducible by one insertion at the selected tail with the next sequence and a permitted direct transition. Compare the archive, all six boundary comments, original entries, separators, whitespace, formatting, entire other history and every byte from declarations through the body. Reject stale, concurrent, batched, corrective or misplaced updates without changing the saved source.

<!-- dreamdata:end
code: CHG-T-5
-->

<!-- dreamdata:begin
code: CHG-T-6
-->

### Immutable-content digest

`CHG-T-6` · An immutable-content digest is used.

Applies within `SCP-T-4`

It MUST exclude exactly the contiguous bytes from the first `<` of the outer status opening comment to the last `>` of its closing comment, inclusive. This excludes both outer markers and both histories. Include every outside byte, including archive, surrounding separators, declarations, catalog and body. Check boundary integrity separately. Store any recorded digest in a status entry as a supplement to the six fields. A whole-file hash changes on append.

<!-- dreamdata:end
code: CHG-T-6
-->

<!-- dreamdata:begin
code: CHG-T-7
-->

### Historical correction

`CHG-T-7` · An eligible non-H history needs a necessary correction.

Applies within `SCP-T-4`

Create a new file using the next available `SecondClassNumber` in the same series. Its archive MUST record `derives` from the exact original. Initialize both histories anew without copying either. Preserve the original bytes and histories. Routine changes need no correction file.

<!-- dreamdata:end
code: CHG-T-7
-->

<!-- dreamdata:begin
code: CHG-T-8
-->

### Schema migration

`CHG-T-8` · An older flat journal, legacy node fields or invalid component names must change.

Applies within `SCP-T-1`

The conversion MUST be treated as a schema migration and use a new classified file wherever creation is permitted. It cannot be a status append. Preserve archived sources and historical references. User migration cannot create or modify H.

<!-- dreamdata:end
code: CHG-T-8
-->

<!-- dreamdata:end
code: SEC-9
-->

<!-- dreamdata:begin
code: SEC-10
-->

## Logical identity and structural placement

<!-- dreamdata:begin
code: MDL-T-1
-->

### Declaration table

`MDL-T-1` · A body is defined.

Applies within `SCP-T-5`

Before any body use, `dreamdata:table` MUST define `contexts` for local logical meanings, `entries` for symbol definitions with `meaning` and semantic `role`, and `nodes` for ordered declarations. An empty context mapping is valid when unused. Declare the root, every section at every depth and each individual semantic entry separately. Dictionaries create no sections, entries or other body nodes. Validate the entire table before interpreting body references.

<!-- dreamdata:end
code: MDL-T-1
-->

<!-- dreamdata:begin
code: MDL-T-2
-->

### Node fields

`MDL-T-2` · A node is declared.

Applies within `SCP-T-5`

Each row MUST provide a unique stable case-sensitive `code`, `type` of `document`, `section` or `entry`, exact `parent` and visible `title`. Use `type` in place of `kind`. Sections require a semantic `role` independent of code and title. Entry roles come from their selected definition. Additional declared attributes MAY supplement but never override core fields. Node category, actor type and status category have separate meanings.

<!-- dreamdata:end
code: MDL-T-2
-->

<!-- dreamdata:begin
code: MDL-T-3
-->

### Parent tree

`MDL-T-3` · Declarations establish placement.

Applies within `SCP-T-5`

There MUST be exactly one document root with `parent: null`. Every other node has one declared immediate parent. The parent chain determines depth and placement. Rows MUST follow depth-first order with parents before descendants. Reject missing parents, cycles and duplicate codes even under different parents. Nodes sharing a parent are siblings.

<!-- dreamdata:end
code: MDL-T-3
-->

<!-- dreamdata:begin
code: MDL-T-4
-->

### Logical context

`MDL-T-4` · An entry is classified logically.

Applies within `SCP-T-5`

Its explicit `context` string MUST select an exact case-sensitive key in `contexts` identifying where it belongs logically. Entries sharing it form one logical group. A context MAY span sections and group different entry types. One section MAY contain several contexts.

<!-- dreamdata:end
code: MDL-T-4
-->

<!-- dreamdata:begin
code: MDL-T-5
-->

### Entry type

`MDL-T-5` · An entry’s meaning is determined.

Applies within `SCP-T-5`

The node MUST have `type: entry`. Its explicit `entry` string MUST select an exact case-sensitive key in `entries` identifying what it is. The selected definition supplies its meaning and role. The same type MAY occur in multiple contexts. Context and type are independent. Neither determines the other. Section title, role, position and parent MUST NOT supply or override either field.

<!-- dreamdata:end
code: MDL-T-5
-->

<!-- dreamdata:begin
code: MDL-T-6
-->

### Component names

`MDL-T-6` · A context or entry symbol is defined.

Applies within `SCP-T-5`

Each name MUST fully match `[A-Z][A-Za-z0-9]*`. Start with an uppercase ASCII letter, then use only ASCII letters or digits. Use capitalized word starts or digits for multiword boundaries. Forbid underscores, whitespace, punctuation and special symbols within names. Both meanings MUST be local and add information beyond the archive classification.

<!-- dreamdata:end
code: MDL-T-6
-->

<!-- dreamdata:begin
code: MDL-T-7
-->

### Entry identity

`MDL-T-7` · An entry number and code are assigned.

Applies within `SCP-T-5`

Each `(context, entry)` pair MUST have an independent file-wide numbering scope. The explicit `number` is a positive integer independent of position. Sections never restart it. Different pairs MAY share a number. The code MUST equal `context + "-" + entry + "-" + decimal(number)` with canonical decimal notation and exactly two structural hyphens. Parent plays no part. Reject missing fields, strings for numbers, invalid names, unknown definitions, noncanonical encodings and mismatches without repair, swapping or normalization.

**Rationale** Capitals aid reading. The separators and explicit fields make each component directly checkable.

<!-- dreamdata:end
code: MDL-T-7
-->

<!-- dreamdata:begin
code: MDL-T-8
-->

### Stable successors

`MDL-T-8` · A permitted successor moves, renames or removes material.

Applies within `SCP-T-5`

It MUST preserve stable codes within the document or companion identity, including contextual codes across actual-document revisions. Move an unchanged entry without changing its context, symbol, number or code. Update parent, declaration order and body span together. Keep section titles and spans synchronized on rename. Retire removed codes without renumbering survivors.

<!-- dreamdata:end
code: MDL-T-8
-->

<!-- dreamdata:begin
code: MDL-T-9
-->

### Explicit associations

`MDL-T-9` · A reader relates an example to a term.

Applies within `SCP-T-5`

Readers and tools MUST NOT infer the illustrated term from context, parent, matching numbers or proximity alone. Resolve recorded links under the reference rules. Any requirement to record such a link is type-specific.

<!-- dreamdata:end
code: MDL-T-9
-->

<!-- dreamdata:end
code: SEC-10
-->

<!-- dreamdata:begin
code: SEC-11
-->

## Visible body and rendering

<!-- dreamdata:begin
code: BDY-T-1
-->

### Spans and titles

`BDY-T-1` · A declared node appears in the body.

Applies within `SCP-T-5`

It MUST occur exactly once between `dreamdata:begin` and `dreamdata:end` mappings carrying only the same `code`. Its first visible block MUST be its declared title. The root encloses all visible content. Body order and nesting MUST reproduce the table. Reject undeclared uses, unmarked structural headings or coded entries, extra marker fields, crossing, mismatches and unclosed spans. Ordinary prose, lists and code within a node remain content.

<!-- dreamdata:end
code: BDY-T-1
-->

<!-- dreamdata:begin
code: BDY-T-2
-->

### Heading depth

`BDY-T-2` · A title is rendered.

Applies within `SCP-T-5`

The root MUST use H1 and the next five levels H2 through H6. At greater depths use ordinary bold title paragraphs inside the declared spans. Parent links determine actual depth without a fixed limit. Seven or more hashes create no further heading level. See [CommonMark ATX headings](https://spec.commonmark.org/current/#atx-headings).

<!-- dreamdata:end
code: BDY-T-2
-->

<!-- dreamdata:begin
code: BDY-T-3
-->

### Normative language

`BDY-T-3` · A writer states obligations, recommendations or permissions.

Applies within `SCP-T-5`

Readers and tools MUST interpret `MUST` as a requirement, `MUST NOT` as a prohibition, `SHOULD` as a recommendation allowing a justified exception and `MAY` as a permission. Strength does not encode priority. Typography never makes text binding. Distinguish rationale and examples from normative text.

<!-- dreamdata:end
code: BDY-T-3
-->

<!-- dreamdata:begin
code: BDY-T-4
-->

### Readable source and views

`BDY-T-4` · A document is written or displayed.

Applies within `SCP-T-5`

Ordinary Markdown MUST remain readable with clear titles and visible statements consistent with metadata. Keep structure in declarations, references in markers and human-facing text normally in the body. DreamData can expose archive identity, histories and derived states, declarations and optional annotations. Render roles consistently while leaving section choices and type-specific obligations to the governing profile.

<!-- dreamdata:end
code: BDY-T-4
-->

<!-- dreamdata:begin
code: BDY-T-5
-->

### Comment anchors

`BDY-T-5` · A comment addresses a passage.

Applies within `SCP-T-5`

It MUST identify the stable declared code and quote the relevant text. External references must resolve within their target version.

<!-- dreamdata:end
code: BDY-T-5
-->

<!-- dreamdata:end
code: SEC-11
-->

<!-- dreamdata:begin
code: SEC-12
-->

## Compatibility and changes

Schema `1.0.0` establishes the universal document structure, classification, metadata, status histories, declarations and reference rules.

The logical and structural model applies to entry nodes of every document type. Context, entry type and structural placement are independent. Their explicit interpretation introduces no additional field, directive or code form and changes no status semantics.

Existing identities and historical references remain intact. No migration follows from this clarification alone. The type-specific authority remains `DD-H-1-R-1`.

<!-- dreamdata:end
code: SEC-12
-->

<!-- dreamdata:begin
code: SEC-13
-->

## Conformance

- `CLS-T-1` · Five ordered components resolve to one family, series and number with matching expansions.
- `CLS-T-2` · Every defined symbol retains its meaning and every extension has an explicit meaning.
- `CLS-T-3` · Actual documents, reviews and proposed fixes use the corresponding series.
- `CLS-T-4` · Only a DreamData release supplies a new H identity. Ordinary reading and valid references remain available.
- `CLS-T-5` · Counters are independent, zero has a special use, retired identities remain unavailable and numbering implies no release.
- `CLS-T-6` · The filename matches the archive byte for byte before the required suffix. A suffix alone never establishes validity.
- `SRC-T-1` · There is one ordered sequence with no missing, duplicate or displaced region.
- `SRC-T-2` · Only eligible top-level comments affect structure. Literal and ordinary content has no directive effect.
- `SRC-T-3` · Raw delimiters, column, line boundaries and separation are valid before payload processing.
- `SRC-T-4` · No literal angle bracket occurs in payload data and the decoded string retains both characters where intended.
- `SRC-T-5` · Every mapping parses unambiguously with valid types and every boundary is empty.
- `SRC-T-6` · Rendering hides structural comments. Source survives processing, diagnostics expose damage and unsupported input causes no silent semantic change.
- `ARC-T-1` · The nine keys and all nested fields have the required meanings, types and values with no extension or omission.
- `ARC-T-2` · All five components agree with the typed expansion and the counters retain their respective scopes.
- `CAT-T-1` · A file without annotations needs no catalog. An annotated file has exactly one well-formed catalog in its designated position.
- `CAT-T-2` · Core regions remain authoritative, invalid archive data still fails and permitted unknown data survives.
- `LNK-T-1` · Each relationship pins a version and each fragment resolves there. Logical addresses, floating targets and sequence numbers cannot substitute.
- `LNK-T-2` · Every record has two keys, a valid outgoing verb for its region and one fixed target per responsibility.
- `LNK-T-3` · Each archive verb expresses its defined content fact. Adoption, outcome and status are distinguishable.
- `LNK-T-4` · Every event target serves that event alone and promotion occurs only in the permitted direction and region.
- `LNK-T-5` · Historical records retain their interpretation, current records require current names and agents receive the change.
- `LOC-T-1` · Local records and companions remain local unless deliberately transferred for handoff and survive absent separate deletion authority.
- `LOC-T-2` · A reader with no local source can understand and use all adopted material.
- `LOC-T-3` · Every region is free of actual non-L to L dependencies and literal examples remain distinguishable from links.
- `LOC-T-4` · The recipient stands alone, the original version remains available and any promotion link belongs to a genuine L event.
- `STS-T-1` · All six boundaries occur exactly once in order, enclosing two nonempty histories with no foreign material.
- `STS-T-2` · Both initial events exist and each current value is reproducible solely from its own valid history.
- `STS-T-3` · All six fields validate, missing targets use null, and neither category nor obsolete correction data appears in the event.
- `STS-T-4` · The four fields identify the actor consistently and truthfully, including explicit session availability, without conferring authority.
- `STS-T-5` · The exact state agrees with the decision and distinguishes cancellation before decision from rescission after approval.
- `STS-T-6` · The state matches the work, starts and resumptions have grounds, and replacement remains a content relationship.
- `STS-T-7` · Each step is separately evidenced and permitted, including every intermediate step and any resumption.
- `CHG-T-1` · Changed content has a distinct identity and fresh histories. All originals survive and only actual replacements form a supersession chain.
- `CHG-T-2` · No user operation changes any released H byte or generates a successor. Changed H content belongs to a new release and identity.
- `CHG-T-3` · A single new event at one tail accounts for the entire change and leaves previously recorded information intact.
- `CHG-T-4` · The system rejects every batch and competing append, regardless of the histories selected.
- `CHG-T-5` · Removing exactly the valid insertion recovers the previous bytes. Every rejected attempt leaves the saved file identical.
- `CHG-T-6` · The digest covers exactly the two outside byte ranges, survives valid appends and never replaces boundary checks or occupies the archive.
- `CHG-T-7` · The correction has the next free number, exact origin and independent initial events. No saved attribution changes.
- `CHG-T-8` · Migration changes no archived bytes or historical targets and respects creation restrictions.
- `MDL-T-1` · Every structural use has a preceding explicit row, and definitions alone never create nodes.
- `MDL-T-2` · Every row supplies its core fields and its role resolves from the proper source without an override.
- `MDL-T-3` · One acyclic rooted tree reproduces the complete row order and gives each non-root one immediate parent.
- `MDL-T-4` · Logical membership resolves solely through the declared context and survives a change of placement.
- `MDL-T-5` · Both dictionary lookups succeed independently. Missing or unknown selections fail despite apparent structural clues.
- `MDL-T-6` · Each symbol satisfies the full grammar and conveys a distinct local meaning.
- `MDL-T-7` · Every code reconstructs exactly from typed fields, is unique across parents and stays independent of body order.
- `MDL-T-8` · Surviving identities match the predecessor, removed codes remain retired and the successor’s table and spans agree.
- `MDL-T-9` · Only a supported reference establishes a particular association. Grouping and sibling status alone do not.
- `BDY-T-1` · Every declaration maps to one matching title and span in depth-first order and every structural use resolves back to its declaration.
- `BDY-T-2` · Each title uses the presentation prescribed by its ancestry, including nodes below H6.
- `BDY-T-3` · Readers can determine strength and justified departures from words alone and can decline permissions.
- `BDY-T-4` · Ordinary rendering exposes the readable hierarchy and content. The structured view recovers the same titles, roles and metadata without inventing content.
- `BDY-T-5` · The code resolves and the quoted passage can be located in its intended span.

<!-- dreamdata:end
code: SEC-13
-->

<!-- dreamdata:begin
code: SEC-14
-->

## Appendix

<!-- dreamdata:begin
code: CLS-E-1
-->

### Families, series and filenames

`CLS-E-1` · Illustrates `CLS-T-1`

`DD-S-1` is DreamData specification family 1. `DD-S-1-R-3` expands to DreamData, Specification 1, Revision 3. Its review and amendment use separate counters. The general Hypothesis `DD-H-0-R-1` uses family 0 and revision 1. Reading this release identity creates no Hypothesis.

- Actual specification revision — `DD-S-1-R-3.ddoc.md`
- Review companion — `DD-S-1-C-2.ddoc.md`
- Amendment companion — `DD-S-1-A-1.ddoc.md`
- Temporary environment handoff report — `DD-L-1-R-1.ddoc.md`

<!-- dreamdata:end
code: CLS-E-1
-->

<!-- dreamdata:begin
code: CHG-E-1
-->

### Which identity changes

`CHG-E-1` · Illustrates `CHG-T-1`

An eligible status append retains `DD-N-1-R-1`. Edited `DD-S-1-R-3` can become `DD-S-1-R-4`. Revised `DD-S-1-C-2` can become `DD-S-1-C-3` and revised `DD-S-1-A-1` can become `DD-S-1-A-2`, each recording `supersedes` for an actual replacement. Editing `DD-L-1-R-1` produces a new local file and code. Any change to released H material requires another release.

<!-- dreamdata:end
code: CHG-E-1
-->

<!-- dreamdata:begin
code: MDL-E-1
-->

### Local names and symbols

`MDL-E-1` · Illustrates `MDL-T-6`

In `DD-S-1-R-3`, `Parser-INV-1` identifies an invariant of parser behavior. `Spec` would repeat the classification. The same test applies to the symbol and its meaning. `Index-F-1` can identify a failure during indexing and `Sync-DEC-1` a synchronization decision. In a multi-reviewer file, `Codex` can identify the reviewer and `F` can mean Finding. `CodexDesign-F-1` and `Codex2Program-F-1` demonstrate word boundaries. Each file defines its own symbols and declares each entry.

<!-- dreamdata:end
code: MDL-E-1
-->

<!-- dreamdata:begin
code: MDL-E-2
-->

### One context across sections

`MDL-E-2` · Illustrates `MDL-T-7`

In this independent illustration, `PUR` means Purpose, `SCP` means Scope, `T` means Term and `E` means Example. Every row has `type: entry`. Each parent is a separately declared section. Selected fields appear in body order.

```text
Code     Context  Entry  Number  Parent
PUR-T-1  PUR      T      1       SEC-1
PUR-T-2  PUR      T      2       SEC-2
PUR-E-1  PUR      E      1       SEC-3
SCP-E-1  SCP      E      1       SEC-3
```

The first three share Purpose across three sections. The last two are sibling examples in different contexts. The Purpose terms use 1 and 2. The first Purpose example has its own 1.

`T-PUR-1` fails even though it has three parts. Here `T` is only an entry symbol and `PUR` only a context. Swapping them is invalid.

A second `PUR-T-1` under `SEC-2` duplicates the first. Moving the original there in a permitted successor leaves one declaration with its original identity.

<!-- dreamdata:end
code: MDL-E-2
-->

<!-- dreamdata:begin
code: MDL-E-3
-->

### An explicit target

`MDL-E-3` · Illustrates `MDL-T-9`

Suppose the preceding illustration’s `PUR-T-2` defines traceability. Its `PUR-E-1` could read as follows.

> This example illustrates PUR-T-2. A reviewer follows the evidence reference in an approval event to the exact report used for that decision.

Pairing the example with `PUR-T-1` merely because both end in `-1` would misrepresent it. `T` means Term only through its declaration.

<!-- dreamdata:end
code: MDL-E-3
-->

<!-- dreamdata:begin
code: LNK-E-1
-->

### Logical and exact references

`LNK-E-1` · Illustrates `LNK-T-1`

`DD-S-1#Parser-INV-1` tracks an invariant across revisions. In the Notes listing below, `DD-N-1-R-1#SEC-2` selects the Status histories section and `DD-N-1-R-1#Codex-F-1` selects the finding. The status sequence numbers are local ordering values. They cannot serve as fragments. A floating target such as `latest` cannot identify an exact version.

<!-- dreamdata:end
code: LNK-E-1
-->

<!-- dreamdata:begin
code: SRC-E-1
-->

### Escaped comment terminator

`SRC-E-1` · Illustrates `SRC-T-4`

This catalog fragment decodes `example_text` to a string containing the literal terminator without closing the comment prematurely.

```markdown
<!-- dreamdata:additional
annotations:
  example_text: "Literal terminator: --\u003E"
-->
```

<!-- dreamdata:end
code: SRC-E-1
-->

<!-- dreamdata:begin
code: SRC-E-2
-->

### Complete Notes snapshot

`SRC-E-2` · Illustrates `SRC-T-1`

The following single listing joins the archive, status, declarations, additional catalog and body of `DD-N-1-R-1.ddoc.md` in order with a blank line between regions. All identities, actors, decisions, actions and times in these cases are illustrative. Assume `DD-E-1-R-1` exists. This Notes profile permits `unreviewed → pending → approved` and `drafted → active → paused → active` as separate steps.

```markdown
<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-N-1-R-1
meanings:
  Project: DreamData
  TopClass: Notes
  TopClassVersion: 1
  SecondClass: Revision
  SecondClassVersion: 1
title: Parser verification notes
purpose: Record an earlier parser finding for independent verification
owner: example-human-1
created_at: "2026-12-03T00:00:00Z"
related_files: []
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-03T00:00:00Z"
actor:
  type: agent
  id: example-agent-1
  name: Codex
  session_id: null
ground: "File created. No approval review has been requested."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-03T00:02:00Z"
actor:
  type: human
  id: example-human-1
  name: Example Owner
  session_id: null
ground: "The owner requested review of this Notes version."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2026-12-03T00:05:00Z"
actor:
  type: human
  id: example-human-1
  name: Example Owner
  session_id: null
ground: "The owner reviewed the test evidence and approved this Notes version."
related_files:
  - relation: cites
    archive: DD-E-1-R-1
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-03T00:00:00Z"
actor:
  type: agent
  id: example-agent-1
  name: Codex
  session_id: null
ground: "The finding is recorded. Independent verification has not started."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-03T00:06:00Z"
actor:
  type: agent
  id: example-agent-1
  name: Codex
  session_id: null
ground: "Independent verification began after the owner approved these notes."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: paused
changed_at: "2026-12-03T00:08:00Z"
actor:
  type: agent
  id: example-agent-1
  name: Codex
  session_id: null
ground: "Independent verification paused until the next work session."
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  Codex: "Findings from the Codex reviewer for this Notes file"
entries:
  F:
    meaning: "Finding"
    role: finding
nodes:
  - code: "DOC"
    type: "document"
    parent: null
    title: "Parser verification notes"
  - code: "SEC-1"
    type: "section"
    parent: "DOC"
    role: "check_group"
    title: "Checks"
  - code: "SEC-2"
    type: "section"
    parent: "SEC-1"
    role: "subject"
    title: "Status histories"
  - code: "SEC-3"
    type: "section"
    parent: "SEC-2"
    role: "validation_topic"
    title: "Append validation"
  - code: "Codex-F-1"
    type: "entry"
    context: "Codex"
    entry: "F"
    number: 1
    parent: "SEC-3"
    title: "A skipped approval state is rejected"
-->

<!-- dreamdata:additional
annotations:
  contributors:
    - example-human-1
  generating_tools:
    - Codex
  tags:
    - parser_validation
    - status_history
-->

<!-- dreamdata:begin
code: DOC
-->

# Parser verification notes

<!-- dreamdata:begin
code: SEC-1
-->

## Checks

<!-- dreamdata:begin
code: SEC-2
-->

### Status histories

<!-- dreamdata:begin
code: SEC-3
-->

#### Append validation

<!-- dreamdata:begin
code: Codex-F-1
-->

##### A skipped approval state is rejected

On a test fixture, the parser rejected a direct move from unreviewed
to approved when pending was required. The rejected request added
no event. Separate requests for pending and approved then succeeded.

<!-- dreamdata:end
code: Codex-F-1
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:end
code: DOC
-->
```

The owner requests and grants approval. Generation wrote event 1 in each history. Four serialized operations requested review, approved the notes, began verification and paused it. Approval 3 alone cites the evidence. The archive retains `[]` and untargeted events use `null`. Before resumption, Approval is `approved` at 3 and Progress is `paused` at 3.

DreamData exposes the identity, declarations and histories. Ordinary Markdown displays the headings and finding paragraph. Five depth-first rows declare the root, three sections with locally chosen roles and one finding. Its reviewer is `Codex`, its symbol is `F` and its number is integer 1. Each heading matches one span and declaration. The root title matches the archive. Contributor and tool annotations describe generation separately from individual event actors.

<!-- dreamdata:end
code: SRC-E-2
-->

<!-- dreamdata:begin
code: STS-E-1
-->

### Actor categories

`STS-E-1` · Illustrates `STS-T-4`

An owner or reviewer acting directly is `human`. Codex or Claude acting through an identifiable execution context is `agent`. DreamData or a scheduler acting as a non-agent service is `system`.

<!-- dreamdata:end
code: STS-E-1
-->

<!-- dreamdata:begin
code: LNK-E-2
-->

### Revised comments

`LNK-E-2` · Illustrates `LNK-T-3`

Assume `DD-S-1-C-2` reviews `DD-S-1-R-3` and 3 is the next free comments number. Revised content creates `DD-S-1-C-3` with Approval 1 `unreviewed` and Progress 1 `drafted`. Its complete archive names the predecessor, specification and exact Notes finding.

```markdown
<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-C-3
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Comments
  SecondClassVersion: 3
title: Revised review example
purpose: Demonstrate a revised comments file
owner: example-human-1
created_at: "2026-12-03T00:20:00Z"
related_files:
  - relation: supersedes
    archive: DD-S-1-C-2
  - relation: reviews
    archive: DD-S-1-R-3
  - relation: references
    archive: "DD-N-1-R-1#Codex-F-1"
-->
```

<!-- dreamdata:end
code: LNK-E-2
-->

<!-- dreamdata:begin
code: CHG-E-2
-->

### Resume independent verification

`CHG-E-2` · Illustrates `CHG-T-3`

Insert only this event with the normal blank-line separator immediately before `dreamdata:progress:end` in the Notes snapshot. Progress advances from `paused` at 3 to `active` at 4. Approval stays `approved` at 3.

```markdown
<!-- dreamdata:status
sequence: 4
state: active
changed_at: "2026-12-03T00:10:00Z"
actor:
  type: agent
  id: example-agent-1
  name: Codex
  session_id: null
ground: "The next work session began and independent verification resumed."
related_files: null
-->
```

<!-- dreamdata:end
code: CHG-E-2
-->

<!-- dreamdata:begin
code: CHG-E-3
-->

### Correct a historical attribution

`CHG-E-3` · Illustrates `CHG-T-7`

In a separate case, a human discovers an incorrect earlier actor attribution in `DD-S-1-C-3`. The event is permanent. With 4 free next, the correction records its account in its own body, derives from the exact original and retains the review and finding targets. Its archive and initial status region follow.

```markdown
<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-C-4
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Comments
  SecondClassVersion: 4
title: Corrected parser review
purpose: Document the verified attribution of the earlier review action
owner: example-human-1
created_at: "2026-12-03T00:30:00Z"
related_files:
  - relation: derives
    archive: DD-S-1-C-3
  - relation: reviews
    archive: DD-S-1-R-3
  - relation: references
    archive: "DD-N-1-R-1#Codex-F-1"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-03T00:30:00Z"
actor:
  type: human
  id: example-human-1
  name: Example Owner
  session_id: null
ground: "The owner created the correction file. Its review has not begun."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-03T00:30:00Z"
actor:
  type: human
  id: example-human-1
  name: Example Owner
  session_id: null
ground: "The file exists. Work on its verification has not started."
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->
```

The new histories cover only the correction file. The original bytes and both histories survive.

<!-- dreamdata:end
code: CHG-E-3
-->

<!-- dreamdata:begin
code: CHG-E-4
-->

### Rejected operations

`CHG-E-4` · Illustrates `CHG-T-5`

Immediately after Notes generation, a jump directly from `unreviewed` to `approved` fails because `pending` is required. Sending both events together also fails. Two simultaneous appends conflict even across histories. Applying the resumption event to a released H file fails as well. Each rejection leaves the saved source intact.

<!-- dreamdata:end
code: CHG-E-4
-->

<!-- dreamdata:end
code: SEC-14
-->

<!-- dreamdata:end
code: DOC
-->