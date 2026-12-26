<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-H-1-R-1
meanings:
  Project: DreamData
  TopClass: Hypothesis
  TopClassVersion: 1
  SecondClass: Revision
  SecondClassVersion: 1
title: "Document templates and obligations"
purpose: "Define required content, traceability, approval and completion for DreamData revisions, comments and amendments."
owner: "Albus Xiao"
created_at: "2026-12-26T21:41:43Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-26T21:41:43Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: null
ground: "Albus Xiao approved the governance text for experimental use in DreamData 0.1.0-alpha while detailed review continues. No approval review has been requested for this generated source."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-26T22:27:30Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The owner requests approval of this exact initialized revision for experimental adoption in DreamData 0.1.0-alpha. The requested decision concerns the document templates, content obligations, relationship requirements, lifecycle transitions, companion workflows and conformance criteria. Detailed verification remains an independent undertaking."
related_files:
  - relation: references
    archive: DD-H-0-R-1
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2026-12-26T22:32:05Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The owner explicitly approves this exact revision for experimental adoption as part of DreamData 0.1.0-alpha. The owner acknowledges that detailed review and verification of the complete governance content remain incomplete. The revision may serve as an experimental governance baseline for downstream projects and practical evaluation. This approval does not establish completed verification, stable release eligibility or qualification for DreamData 1.0.0. Subsequent findings and necessary corrections shall be addressed through the applicable governance and release procedures while preserving this released revision."
related_files:
  - relation: references
    archive: DD-H-0-R-1
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-26T21:41:43Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: null
ground: "The formal source has been generated. Verification of this version remains outstanding."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-26T22:29:25Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Verification of this initialized revision is underway. Structural consistency, declaration integrity, governing-term coverage and compatibility with DD-H-0-R-1 are being examined. Detailed review of the complete document profiles, lifecycle obligations, companion workflows and their practical application remains outstanding. Experimental adoption may proceed under the separately recorded owner decision."
related_files:
  - relation: references
    archive: DD-H-0-R-1
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  PUR: "Needs and intended outcomes"
  SCP: "Boundaries and authority"
  PRF: "Selection and application of templates"
  LNK: "Outgoing relationships and coverage"
  STS: "Decision and work histories"
  HYP: "Release-supplied governing terms"
  SPE: "Required behavior"
  IMP: "Planned changes"
  DES: "Design decisions"
  TST: "Executable cases"
  VER: "Observed results"
  OPS: "Operating procedure"
  GOV: "Project mandate"
  PRM: "Reusable instructions"
  NTS: "Prose and coded notes"
  EVD: "Captured material"
  LOC: "Local work and handoff"
  REV: "Independent assessment"
  AMD: "Proposed operations"
  ADP: "Review decisions and amendment adoption"
  VAL: "Validation, reporting and historical meaning"
entries:
  T: {meaning: Term, role: term}
  E: {meaning: Example, role: example}
nodes:
  - {code: DOC, type: document, parent: null, title: "Document templates and obligations"}
  - {code: SEC-1, type: section, parent: DOC, role: purpose, title: "Purpose"}
  - {code: PUR-T-1, type: entry, parent: SEC-1, context: PUR, entry: T, number: 1, title: "Choose the correct template"}
  - {code: PUR-T-2, type: entry, parent: SEC-1, context: PUR, entry: T, number: 2, title: "Trace decisions"}
  - {code: PUR-T-3, type: entry, parent: SEC-1, context: PUR, entry: T, number: 3, title: "Judge completion"}
  - {code: SEC-2, type: section, parent: DOC, role: scope, title: "Scope"}
  - {code: SCP-T-1, type: entry, parent: SEC-2, context: SCP, entry: T, number: 1, title: "Content"}
  - {code: SCP-T-2, type: entry, parent: SEC-2, context: SCP, entry: T, number: 2, title: "Relationships"}
  - {code: SCP-T-3, type: entry, parent: SEC-2, context: SCP, entry: T, number: 3, title: "Lifecycle"}
  - {code: SCP-T-4, type: entry, parent: SEC-2, context: SCP, entry: T, number: 4, title: "Conformance checks"}
  - {code: SCP-T-5, type: entry, parent: SEC-2, context: SCP, entry: T, number: 5, title: "Universal rules"}
  - {code: SCP-T-6, type: entry, parent: SEC-2, context: SCP, entry: T, number: 6, title: "Downstream execution"}
  - {code: SEC-3, type: section, parent: DOC, role: rule_group, title: "Applying a profile"}
  - {code: PRF-T-1, type: entry, parent: SEC-3, context: PRF, entry: T, number: 1, title: "Profile selection"}
  - {code: PRF-T-2, type: entry, parent: SEC-3, context: PRF, entry: T, number: 2, title: "Template notation"}
  - {code: PRF-T-3, type: entry, parent: SEC-3, context: PRF, entry: T, number: 3, title: "Logical identity"}
  - {code: PRF-T-4, type: entry, parent: SEC-3, context: PRF, entry: T, number: 4, title: "Normative strength"}
  - {code: SEC-4, type: section, parent: DOC, role: rule_group, title: "Relationships and coverage"}
  - {code: LNK-T-1, type: entry, parent: SEC-4, context: LNK, entry: T, number: 1, title: "Outgoing claims"}
  - {code: LNK-T-2, type: entry, parent: SEC-4, context: LNK, entry: T, number: 2, title: "Coverage accounting"}
  - {code: LNK-T-3, type: entry, parent: SEC-4, context: LNK, entry: T, number: 3, title: "Locality"}
  - {code: SEC-5, type: section, parent: DOC, role: rule_group, title: "Approval and Progress"}
  - {code: STS-T-1, type: entry, parent: SEC-5, context: STS, entry: T, number: 1, title: "Independent histories"}
  - {code: STS-T-2, type: entry, parent: SEC-5, context: STS, entry: T, number: 2, title: "Approval transitions"}
  - {code: STS-T-3, type: entry, parent: SEC-5, context: STS, entry: T, number: 3, title: "Progress transitions"}
  - {code: STS-T-4, type: entry, parent: SEC-5, context: STS, entry: T, number: 4, title: "Event integrity"}
  - {code: SEC-6, type: section, parent: DOC, role: rule_group, title: "Hypothesis"}
  - {code: HYP-T-1, type: entry, parent: SEC-6, context: HYP, entry: T, number: 1, title: "Release authority"}
  - {code: HYP-T-2, type: entry, parent: SEC-6, context: HYP, entry: T, number: 2, title: "Minimum structure"}
  - {code: HYP-T-3, type: entry, parent: SEC-6, context: HYP, entry: T, number: 3, title: "Terms and examples"}
  - {code: HYP-T-4, type: entry, parent: SEC-6, context: HYP, entry: T, number: 4, title: "Visible references"}
  - {code: HYP-T-5, type: entry, parent: SEC-6, context: HYP, entry: T, number: 5, title: "Body format"}
  - {code: HYP-T-6, type: entry, parent: SEC-6, context: HYP, entry: T, number: 6, title: "Release eligibility"}
  - {code: SEC-7, type: section, parent: DOC, role: rule_group, title: "Specification"}
  - {code: SPE-T-1, type: entry, parent: SEC-7, context: SPE, entry: T, number: 1, title: "Required behavior"}
  - {code: SPE-T-2, type: entry, parent: SEC-7, context: SPE, entry: T, number: 2, title: "Requirement coverage"}
  - {code: SPE-T-3, type: entry, parent: SEC-7, context: SPE, entry: T, number: 3, title: "Approve a specification"}
  - {code: SPE-T-4, type: entry, parent: SEC-7, context: SPE, entry: T, number: 4, title: "Finish specification review"}
  - {code: SEC-8, type: section, parent: DOC, role: rule_group, title: "Implementation plan"}
  - {code: IMP-T-1, type: entry, parent: SEC-8, context: IMP, entry: T, number: 1, title: "Planned changes"}
  - {code: IMP-T-2, type: entry, parent: SEC-8, context: IMP, entry: T, number: 2, title: "Work coverage"}
  - {code: IMP-T-3, type: entry, parent: SEC-8, context: IMP, entry: T, number: 3, title: "Approve a plan"}
  - {code: IMP-T-4, type: entry, parent: SEC-8, context: IMP, entry: T, number: 4, title: "Finish implementation"}
  - {code: SEC-9, type: section, parent: DOC, role: rule_group, title: "Design document"}
  - {code: DES-T-1, type: entry, parent: SEC-9, context: DES, entry: T, number: 1, title: "Design decisions"}
  - {code: DES-T-2, type: entry, parent: SEC-9, context: DES, entry: T, number: 2, title: "Constraint coverage"}
  - {code: DES-T-3, type: entry, parent: SEC-9, context: DES, entry: T, number: 3, title: "Approve a design"}
  - {code: DES-T-4, type: entry, parent: SEC-9, context: DES, entry: T, number: 4, title: "Finish design assessment"}
  - {code: SEC-10, type: section, parent: DOC, role: rule_group, title: "Test plan"}
  - {code: TST-T-1, type: entry, parent: SEC-10, context: TST, entry: T, number: 1, title: "Executable cases"}
  - {code: TST-T-2, type: entry, parent: SEC-10, context: TST, entry: T, number: 2, title: "Test coverage"}
  - {code: TST-T-3, type: entry, parent: SEC-10, context: TST, entry: T, number: 3, title: "Approve a test plan"}
  - {code: TST-T-4, type: entry, parent: SEC-10, context: TST, entry: T, number: 4, title: "Finish test planning"}
  - {code: SEC-11, type: section, parent: DOC, role: rule_group, title: "Verification report"}
  - {code: VER-T-1, type: entry, parent: SEC-11, context: VER, entry: T, number: 1, title: "Observed results"}
  - {code: VER-T-2, type: entry, parent: SEC-11, context: VER, entry: T, number: 2, title: "Verdicts and evidence"}
  - {code: VER-T-3, type: entry, parent: SEC-11, context: VER, entry: T, number: 3, title: "Approve a report"}
  - {code: VER-T-4, type: entry, parent: SEC-11, context: VER, entry: T, number: 4, title: "Finish reporting"}
  - {code: SEC-12, type: section, parent: DOC, role: rule_group, title: "Operational guide"}
  - {code: OPS-T-1, type: entry, parent: SEC-12, context: OPS, entry: T, number: 1, title: "Operating procedure"}
  - {code: OPS-T-2, type: entry, parent: SEC-12, context: OPS, entry: T, number: 2, title: "Reachable outcomes"}
  - {code: OPS-T-3, type: entry, parent: SEC-12, context: OPS, entry: T, number: 3, title: "Approve a guide"}
  - {code: OPS-T-4, type: entry, parent: SEC-12, context: OPS, entry: T, number: 4, title: "Finish checking a guide"}
  - {code: SEC-13, type: section, parent: DOC, role: rule_group, title: "Governance document"}
  - {code: GOV-T-1, type: entry, parent: SEC-13, context: GOV, entry: T, number: 1, title: "Project mandate"}
  - {code: GOV-T-2, type: entry, parent: SEC-13, context: GOV, entry: T, number: 2, title: "Accountability"}
  - {code: GOV-T-3, type: entry, parent: SEC-13, context: GOV, entry: T, number: 3, title: "Approve governance"}
  - {code: GOV-T-4, type: entry, parent: SEC-13, context: GOV, entry: T, number: 4, title: "Finish governance review"}
  - {code: SEC-14, type: section, parent: DOC, role: rule_group, title: "Prompt document"}
  - {code: PRM-T-1, type: entry, parent: SEC-14, context: PRM, entry: T, number: 1, title: "Reusable instructions"}
  - {code: PRM-T-2, type: entry, parent: SEC-14, context: PRM, entry: T, number: 2, title: "Input and authority checks"}
  - {code: PRM-T-3, type: entry, parent: SEC-14, context: PRM, entry: T, number: 3, title: "Approve a prompt"}
  - {code: PRM-T-4, type: entry, parent: SEC-14, context: PRM, entry: T, number: 4, title: "Finish prompt validation"}
  - {code: SEC-15, type: section, parent: DOC, role: rule_group, title: "Notes"}
  - {code: NTS-T-1, type: entry, parent: SEC-15, context: NTS, entry: T, number: 1, title: "Prose and coded notes"}
  - {code: NTS-T-2, type: entry, parent: SEC-15, context: NTS, entry: T, number: 2, title: "Attribution and sources"}
  - {code: NTS-T-3, type: entry, parent: SEC-15, context: NTS, entry: T, number: 3, title: "Approve notes"}
  - {code: NTS-T-4, type: entry, parent: SEC-15, context: NTS, entry: T, number: 4, title: "Finish a note"}
  - {code: SEC-16, type: section, parent: DOC, role: rule_group, title: "Evidence record"}
  - {code: EVD-T-1, type: entry, parent: SEC-16, context: EVD, entry: T, number: 1, title: "Captured material"}
  - {code: EVD-T-2, type: entry, parent: SEC-16, context: EVD, entry: T, number: 2, title: "Provenance and retrieval"}
  - {code: EVD-T-3, type: entry, parent: SEC-16, context: EVD, entry: T, number: 3, title: "Approve evidence"}
  - {code: EVD-T-4, type: entry, parent: SEC-16, context: EVD, entry: T, number: 4, title: "Finish preservation"}
  - {code: SEC-17, type: section, parent: DOC, role: rule_group, title: "Local Only"}
  - {code: LOC-T-1, type: entry, parent: SEC-17, context: LOC, entry: T, number: 1, title: "Local work and handoff"}
  - {code: LOC-T-2, type: entry, parent: SEC-17, context: LOC, entry: T, number: 2, title: "Transfer and promotion"}
  - {code: LOC-T-3, type: entry, parent: SEC-17, context: LOC, entry: T, number: 3, title: "Approve local use"}
  - {code: LOC-T-4, type: entry, parent: SEC-17, context: LOC, entry: T, number: 4, title: "Finish local work"}
  - {code: SEC-18, type: section, parent: DOC, role: rule_group, title: "Comments"}
  - {code: REV-T-1, type: entry, parent: SEC-18, context: REV, entry: T, number: 1, title: "Independent assessment"}
  - {code: REV-T-2, type: entry, parent: SEC-18, context: REV, entry: T, number: 2, title: "Review coverage"}
  - {code: REV-T-3, type: entry, parent: SEC-18, context: REV, entry: T, number: 3, title: "Approve comments"}
  - {code: REV-T-4, type: entry, parent: SEC-18, context: REV, entry: T, number: 4, title: "Finish a review"}
  - {code: SEC-19, type: section, parent: DOC, role: rule_group, title: "Amendment"}
  - {code: AMD-T-1, type: entry, parent: SEC-19, context: AMD, entry: T, number: 1, title: "Proposed operations"}
  - {code: AMD-T-2, type: entry, parent: SEC-19, context: AMD, entry: T, number: 2, title: "Anchors and dependencies"}
  - {code: AMD-T-3, type: entry, parent: SEC-19, context: AMD, entry: T, number: 3, title: "Approve an amendment"}
  - {code: AMD-T-4, type: entry, parent: SEC-19, context: AMD, entry: T, number: 4, title: "Finish disposition"}
  - {code: SEC-20, type: section, parent: DOC, role: rule_group, title: "Review and adoption"}
  - {code: ADP-T-1, type: entry, parent: SEC-20, context: ADP, entry: T, number: 1, title: "Companion identity"}
  - {code: ADP-T-2, type: entry, parent: SEC-20, context: ADP, entry: T, number: 2, title: "Partial decisions"}
  - {code: ADP-T-3, type: entry, parent: SEC-20, context: ADP, entry: T, number: 3, title: "Receiving revisions"}
  - {code: ADP-T-4, type: entry, parent: SEC-20, context: ADP, entry: T, number: 4, title: "Subject checks"}
  - {code: SEC-21, type: section, parent: DOC, role: rule_group, title: "Validation and reporting"}
  - {code: VAL-T-1, type: entry, parent: SEC-21, context: VAL, entry: T, number: 1, title: "Validation order"}
  - {code: VAL-T-2, type: entry, parent: SEC-21, context: VAL, entry: T, number: 2, title: "Diagnostic record"}
  - {code: VAL-T-3, type: entry, parent: SEC-21, context: VAL, entry: T, number: 3, title: "Decision boundaries"}
  - {code: VAL-T-4, type: entry, parent: SEC-21, context: VAL, entry: T, number: 4, title: "Historical interpretation"}
  - {code: SEC-22, type: section, parent: DOC, role: compatibility, title: "Compatibility and changes"}
  - {code: SEC-23, type: section, parent: DOC, role: conformance, title: "Conformance"}
  - {code: SEC-24, type: section, parent: DOC, role: appendix, title: "Appendix"}
  - {code: HYP-E-1, type: entry, parent: SEC-24, context: HYP, entry: E, number: 1, title: "Protect the release record"}
  - {code: HYP-E-2, type: entry, parent: SEC-24, context: HYP, entry: E, number: 2, title: "Separate context from placement"}
  - {code: STS-E-1, type: entry, parent: SEC-24, context: STS, entry: E, number: 1, title: "Declare transitions explicitly"}
  - {code: SPE-E-1, type: entry, parent: SEC-24, context: SPE, entry: E, number: 1, title: "A row limit"}
  - {code: IMP-E-1, type: entry, parent: SEC-24, context: IMP, entry: E, number: 1, title: "Implement the limit"}
  - {code: DES-E-1, type: entry, parent: SEC-24, context: DES, entry: E, number: 1, title: "Prevent partial writes"}
  - {code: TST-E-1, type: entry, parent: SEC-24, context: TST, entry: E, number: 1, title: "Test both sides of the limit"}
  - {code: VER-E-1, type: entry, parent: SEC-24, context: VER, entry: E, number: 1, title: "Report a failed check"}
  - {code: OPS-E-1, type: entry, parent: SEC-24, context: OPS, entry: E, number: 1, title: "Stop before another batch"}
  - {code: GOV-E-1, type: entry, parent: SEC-24, context: GOV, entry: E, number: 1, title: "Decide a batch exception"}
  - {code: PRM-E-1, type: entry, parent: SEC-24, context: PRM, entry: E, number: 1, title: "Review a failed import"}
  - {code: NTS-E-1, type: entry, parent: SEC-24, context: NTS, entry: E, number: 1, title: "Capture a count mismatch"}
  - {code: EVD-E-1, type: entry, parent: SEC-24, context: EVD, entry: E, number: 1, title: "Preserve the snapshots"}
  - {code: LOC-E-1, type: entry, parent: SEC-24, context: LOC, entry: E, number: 1, title: "Resume in another environment"}
  - {code: REV-E-1, type: entry, parent: SEC-24, context: REV, entry: E, number: 1, title: "Find a weak comparison"}
  - {code: AMD-E-1, type: entry, parent: SEC-24, context: AMD, entry: E, number: 1, title: "Propose two changes"}
  - {code: ADP-E-1, type: entry, parent: SEC-24, context: ADP, entry: E, number: 1, title: "Adopt one change"}
  - {code: STS-E-2, type: entry, parent: SEC-24, context: STS, entry: E, number: 2, title: "Track two histories"}
  - {code: STS-E-3, type: entry, parent: SEC-24, context: STS, entry: E, number: 3, title: "Reject invalid operations"}
-->

<!-- dreamdata:additional
annotations:
  intended_release: "0.1.0-alpha"
  release_stage: "experimental"
  governance_decision: "The owner accepted the governance content for experimental adoption while detailed review remains incomplete."
  review_limitation: "Experimental adoption does not establish completed verification or stable release eligibility."
-->

<!-- dreamdata:begin
code: DOC
-->

# Document templates and obligations

Each DreamData document profile defines the content, relationships, decisions and evidence required to establish what the document says and whether its associated work is complete.

<!-- dreamdata:begin
code: SEC-1
-->

## Purpose

<!-- dreamdata:begin
code: PUR-T-1
-->

### Choose the correct template

`PUR-T-1` · Authors and readers need to determine what information belongs in each kind of DreamData document.

Each supported document class has a defined minimum structure, logical contexts, semantic entry types and visible content requirements.

<!-- dreamdata:end
code: PUR-T-1
-->

<!-- dreamdata:begin
code: PUR-T-2
-->

### Trace decisions

`PUR-T-2` · Reviewers need to follow obligations, findings, changes, decisions and evidence across documents and revisions.

Each independently tracked assertion has an identifiable location, and each required association can be resolved without reconstructing the conversation that produced it.

<!-- dreamdata:end
code: PUR-T-2
-->

<!-- dreamdata:begin
code: PUR-T-3
-->

### Judge completion

`PUR-T-3` · Approval, execution, verification, amendment adoption and release can occur independently.

Each profile provides decision criteria that allow readers and tools to establish the applicable state, the work actually performed and the limits of the resulting claims.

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

### Content

`SCP-T-1` · included · Profile selection, minimum sections, logical contexts, entry definitions, visible content, body templates and conditional requirements for actual documents and eligible companions.

Serves `PUR-T-1`, `PUR-T-2`

<!-- dreamdata:end
code: SCP-T-1
-->

<!-- dreamdata:begin
code: SCP-T-2
-->

### Relationships

`SCP-T-2` · included · Required archive relationships, local associations, coverage mappings, review targets, amendment anchors and evidence references.

Serves `PUR-T-2`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-2
-->

<!-- dreamdata:begin
code: SCP-T-3
-->

### Lifecycle

`SCP-T-3` · included · Permitted direct transitions, decision authority, approval criteria, completion criteria, review workflows and amendment disposition.

Serves `PUR-T-2`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-3
-->

<!-- dreamdata:begin
code: SCP-T-4
-->

### Conformance checks

`SCP-T-4` · included · Profile-specific validation, compatibility, preservation, diagnostic reporting and the interpretation of historical records.

Serves `PUR-T-1`, `PUR-T-2`, `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-4
-->

<!-- dreamdata:begin
code: SCP-T-5
-->

### Universal rules

`SCP-T-5` · delegated · Universal document syntax, classification, naming, metadata, status vocabulary, source preservation, declaration structure, identity, reference grammar and change restrictions.

Serves `PUR-T-1`, `PUR-T-2`, `PUR-T-3`

Delegated to `DD-H-0-R-1`

<!-- dreamdata:end
code: SCP-T-5
-->

<!-- dreamdata:begin
code: SCP-T-6
-->

### Downstream execution

`SCP-T-6` · excluded · Granting operational access, executing a project, determining a product release, authorizing an irreversible action or establishing implementation correctness solely through document conformance.

Serves `PUR-T-3`

<!-- dreamdata:end
code: SCP-T-6
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Applying a profile

<!-- dreamdata:begin
code: PRF-T-1
-->

### Profile selection

`PRF-T-1` · A DreamData file requires a content profile.

Applies within `SCP-T-1`

The reader MUST first apply `DD-H-0-R-1` in full, including its logical entry model.

Select the content profile using the validated archive classification.

| TopClass | R | C and A |
| --- | --- | --- |
| `H` | Hypothesis supplied by DreamData | No user creation or companion template |
| `S` | Specification | Eligible companions in the owning family |
| `I` | Implementation plan | Eligible companions in the owning family |
| `D` | Design document | Eligible companions in the owning family |
| `T` | Test plan | Eligible companions in the owning family |
| `V` | Verification report | Eligible companions in the owning family |
| `O` | Operational guide | Eligible companions in the owning family |
| `G` | Governance document | Eligible companions in the owning family |
| `P` | Prompt document | Eligible companions in the owning family |
| `N` | Notes | Eligible companions in the owning family |
| `E` | Evidence record | Eligible companions in the owning family |
| `L` | Local Only | Local Only companions |

For `R`, select the profile belonging to the top class.

For `C` or `A`, select the applicable companion profile and preserve the owning family's identity, authority, locality and target-specific obligations.

A companion has its own purpose and structure. It does not inherit the actual document's complete body outline.

A project's own governance documents MUST use `G`. The `H` classification remains reserved for DreamData.

A new class requires an explicit meaning and an applicable profile authority. An unknown profile MUST NOT silently receive the Notes profile or a positive determination of full conformance.

<!-- dreamdata:end
code: PRF-T-1
-->

<!-- dreamdata:begin
code: PRF-T-2
-->

### Template notation

`PRF-T-2` · A profile specifies its required structure and body format.

Applies within `SCP-T-1`

The file MUST contain the applicable minimum sections in the stated order.

Each required section occurs once unless its count permits repetition or its applicability is conditional. The document root and metadata regions remain outside the section count.

Additional declared sections and entries MAY refine the document when they preserve all required content, placement and meaning.

A root has node type `document`. A section has node type `section` and a declared role. Every semantic entry has node type `entry`.

The following notation applies throughout the profiles.

| Notation | Meaning |
| --- | --- |
| `1` | Exactly one |
| `1+` | One or more |
| `0+` | Zero or more |
| `0 or 1` | At most one |
| `<Title>` | The exact declared title |
| `<Summary>` | The central claim or objective of the file |
| `<Code>` | A declared local entry code |
| `<SymbolCode>` | A declared code selecting the indicated entry symbol |
| `<Target>` | The required exact external address or declared local target |
| `<Refs>` | An explicit list of target references |
| Other angle brackets | Content to be supplied by the author |
| Square brackets | Optional or conditional material |

A stated trigger makes the associated content mandatory when the trigger is true.

Replace placeholders and remove template notation when generating ordinary content. Preserve literal headings and labels wherever the applicable template requires them.

The body outlines specify visible Markdown. They omit declaration tables, paired markers and some blank lines for compactness. A generated source MUST restore all universal source requirements.

Each structural heading requires its own declaration and matching span. Adjust heading depth according to the parent tree. Use bold title paragraphs beyond H6.

Required entry fields describe visible content unless the profile explicitly identifies a machine-readable field.

No profile in this revision adds an archive field, status field or mandatory additional catalog.

<!-- dreamdata:end
code: PRF-T-2
-->

<!-- dreamdata:begin
code: PRF-T-3
-->

### Logical identity

`PRF-T-3` · A document declares or interprets a semantic entry.

Applies within `SCP-T-1`, `SCP-T-2`

The document MUST resolve logical membership, entry meaning and structural placement independently.

| Field | Responsibility |
| --- | --- |
| `type` | Node category |
| `context` | Logical membership |
| `entry` | Kind of statement and semantic role |
| `number` | Identity within the context and entry pair |
| `parent` | Immediate structural containment |

Declare each literal context required by the profile. Where a subject is described in words, declare a meaningful local key for each independently tracked subject.

Declare each entry symbol in `entries` with its meaning and exact semantic role. A conditional symbol requires a declaration when used.

Every individual entry requires a separate row in `nodes`.

The entry code MUST reconstruct exactly as `<Context>-<Entry>-<Number>` using the explicit components and canonical decimal notation.

Context keys and entry symbols MUST satisfy `[A-Z][A-Za-z0-9]*` and contribute meaning beyond the archive classification.

The numbering scope belongs to the context and entry pair across the entire file. A section boundary never restarts it.

A context MAY span several sections. A section MAY contain several contexts. An entry type MAY occur in several contexts.

Reject duplicate codes, missing components, undeclared keys, mismatched roles, invalid placement and inconsistent codes. Never reconstruct missing information by swapping fields or inferring meaning from physical placement.

Give each independently reviewable obligation, finding, action or decision its own entry. Keep subordinate detail inside the owning span when separate identity is unnecessary.

Preserve surviving logical identities when moving content in a permitted successor. Update parent, declaration order and body span together.

Retire removed codes. A change of logical subject or kind that changes a code component requires a distinct identity.

Use a version-pinned archive and node code for claims about exact content. A family address MAY support navigation across revisions.

A heading number, title, event sequence, matching number or adjacent entry cannot establish an association.

Comments addressing a passage MUST identify its exact version, declared code and quoted text.

<!-- dreamdata:end
code: PRF-T-3
-->

<!-- dreamdata:begin
code: PRF-T-4
-->

### Normative strength

`PRF-T-4` · A document states a requirement, recommendation or permission.

Applies within `SCP-T-1`, `SCP-T-4`

The document MUST use the normative vocabulary established by `DD-H-0-R-1`.

| Keyword | Meaning |
| --- | --- |
| `MUST` | Binding requirement |
| `MUST NOT` | Prohibition |
| `SHOULD` | Recommendation permitting a justified departure |
| `MAY` | Permission |

A recommendation MUST identify the basis for a justified departure. An actual departure requires an applicable justification.

Declining a permission remains valid.

Rationale, examples, summaries and guidance MUST NOT introduce an otherwise unstated obligation.

Normative strength does not determine priority.

<!-- dreamdata:end
code: PRF-T-4
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Relationships and coverage

<!-- dreamdata:begin
code: LNK-T-1
-->

### Outgoing claims

`LNK-T-1` · A document makes a claim requiring an external relationship.

Applies within `SCP-T-2`

The document MUST record each required outgoing relationship in its archive at generation.

Each relationship has exactly two keys, `relation` and `archive`. The case-sensitive verb identifies the responsibility. The archive value pins an exact target version and includes a declared fragment whenever the claim is narrower.

The source owns the assertion. Incoming views are derived.

| Relation | Required responsibility |
| --- | --- |
| `follows` | A distinct authority governs the content |
| `requires` | The target is an indispensable prerequisite |
| `references` | The target supplies information |
| `elaborates` | The source explains identified material in greater detail |
| `plans` | The source undertakes identified implementation obligations |
| `prescribes` | The source defines how to verify identified targets |
| `verifies` | The source records actual verification performed against the target |
| `cites` | The identified evidence supports an assertion |
| `reviews` | Comments assess an exact target |
| `proposes` | An amendment proposes changes against an exact baseline |
| `answers` | The source responds to an identified request, question or finding |
| `incorporates` | A receiving revision adopts identified amendment material |
| `supersedes` | The source actually replaces an earlier version in the same identity |
| `derives` | The source adopts material from an eligible origin or performs a necessary historical correction |

Record separate relationships for separate responsibilities.

A verification relationship does not imply a successful result. A planned or unperformed check cannot receive `verifies`.

A partial adoption requires change-level targets.

A local visible association adds no archive verb. A relationship arising only from a later event belongs to the applicable event catalog.

A governing relationship MUST NOT create a self-link or require modification of a historical source.

This Hypothesis follows `DD-H-0-R-1` for universal document structure and syntax. The delegation of profile obligations in that authority remains effective.

<!-- dreamdata:end
code: LNK-T-1
-->

<!-- dreamdata:begin
code: LNK-T-2
-->

### Coverage accounting

`LNK-T-2` · A document declares a set of obligations, targets or changes.

Applies within `SCP-T-2`, `SCP-T-4`

The document MUST enumerate the applicable items or identify an unambiguous complete selection.

For each item, identify the responsible entry or record its exclusion, deferral or gap.

Include the reason and deciding authority wherever required.

A whole-file relationship alone cannot establish entry-level coverage.

A gap, omitted check or deferred obligation MUST NOT count as successful coverage.

Preserve the distinction between proposed, assessed, implemented, verified and adopted material.

<!-- dreamdata:end
code: LNK-T-2
-->

<!-- dreamdata:begin
code: LNK-T-3
-->

### Locality

`LNK-T-3` · A relationship or content dependency involves Local Only material.

Applies within `SCP-T-2`

A non-L document MUST NOT depend on an L document through any direct or indirect reference.

Apply this restriction throughout the archive, status histories, declaration table, additional catalog and visible body.

Local documents MAY reference eligible local and non-local documents under the universal rules.

A permitted promotion MUST produce a self-contained, eligible non-L, non-H file. Include the adopted content and all context necessary for independent use.

Preserve the local source, its classification and its histories.

Only a genuine permitted status event in the local source MAY record `promotes` toward the receiving file.

A relationship alone grants no authority to update a history.

<!-- dreamdata:end
code: LNK-T-3
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Approval and Progress

<!-- dreamdata:begin
code: STS-T-1
-->

### Independent histories

`STS-T-1` · A document is generated, evaluated or advanced through its lifecycle.

Applies within `SCP-T-3`

The file MUST maintain independent Approval and Progress histories under `DD-H-0-R-1`.

Approval records a decision concerning the exact immutable version.

Progress records the work identified by that version's purpose and content.

Generation records Approval `unreviewed` and Progress `drafted`, each at sequence 1.

The direct transitions in `STS-T-2` and `STS-T-3` apply to all eligible non-H revisions, comments and amendments, including Local Only material.

The applicable profile supplies the additional approval and completion criteria.

The Hypothesis profile governs H separately.

An operation in one history MUST NOT write an event into the other.

A state vocabulary supplies meanings. Only an applicable transition rule supplies permission to move between states.

An explicit empty transition set permits no transitions for the operation concerned.

Where approval is required before an action, verify the approval at the time of that action. Revocation prevents further reliance on the revoked decision.

Record any resulting pause or block independently when it actually occurs.

Approval, completion, successful verification, implementation, amendment incorporation and product release remain distinct claims.

<!-- dreamdata:end
code: STS-T-1
-->

<!-- dreamdata:begin
code: STS-T-2
-->

### Approval transitions

`STS-T-2` · An eligible non-H document receives an Approval event.

Applies within `SCP-T-3`

The event MUST represent exactly one permitted direct transition.

| From | To | Required event and ground |
| --- | --- | --- |
| `unreviewed` | `pending` | An authorized requester submits this exact immutable version for a decision and identifies the review scope |
| `pending` | `approved` | The authorized decision maker explicitly accepts the exact version after the applicable approval checks |
| `pending` | `rejected` | The authorized decision maker explicitly refuses acceptance and identifies the grounds or unresolved defects |
| `pending` | `withdrawn` | The requester or authorized owner cancels the outstanding request before a decision |
| `approved` | `revoked` | The approving authority rescinds the earlier acceptance and explains why it no longer stands |
| `withdrawn` | `pending` | An authorized requester explicitly requests a new review of unchanged content and states the changed basis |
| `rejected` | `pending` | An authorized requester explicitly requests a new review of unchanged content and states the changed basis |
| `revoked` | `pending` | An authorized requester explicitly requests a new review of unchanged content and states the changed basis |

An authorized owner or delegate decides acceptance, refusal and revocation.

The actor record identifies who performed the actual action. An actor category, successful check or passage of time grants no decision authority.

All unlisted edges, repeated states and skipped intermediate states are invalid.

Content corrections require a new eligible version.

A favorable recommendation in comments does not alter the target's Approval.

Approval of an amendment concerns the proposed change set.

Approval of a verification report accepts its account of the results, including an accurately reported failure.

<!-- dreamdata:end
code: STS-T-2
-->

<!-- dreamdata:begin
code: STS-T-3
-->

### Progress transitions

`STS-T-3` · An eligible non-H document receives a Progress event.

Applies within `SCP-T-3`

The event MUST represent exactly one permitted direct transition.

| From | To | Required event and ground |
| --- | --- | --- |
| `drafted` | `active` | Work begins and applicable authorization prerequisites are satisfied |
| `active` | `paused` | Work is deliberately suspended with the reason and condition for resumption |
| `active` | `blocked` | An unmet prerequisite prevents continuation and the obstacle and clearance condition are identified |
| `paused` | `active` | Work actually resumes with the decision or evidence permitting resumption |
| `blocked` | `active` | Work actually resumes after the blocking condition is cleared |
| `active` | `finished` | The applicable completion criterion is satisfied and the outcome, remaining limits and supporting record are identified |
| `drafted` | `terminated` | The undertaking is cancelled before work begins |
| `active` | `terminated` | Active work is cancelled without completion |
| `paused` | `terminated` | Suspended work is cancelled without completion |
| `blocked` | `terminated` | Blocked work is cancelled without completion |

The responsible person, agent or service records transitions within its authority.

Termination MUST identify the disposition of outstanding work. Cancellation before the start of work requires no fictitious activity.

All unlisted transitions and repeated states are invalid.

`finished` and `terminated` have no outgoing transitions.

Remaining work following termination, or a new undertaking following completion, requires an eligible new file.

Completion alone grants no approval.

<!-- dreamdata:end
code: STS-T-3
-->

<!-- dreamdata:begin
code: STS-T-4
-->

### Event integrity

`STS-T-4` · A status event is generated, appended or validated.

Applies within `SCP-T-3`, `SCP-T-4`

The event MUST satisfy the universal event requirements.

Each event contains the six mandatory fields.

- `sequence`
- `state`
- `changed_at`
- `actor`
- `ground`
- `related_files`

Only the optional immutable-content digest permitted by `DD-H-0-R-1` may supplement those fields.

The actor record contains exactly `type`, `id`, `name` and `session_id`.

Preserve the actual actor, UTC time, decision basis and event relationships. Use explicit `null` when the session identifier is unavailable or inapplicable.

An event MAY use `references`, `requires`, `answers` or `cites` under the universal relationship rules.

Only an eligible promotion event in an L source MAY use `promotes`.

Use explicit `null` when an event has no relationship targets.

Each genuine transition MUST occur in a separate authorized operation. Insert one complete event at the selected history's tail with the next sequence.

Preserve previous events, both histories' existing bytes, all six boundary markers and every other region.

Reject stale, competing, concurrent, batched, corrective or misplaced updates.

Reject skipped transitions, backdating, copied histories and invented events.

A necessary historical correction requires a fresh eligible version, a `derives` relationship to the original and independently initialized histories.

The release restrictions governing H take precedence over ordinary append operations.

<!-- dreamdata:end
code: STS-T-4
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:begin
code: SEC-6
-->

## Hypothesis

<!-- dreamdata:begin
code: HYP-T-1
-->

### Release authority

`HYP-T-1` · A file has top class `H`, or an operation would produce or modify such a file.

Applies within `SCP-T-1`, `SCP-T-3`

Only a DreamData release MAY supply a Hypothesis.

The project is DreamData. This profile defines the actual-document series `R`.

Users MAY read and reference existing Hypotheses under the universal rules.

DreamData MUST reject user creation, revision, companion creation, copying into a new identity, import, promotion, migration, reclassification, editing and status append operations affecting H.

The user transition sets are explicitly empty.

| History | Permitted user transitions |
| --- | --- |
| Approval | None |
| Progress | None |

A DreamData release fixes the entire H file, including both histories.

Any subsequent change requires a new DreamData release and a fresh unused archive identity. Preserve the original source.

Where a distinct governing Hypothesis applies, record `follows` toward its exact archive identity.

Use `supersedes` only for an actual replacement and `derives` only for an eligible origin of adopted material.

No applicable user operation may produce an H companion under this revision.

<!-- dreamdata:end
code: HYP-T-1
-->

<!-- dreamdata:begin
code: HYP-T-2
-->

### Minimum structure

`HYP-T-2` · A DreamData release prepares an H revision.

Applies within `SCP-T-1`

The revision MUST contain the following sections in order.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Purpose | `purpose` | 1 | Separate terms for each purpose |
| Scope | `scope` | 1 | Separate terms for inclusions, exclusions and delegations |
| Subject group | `rule_group` | 1+ | Governing terms organized by subject |
| Compatibility and changes | `compatibility` | 0 or 1 | Historical meaning, affected identities and migration |
| Conformance | `conformance` | 1 | A general decision criterion for every governing term |
| Appendix | `appendix` | 0 or 1 | All examples, placed last |

Every subject group contains at least one governing term directly or through a nested subject group.

Compatibility and changes is required for a replacement or a change in interpretation, validity or migration. An editorial revision MAY state that meaning remains unchanged.

The Appendix is required when examples are present and omitted when there are none.

The minimum number of body sections is four. The root and metadata regions remain outside that count.

Declare the following logical contexts.

| Context | Minimum | Logical scope |
| --- | --- | --- |
| `PUR` | 1 | Purposes and material explaining them |
| `SCP` | 1 | Boundaries and material explaining them |
| Governed subject | 1+ | A meaningful local key for each distinct governed subject |

The minimum number of distinct contexts is three.

The Appendix draws on existing logical contexts. Its physical location does not require a separate example context.

<!-- dreamdata:end
code: HYP-T-2
-->

<!-- dreamdata:begin
code: HYP-T-3
-->

### Terms and examples

`HYP-T-3` · An H revision defines semantic content.

Applies within `SCP-T-1`

The revision MUST define and use the following entry types as applicable.

| Symbol | Meaning | Role | Required use |
| --- | --- | --- | --- |
| `T` | Term | `term` | One independently tracked purpose, boundary or governing rule |
| `E` | Example | `example` | One illustration in the Appendix |

Declare `T` before use. Declare `E` when examples are present.

The minimum content of an H revision with one governed subject is three term nodes.

| Term context | Minimum | Required content |
| --- | --- | --- |
| `PUR` | 1 | One need and its intended outcome |
| `SCP` | 1 | One boundary, its disposition and the purposes it serves |
| Each governed subject | 1 per subject | One independently reviewable rule, its trigger and its included scope |

Scope MUST contain at least one direct inclusion.

Each exclusion and delegation receives its own term. A delegation identifies its receiving authority by exact archive code.

Each governing term states its normative obligation, prohibition, recommendation or permission and any applicable exception.

A definition that determines validity receives its own governing term.

Every term and example requires an individual declaration and a matching visible span.

The concise archive purpose remains mandatory and cannot replace Purpose entries.

A governing term MUST remain sufficient to apply its rule without consulting an example.

All worked cases, filled formats, sample values and illustrative source fragments belong exclusively in the final Appendix. This placement restriction also applies to illustrations contained in tables, rationale and code fences.

<!-- dreamdata:end
code: HYP-T-3
-->

<!-- dreamdata:begin
code: HYP-T-4
-->

### Visible references

`HYP-T-4` · A term, example or conformance criterion refers to another entry in an H revision.

Applies within `SCP-T-1`, `SCP-T-2`

Every term and example MUST begin its first paragraph with its own code.

A scope term uses `Serves` to identify one or more declared purpose terms in `PUR`.

A delegated boundary additionally uses `Delegated to` followed by the exact archive code of the receiving authority.

A governing term uses `Applies within` to identify one or more included scope terms in `SCP`.

An exclusion or delegation cannot serve as an included boundary for a governing term.

An example uses `Illustrates` to identify its exact target term.

The example and its target MUST have the same logical context. Their structural parents and entry numbers may differ.

Several examples MAY illustrate one term.

Each conformance criterion begins with a reference to the governing term it checks.

Cover every governing term. A criterion is ordinary content and does not require a new node merely because it references a term.

Purpose terms, scope terms and examples do not count toward governing-rule coverage.

Reject absent references, unresolved targets, incorrect entry types, incompatible contexts and inferred associations.

<!-- dreamdata:end
code: HYP-T-4
-->

<!-- dreamdata:begin
code: HYP-T-5
-->

### Body format

`HYP-T-5` · An H revision is generated or reviewed.

Applies within `SCP-T-1`, `SCP-T-4`

The revision MUST follow the approved Hypothesis body format.

The following definitions apply to the template.

| Placeholder | Meaning |
| --- | --- |
| `<Context>` | The declared logical context |
| `<Entry>` | The declared entry type symbol |
| `<Number>` | The positive integer in canonical decimal form |
| `<EntryCode>` | Exactly `<Context>-<Entry>-<Number>` |
| `<TermCode>` | An entry code selecting `T` |
| `<PurposeCode>` | A term code in `PUR` |
| `<ScopeCode>` | A term code in `SCP` |
| `<RuleCode>` | A term code in a governed subject context |
| `<ExampleCode>` | An entry code selecting `E` in the illustrated term's context |
| `<PurposeRefs>` | One or more comma-separated purpose codes |
| `<ScopeRefs>` | One or more comma-separated included scope codes |
| `<Authority>` | The exact archive code of a governing document |
| `<Title>` | The visible title of the current node |
| `<Summary>` | A one-sentence summary of the document's central decision |
| `<Need>` | The problem behind one purpose |
| `<Outcome>` | The intended result |
| `<Disposition>` | `included`, `excluded` or `delegated` |
| `<Boundary>` | The subject or operation and its applicable condition |
| `<Trigger>` | The condition activating the rule |
| `<Statement>` | The normative statement governing the result |
| `<Exception>` | A permitted departure and its justification |
| `<Rationale>` | An informative explanation |
| `<Impact>` | Changed interpretation, affected codes, historical validity and permitted migration |
| `<Criterion>` | An observable result or review question with a decision standard |
| `<Illustration>` | Nonbinding material demonstrating the identified term |

Use the section order and conditions specified in `HYP-T-2`.

Repeat entry blocks as needed. Repeat subject groups by topic and adjust heading depth to the parent tree.

Define terms before use. Include the delegation line only for a delegated boundary.

Each Appendix block starts with its own example code and separately identifies the term it illustrates.

```markdown
# <Title>

<Summary>

## Purpose

### <Title>

`<PurposeCode>` · <Need>

<Outcome>

## Scope

### <Title>

`<ScopeCode>` · <Disposition> · <Boundary>

Serves `<PurposeRefs>`

[Delegated to `<Authority>`]

## <Title>

### <Title>

`<RuleCode>` · <Trigger>

Applies within `<ScopeRefs>`

<Statement>

[**Exception**   <Exception>]

[**Rationale**   <Rationale>]

## Compatibility and changes

<Impact>

## Conformance

- `<RuleCode>` · <Criterion>

## Appendix

### <Title>

`<ExampleCode>` · Illustrates `<TermCode>`

<Illustration>
```

Apply all universal source requirements when expanding the template into annotated Markdown.

Keep the archive title, root declaration and visible H1 identical.

Resolve the section roles, explicit entry components, parent tree and matching body spans independently.

A human review MUST confirm that every purpose has a distinct outcome, every boundary has a clear effect, each rule remains within its stated scope and each criterion provides a meaningful decision standard.

<!-- dreamdata:end
code: HYP-T-5
-->

<!-- dreamdata:begin
code: HYP-T-6
-->

### Release eligibility

`HYP-T-6` · A DreamData release evaluates whether an H revision qualifies to ship as governing authority.

Applies within `SCP-T-3`, `SCP-T-4`

The release MUST evaluate the applicable eligibility policy separately from approval of the Hypothesis template.

Approval of a template alone does not constitute a release decision.

The qualifying path considered for governing release consists of the following direct steps.

| History | From | To | Condition |
| --- | --- | --- | --- |
| Approval | `unreviewed` | `pending` | Review of the exact version is requested |
| Approval | `pending` | `approved` | The authorized DreamData owner explicitly accepts the exact text |
| Progress | `drafted` | `active` | Verification of the governance document begins |
| Progress | `active` | `finished` | Structural checks pass, rule coverage is complete and material conflicts are resolved |

The proposed full qualification condition requires both `approved` and `finished`.

Progress concerns verification of the governance document itself. Downstream implementation may remain outstanding.

Each recorded step MUST actually occur in a separate operation. A release cannot fill a missing step by skipping, batching, backdating or copying events.

The qualifying path describes the successful path only. It does not authorize user transitions on H.

The universal governance leaves final release states to the applicable release decision.

**Experimental adoption**

The owner has accepted the governance content of this revision for experimental adoption under the intended DreamData release `0.1.0-alpha`, with detailed review remaining incomplete.

The decision permits experimental reliance within its stated scope. It does not establish complete verification, an unrestricted stable release policy or the publication of a release.

The first stable release remains a separate qualification decision.

The schema version, archive identity and product release version remain independent.

<!-- dreamdata:end
code: HYP-T-6
-->

<!-- dreamdata:end
code: SEC-6
-->

<!-- dreamdata:begin
code: SEC-7
-->

## Specification

<!-- dreamdata:begin
code: SPE-T-1
-->

### Required behavior

`SPE-T-1` · An actual document has top class `S`.

Applies within `SCP-T-1`

The specification MUST define required behavior and the observations that decide compliance. It need not select an implementation.

The minimum sections are as follows.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Purpose | `purpose` | 1 | Needs and intended outcomes |
| Scope | `scope` | 1 | Covered subjects, exclusions and delegations |
| Requirements | `requirement_group` | 1+ | Obligations, constraints, interfaces and failure behavior |
| Acceptance | `acceptance` | 1 | Decision criteria for binding obligations |

Declare `PUR` for objectives, `SCP` for boundaries and one logical context per governed subject.

Each criterion retains the context of the requirement it checks.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Obj` | Objective | `objective` | 1+ | One need and its observable outcome |
| `Bnd` | Boundary | `boundary` | 1+ | Disposition, subject, objective references and receiving authority when delegated |
| `Req` | Requirement | `requirement` | 1+ | Trigger, normative strength, required outcome, included boundary and applicable exceptions |
| `Crit` | Criterion | `criterion` | 1+ | Local requirement target, observation and decisive rule |

At least one boundary MUST directly include a subject.

The visible structure follows this template.

```markdown
# <Title>

<Summary>

## Purpose

### <Objective title>

`<ObjCode>` · <Need> · <Outcome>

## Scope

### <Boundary title>

`<BndCode>` · <Disposition> · <Subject> · Serves <ObjRefs>

## <Requirements by subject>

### <Requirement title>

`<ReqCode>` · Within <IncludedBndRefs> · When <Trigger>

<Normative statement> [<Exception and justification>]

## Acceptance

### <Criterion title>

`<CritCode>` · Checks <ReqRefs> · <Observation> · <Decision>
```

<!-- dreamdata:end
code: SPE-T-1
-->

<!-- dreamdata:begin
code: SPE-T-2
-->

### Requirement coverage

`SPE-T-2` · A specification establishes its behavior and acceptance conditions.

Applies within `SCP-T-2`, `SCP-T-4`

Every objective MUST be served by an included boundary or an explicitly explained delegation.

Each binding requirement MUST have at least one criterion.

A criterion MUST decide behavior at applicable boundaries, including exact thresholds and tolerances.

Evaluate a recommendation against its stated exception policy. Declining a permission cannot independently cause failure.

Use `follows` for governing authority, `requires` for indispensable specifications and `references` for informational sources.

A successor adopting an amendment MUST record `incorporates` at the adopted granularity.

<!-- dreamdata:end
code: SPE-T-2
-->

<!-- dreamdata:begin
code: SPE-T-3
-->

### Approve a specification

`SPE-T-3` · An authorized decision maker considers approving a specification.

Applies within `SCP-T-3`

Approval MUST establish that covered behavior, exclusions, units, tolerances and the resolution of conflicting requirements are sufficiently precise for independent review.

An expression of intent without an observable decision standard cannot close a binding requirement.

<!-- dreamdata:end
code: SPE-T-3
-->

<!-- dreamdata:begin
code: SPE-T-4
-->

### Finish specification review

`SPE-T-4` · A specification is considered for Progress `finished`.

Applies within `SCP-T-3`

Every in-scope obligation MUST have applicable criteria, and every material ambiguity MUST have a recorded resolution.

Implementation and verification of the product remain separate undertakings.

<!-- dreamdata:end
code: SPE-T-4
-->

<!-- dreamdata:end
code: SEC-7
-->

<!-- dreamdata:begin
code: SEC-8
-->

## Implementation plan

<!-- dreamdata:begin
code: IMP-T-1
-->

### Planned changes

`IMP-T-1` · An actual document has top class `I`.

Applies within `SCP-T-1`

The plan MUST identify exact obligations, the changes intended to satisfy them and the evidence required for completion.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Baseline and coverage | `baseline` | 1 | Targets, selected scope and obligation accounting |
| Work | `work_group` | 1+ | Deliverables, ordering, ownership and dependencies |
| Verification | `verification` | 1 | Expected proof for work items and their targets |
| Recovery | `recovery` | 0 or 1 | Recoverability and applicable mitigation |

Recovery is required for persistent changes, service interruption or irreversible effects.

Declare a logical context for each changed component or workstream.

A work item and its check MAY share a context across sections. Cross-component dependencies require explicit codes.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Map` | Coverage | `coverage` | 1+ | Exact baseline obligation, disposition, reason and authorized exclusions |
| `Work` | Work item | `work_item` | 1+ | Actor or role, intended change, affected surfaces, dependencies and output |
| `Check` | Check | `check` | 1+ | Work targets, method, expected result and retained evidence |
| `Recover` | Recovery | `recovery` | 0+ | Affected work, stop condition, restoration or mitigation and verification |

```markdown
# <Title>

<Summary>

## Baseline and coverage

### <Obligation>

`<MapCode>` · <Target> · <Disposition> · <Basis>

## <Work group>

### <Change>

`<WorkCode>` · Covers <MapRefs> · <Owner> · <Dependencies>

<Change and deliverable>

## Verification

### <Check>

`<CheckCode>` · Checks <WorkRefs> · <Method> · <Expected proof>

[## Recovery

### <Recovery action>

`<RecoverCode>` · For <WorkRefs> · <Trigger> · <Restore and confirm>]
```

<!-- dreamdata:end
code: IMP-T-1
-->

<!-- dreamdata:begin
code: IMP-T-2
-->

### Work coverage

`IMP-T-2` · An implementation plan assigns work to a baseline.

Applies within `SCP-T-2`, `SCP-T-4`

The plan MUST contain at least one undertaking.

Reject unresolved work cycles, unexplained omissions and work without a check.

Identify gaps and deferrals explicitly. A reduction in approved scope requires the appropriate decision and a new eligible version whenever content changes.

Use `plans` for the exact obligations undertaken, `requires` for prerequisites and `follows` for governing decisions.

Map subsequent verification to exact work and baseline codes.

Capture deviations in a separate record or amendment.

Preserve planned expectations when actual execution produces an unfavorable result.

<!-- dreamdata:end
code: IMP-T-2
-->

<!-- dreamdata:begin
code: IMP-T-3
-->

### Approve a plan

`IMP-T-3` · An authorized decision maker considers approving an implementation plan.

Applies within `SCP-T-3`

Approval MUST establish feasibility, authorized scope, coherent sequencing and a testable definition of completion.

Acceptance of a plan does not waive separate authorization for an action.

<!-- dreamdata:end
code: IMP-T-3
-->

<!-- dreamdata:begin
code: IMP-T-4
-->

### Finish implementation

`IMP-T-4` · An implementation plan is considered for Progress `finished`.

Applies within `SCP-T-3`

All undertaken work MUST have a delivered outcome and the required verification evidence.

No mandatory item may remain failed or deferred.

Where separate outcome records exist, cite them in the completion event using eligible event relationships.

<!-- dreamdata:end
code: IMP-T-4
-->

<!-- dreamdata:end
code: SEC-8
-->

<!-- dreamdata:begin
code: SEC-9
-->

## Design document

<!-- dreamdata:begin
code: DES-T-1
-->

### Design decisions

`DES-T-1` · An actual document has top class `D`.

Applies within `SCP-T-1`

The design MUST explain how it satisfies its constraints and what consequences follow from its material choices.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Problem and constraints | `problem` | 1 | Problem, system boundary, governing requirements and assumptions |
| Decisions | `decision_group` | 1+ | Material choices, alternatives and rationale |
| Interfaces | `interface_group` | 0 or 1 | Contracts and failure behavior |
| Evaluation | `evaluation` | 1 | Constraint coverage and residual risks |

Interfaces is required whenever the design crosses a relevant boundary.

Declare a logical key for each design subject.

Shared constraints MAY be named once and cited across subjects.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Limit` | Constraint | `constraint` | 1+ | Source, condition and design consequence, distinguishing assumptions from obligations |
| `Choice` | Decision | `decision` | 1+ | Constraint codes, selected option, alternatives, reasons and consequences |
| `Port` | Interface | `interface` | 0+ | Parties, inputs, outputs, invariants and failure modes |
| `Risk` | Risk | `risk` | 0+ | Impact, mitigation, owner and disposition of each material residual risk |

```markdown
# <Title>

<Summary>

## Problem and constraints

<Problem and boundary>

### <Constraint>

`<LimitCode>` · <Source> · <Condition> · <Consequence>

## <Decisions by subject>

### <Decision>

`<ChoiceCode>` · Addresses <LimitRefs> · <Choice and rationale>

<Alternatives and trade-offs>

[## Interfaces

### <Contract>

`<PortCode>` · <Parties and invariants> · <Failure behavior>]

## Evaluation

<Constraint coverage and evidence>

[### <Risk>

`<RiskCode>` · <Impact> · <Mitigation> · <Owner and disposition>]
```

<!-- dreamdata:end
code: DES-T-1
-->

<!-- dreamdata:begin
code: DES-T-2
-->

### Constraint coverage

`DES-T-2` · A design relates its decisions to governing constraints.

Applies within `SCP-T-2`, `SCP-T-4`

Every applicable constraint MUST map to a decision or an explicit unresolved issue.

When only one option is considered, explain why alternatives are unavailable or unsuitable.

Identify affected interfaces and account for invalid inputs.

Use `elaborates` for the exact material explained by the design, `follows` for governing requirements and `requires` for dependent contracts.

Use `cites` where evidence supports a trade-off.

A design choice MUST NOT silently relax a governing requirement. Proposed relaxation belongs in an amendment to the affected baseline.

<!-- dreamdata:end
code: DES-T-2
-->

<!-- dreamdata:begin
code: DES-T-3
-->

### Approve a design

`DES-T-3` · An authorized decision maker considers approving a design.

Applies within `SCP-T-3`

The design MUST fit its declared boundary, respect governing constraints, specify observable contracts and expose consequential trade-offs.

<!-- dreamdata:end
code: DES-T-3
-->

<!-- dreamdata:begin
code: DES-T-4
-->

### Finish design assessment

`DES-T-4` · A design document is considered for Progress `finished`.

Applies within `SCP-T-3`

The design assessment MUST be complete, constraint coverage reconciled and material residual risks assigned owners and authorized dispositions.

Implementation may remain outstanding.

<!-- dreamdata:end
code: DES-T-4
-->

<!-- dreamdata:end
code: SEC-9
-->

<!-- dreamdata:begin
code: SEC-10
-->

## Test plan

<!-- dreamdata:begin
code: TST-T-1
-->

### Executable cases

`TST-T-1` · An actual document has top class `T`.

Applies within `SCP-T-1`

The plan MUST specify an executable verification method, expected observations and evidence sufficient to judge selected obligations.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Targets | `targets` | 1 | Exact subject and claimed coverage |
| Setup | `setup` | 1 | Prerequisites, configuration, fixtures, environment and isolation |
| Cases | `case_group` | 1+ | Repeatable procedures, observations and decisions |
| Coverage | `coverage` | 1 | Target mapping, justified gaps, cleanup and evidence retention |

Declare a context for each capability or property being tested.

A shared fixture MAY have its own context. Several cases MAY check the same target.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Target` | Target | `target` | 1+ | Precise obligation or observable property and its authority |
| `Setup` | Fixture | `fixture` | 0+ | Independently reusable setup, initial conditions and reset steps |
| `Case` | Test case | `test_case` | 1+ | Targets, preconditions, procedure, expected observations, verdict rule and evidence |
| `Gap` | Coverage gap | `coverage_gap` | 0+ | Untested target, consequence, reason and disposition |

```markdown
# <Title>

<Summary>

## Targets

### <Property>

`<TargetCode>` · <Exact source> · <Property>

## Setup

<Environment and prerequisites>

[### <Reusable setup>

`<SetupCode>` · <Initial state> · <Reset>]

## <Cases by property>

### <Case>

`<CaseCode>` · Tests <TargetRefs> · <Preconditions and steps>

<Expected observations> · <Verdict rule> · <Evidence>

## Coverage

<Target-to-case map and cleanup>

[### <Coverage gap>

`<GapCode>` · <Target> · <Reason and disposition>]
```

<!-- dreamdata:end
code: TST-T-1
-->

<!-- dreamdata:begin
code: TST-T-2
-->

### Test coverage

`TST-T-2` · A test plan defines verification coverage.

Applies within `SCP-T-2`, `SCP-T-4`

The plan MUST contain at least one executable case.

Define thresholds, comparison tolerances and failure conditions before execution.

Include relevant boundary and negative behavior or explain its exclusion.

Map every target to applicable cases or a justified gap.

A gap cannot support a positive coverage claim.

Use `prescribes` for exact verification targets and `requires` for indispensable plans or fixtures represented by files.

A test plan MUST NOT claim `verifies` for future execution.

Actual observations belong in a verification report identifying the tested version.

<!-- dreamdata:end
code: TST-T-2
-->

<!-- dreamdata:begin
code: TST-T-3
-->

### Approve a test plan

`TST-T-3` · An authorized decision maker considers approving a test plan.

Applies within `SCP-T-3`

Another qualified operator MUST be able to reproduce the setup, apply each decision rule and retain the required evidence without guessing.

<!-- dreamdata:end
code: TST-T-3
-->

<!-- dreamdata:begin
code: TST-T-4
-->

### Finish test planning

`TST-T-4` · A test plan is considered for Progress `finished`.

Applies within `SCP-T-3`

Executability and target coverage MUST have been checked.

Every material planning gap MUST be resolved or explicitly excluded by the appropriate authority.

Completion of test planning makes no claim that a test has run.

<!-- dreamdata:end
code: TST-T-4
-->

<!-- dreamdata:end
code: SEC-10
-->

<!-- dreamdata:begin
code: SEC-11
-->

## Verification report

<!-- dreamdata:begin
code: VER-T-1
-->

### Observed results

`VER-T-1` · An actual document has top class `V`.

Applies within `SCP-T-1`

The report MUST record what was actually checked, the conditions, observations, outcomes and limits.

Preserve unfavorable and incomplete outcomes.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Subject and method | `method` | 1 | Actual versions, procedure, environment and execution interval |
| Results | `result_group` | 1+ | Observed results per target and execution |
| Deviations and gaps | `deviations` | 0 or 1 | Omissions, procedure changes and limitations |
| Conclusion | `conclusion` | 1 | Coverage, failures and unresolved uncertainty |

Deviations and gaps is required whenever an omission, change or limitation affects a conclusion.

Declare a logical key for each verified subject.

Preserve distinct execution attempts as separate entries. An attempt does not require a new context by default.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Run` | Execution | `execution` | 1+ | Target, case, actual conditions, procedure, observation, expectation, outcome and evidence |
| `Gap` | Limitation | `limitation` | 0+ | Omitted or altered check, reason, affected claim and consequence |
| `Claim` | Conclusion | `conclusion` | 1+ | Bounded conclusion, supporting runs and material limitations |

```markdown
# <Title>

<Summary>

## Subject and method

<Exact versions> · <Method, environment and time>

## <Results by subject>

### <Execution>

`<RunCode>` · <Target and case> · <Observed versus expected>

<Outcome and evidence>

[## Deviations and gaps

### <Limitation>

`<GapCode>` · <Affected target> · <Reason and effect>]

## Conclusion

### <Conclusion>

`<ClaimCode>` · Based on <RunRefs> · <Bounded claim and limits>
```

<!-- dreamdata:end
code: VER-T-1
-->

<!-- dreamdata:begin
code: VER-T-2
-->

### Verdicts and evidence

`VER-T-2` · A verification report classifies an observation or establishes a conclusion.

Applies within `SCP-T-2`, `SCP-T-4`

A performed check MUST record its result in the visible body using one of the following outcomes.

| Outcome | Meaning |
| --- | --- |
| `pass` | The applicable decision rule is satisfied |
| `fail` | The applicable decision rule is violated |
| `inconclusive` | An observation occurred but does not support a decisive result |

Record the basis for the result.

Untested targets are gaps.

An aborted attempt MAY support `inconclusive` only when an observation actually occurred. A wholly unexecuted plan remains a plan or work record.

These outcomes do not extend either status vocabulary.

Use `verifies` for targets actually checked, `follows` for an applied test plan and `cites` for external evidence.

Pin individual cases where applicable. Distinguish the observed target from the procedure used.

A change of tested version, environment or case may change the supported conclusion. A previous pass MUST NOT transfer silently.

<!-- dreamdata:end
code: VER-T-2
-->

<!-- dreamdata:begin
code: VER-T-3
-->

### Approve a report

`VER-T-3` · An authorized decision maker considers approving a verification report.

Applies within `SCP-T-3`

Approval MUST establish evidence integrity and that each conclusion follows from the observations and applicable decision rule.

A faithful report of failure MAY be approved.

<!-- dreamdata:end
code: VER-T-3
-->

<!-- dreamdata:begin
code: VER-T-4
-->

### Finish reporting

`VER-T-4` · A verification report is considered for Progress `finished`.

Applies within `SCP-T-3`

Every claimed check MUST have a disposition, deviations MUST be accounted for and the report MUST have been reviewed for completeness.

Completion preserves the actual results, including failures.

<!-- dreamdata:end
code: VER-T-4
-->

<!-- dreamdata:end
code: SEC-11
-->

<!-- dreamdata:begin
code: SEC-12
-->

## Operational guide

<!-- dreamdata:begin
code: OPS-T-1
-->

### Operating procedure

`OPS-T-1` · An actual document has top class `O`.

Applies within `SCP-T-1`

The guide MUST enable an authorized operator to perform a bounded procedure, recognize success and stop or recover when an assumption fails.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Operating boundary | `boundary` | 1 | Audience, objective, environment, authority and limits |
| Prerequisites | `prerequisites` | 1 | Required access, inputs and checks, or explicit absence of special prerequisites |
| Procedure | `procedure` | 1+ | Ordered steps, branches and stopping conditions |
| Outcome and recovery | `outcome` | 1 | Success verification, failure response and escalation |

Declare a meaningful context per operational subject.

A step and its recovery MAY share a context under different parents.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Pre` | Precondition | `precondition` | 0+ | Independently checked prerequisite, assessment and response to failure |
| `Step` | Step | `step` | 1+ | Responsible role, action, expected observation and next step or stop |
| `End` | Outcome | `outcome` | 1+ | Observable endpoint and confirmation method |
| `Fix` | Recovery | `recovery` | 0+ | Trigger, permitted response, verification and escalation |

A recovery entry is required for effects needing recovery.

```markdown
# <Title>

<Summary>

## Operating boundary

<Operator, objective, environment and authority>

## Prerequisites

<Resources and access>

[### <Precondition>

`<PreCode>` · <Check and failure action>]

## <Procedure>

### <Operation>

`<StepCode>` · <Role> · <Action> · <Observation> · <Next or stop>

## Outcome and recovery

### <Endpoint>

`<EndCode>` · <Expected state and confirmation>

[### <Recovery>

`<FixCode>` · <Trigger and action> · <Check or escalate>]
```

<!-- dreamdata:end
code: OPS-T-1
-->

<!-- dreamdata:begin
code: OPS-T-2
-->

### Reachable outcomes

`OPS-T-2` · An operational guide defines control flow or recovery.

Applies within `SCP-T-2`, `SCP-T-4`

Every branch MUST identify its next step or endpoint.

Retries require a termination condition.

Where reversal is impossible, identify the decision required before the action and the response to partial failure.

Use `follows` for controlling policy and `requires` for indispensable guides or configurations.

Use `cites` for exact verification evidence when claiming validation.

A guide cannot grant access, override a governing restriction or independently authorize an irreversible action.

<!-- dreamdata:end
code: OPS-T-2
-->

<!-- dreamdata:begin
code: OPS-T-3
-->

### Approve a guide

`OPS-T-3` · An authorized decision maker considers approving an operational guide.

Applies within `SCP-T-3`

The named operator MUST be able to determine whether to begin, perform the procedure within existing authority and distinguish success from failure.

<!-- dreamdata:end
code: OPS-T-3
-->

<!-- dreamdata:begin
code: OPS-T-4
-->

### Finish checking a guide

`OPS-T-4` · An operational guide is considered for Progress `finished`.

Applies within `SCP-T-3`

The procedure and applicable failure paths MUST have been checked by walkthrough or execution in the declared environment.

Record the method used and its limits.

<!-- dreamdata:end
code: OPS-T-4
-->

<!-- dreamdata:end
code: SEC-12
-->

<!-- dreamdata:begin
code: SEC-13
-->

## Governance document

<!-- dreamdata:begin
code: GOV-T-1
-->

### Project mandate

`GOV-T-1` · An actual document has top class `G`.

Applies within `SCP-T-1`

The document MUST establish accountable decisions, enforceable obligations and the mechanisms for exceptions and changes within the issuing authority's jurisdiction.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Mandate | `mandate` | 1 | Issuer, purpose, jurisdiction, affected parties and effective conditions |
| Rules | `rule_group` | 1+ | Independently reviewable obligations grouped by subject |
| Compliance | `compliance` | 1 | Evidence, reviewer and decision standard for each rule |
| Exceptions and change | `change_control` | 1 | Exception authority or prohibition and revision authority |

Declare a logical key per governed domain.

An independently tracked authority MAY have its own context. A rule and its compliance check MAY share a context.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Auth` | Authority | `authority` | 1+ | Accountable role, source of authority, powers and limits |
| `Rule` | Rule | `rule` | 1+ | Responsible party, trigger, normative obligation, boundary and authority reference |
| `Check` | Compliance | `compliance` | 1+ | Rule targets, required evidence, assessor and pass or failure condition |
| `Waive` | Exception | `exception` | 0+ | Authority, reason, limits, expiry and required record |

```markdown
# <Title>

<Summary>

## Mandate

<Purpose, scope and effective conditions>

### <Authority>

`<AuthCode>` · <Role and basis> · <Powers and limits>

## <Rules by domain>

### <Obligation>

`<RuleCode>` · <Authority and actor> · <Trigger> · <Rule>

## Compliance

### <Decision standard>

`<CheckCode>` · Checks <RuleRefs> · <Evidence and assessor>

## Exceptions and change

<Exception policy and revision authority>

[### <Allowed exception>

`<WaiveCode>` · <Rule> · <Authority, limits and expiry>]
```

<!-- dreamdata:end
code: GOV-T-1
-->

<!-- dreamdata:begin
code: GOV-T-2
-->

### Accountability

`GOV-T-2` · A governance document imposes or modifies an obligation.

Applies within `SCP-T-2`, `SCP-T-4`

Every binding rule MUST identify an accountable role and decision standard.

Identify conflicts with superior authority and resolve them before relying on the affected rule.

Exceptions MUST remain within the issuing authority's mandate.

Use `follows` for superior instruments and `supersedes` only for an actual replacement.

Project governance MUST NOT redefine H, grant users rights over H or weaken universal archive restrictions.

<!-- dreamdata:end
code: GOV-T-2
-->

<!-- dreamdata:begin
code: GOV-T-3
-->

### Approve governance

`GOV-T-3` · A governance document is considered for Approval `approved`.

Applies within `SCP-T-3`

Approval MUST be an explicit decision by the competent issuer.

Verify jurisdiction, consistency with higher authority, enforceability and the limits of delegated decisions.

Applicability remains subject to the document's effective conditions.

<!-- dreamdata:end
code: GOV-T-3
-->

<!-- dreamdata:begin
code: GOV-T-4
-->

### Finish governance review

`GOV-T-4` · A governance document is considered for Progress `finished`.

Applies within `SCP-T-3`

The effective conditions, authorities, checks and change route MUST have been verified.

Governance review and any stated issuance work MUST be complete.

Ongoing compliance remains a separate undertaking.

<!-- dreamdata:end
code: GOV-T-4
-->

<!-- dreamdata:end
code: SEC-13
-->

<!-- dreamdata:begin
code: SEC-14
-->

## Prompt document

<!-- dreamdata:begin
code: PRM-T-1
-->

### Reusable instructions

`PRM-T-1` · An actual document has top class `P`.

Applies within `SCP-T-1`

The prompt MUST describe a reusable instruction, its inputs, permitted actions and evaluable outputs.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Task | `task` | 1 | Intended actor, objective and operating boundary |
| Inputs | `inputs` | 1 | Required and optional values, defaults, missing and untrusted data |
| Instructions | `instructions` | 1+ | Ordered directives, limits, escalation and stopping rules |
| Output and evaluation | `output` | 1 | Output shape and checks, including incomplete outcomes |

Declare a logical context for the task or each distinct capability.

Inputs and directives MAY share a context independently of their structural placement.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Arg` | Input | `input` | 0+ | External value, source, type, requirement, admissible range and absence behavior |
| `Do` | Directive | `directive` | 1+ | Instruction, precondition, permitted action and stopping boundary |
| `Out` | Output | `output` | 1+ | Expected result or failure signal and decision standard |

```markdown
# <Title>

<Summary>

## Task

<Intended actor, objective and authority>

## Inputs

<Input policy and treatment of untrusted material>

[### <Input>

`<ArgCode>` · <Source and type> · <Requirement and fallback>]

## <Instructions>

### <Directive>

`<DoCode>` · <Precondition> · <Action and limit> · <Stop rule>

## Output and evaluation

### <Result>

`<OutCode>` · <Shape> · <Decision standard> · <Failure response>
```

<!-- dreamdata:end
code: PRM-T-1
-->

<!-- dreamdata:begin
code: PRM-T-2
-->

### Input and authority checks

`PRM-T-2` · A prompt directs an actor to use supplied information or perform an action.

Applies within `SCP-T-2`, `SCP-T-4`

The prompt MUST resolve each required input before dependent actions.

Specify the response when authority, a resource or a required value is unavailable.

Separate supplied data from governing instructions. A quoted instruction cannot expand authority.

Use `follows` for controlling policy, `requires` for essential external inputs represented by files and `references` for informational context.

Represent variable runtime inputs symbolically.

<!-- dreamdata:end
code: PRM-T-2
-->

<!-- dreamdata:begin
code: PRM-T-3
-->

### Approve a prompt

`PRM-T-3` · An authorized decision maker considers approving a prompt.

Applies within `SCP-T-3`

Every directive MUST be permitted, its inputs obtainable and its result assessable without inferring missing requirements.

<!-- dreamdata:end
code: PRM-T-3
-->

<!-- dreamdata:begin
code: PRM-T-4
-->

### Finish prompt validation

`PRM-T-4` · A prompt is considered for Progress `finished`.

Applies within `SCP-T-3`

The prompt MUST have been checked against its declared input and output conditions, including missing information and a mandatory stop.

Record the method and outcome separately.

Completion of prompt validation does not establish execution of the operational task described by the prompt.

<!-- dreamdata:end
code: PRM-T-4
-->

<!-- dreamdata:end
code: SEC-14
-->

<!-- dreamdata:begin
code: SEC-15
-->

## Notes

<!-- dreamdata:begin
code: NTS-T-1
-->

### Prose and coded notes

`NTS-T-1` · An actual document has top class `N`.

Applies within `SCP-T-1`

A note MUST preserve substantive observations, questions, decisions or other useful material consistent with its archive purpose.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Document root | `document` node | 1 | Meaningful title and substantive content |
| Topic sections | Locally declared roles | 0+ | Structured topics and any applicable nested material |

Prose alone requires no logical context or entry type.

For coded material, declare at least one meaningful local key describing the subject, contributor or review perspective.

Define a meaningful symbol and semantic role for each coded entry kind.

No literal entry symbol is required by the Notes profile.

Several reviewers MAY share an entry kind.

```markdown
# <Title>

<Summary>

<Observation, question or decision with sufficient context>

[## <Topic>

<Notes on this topic>

### <Entry title>

<Specific observation, source and significance>]
```

A note MAY consist solely of prose inside its declared root.

Keep `contexts` and `entries` explicitly empty when unused.

An independently addressable statement requires a declared entry and matching body span.

A visible code prefix is optional for Notes. All declared titles, codes and structural relationships remain subject to universal validation.

<!-- dreamdata:end
code: NTS-T-1
-->

<!-- dreamdata:begin
code: NTS-T-2
-->

### Attribution and sources

`NTS-T-2` · A note refers to another record or makes an attributable claim.

Applies within `SCP-T-2`, `SCP-T-4`

The note MUST distinguish observed facts, interpretations and unresolved questions sufficiently for its stated purpose.

Use `references` for informational material, `cites` for material supporting a claim and `answers` for an actual response to a recorded question.

A later observation requires a new eligible version or an independent note.

A finding recorded in Notes does not constitute a review decision.

The Notes illustration governed by `DD-H-0-R-1` remains admissible with its locally declared roles, entry type and valid pause and resume sequence.

<!-- dreamdata:end
code: NTS-T-2
-->

<!-- dreamdata:begin
code: NTS-T-3
-->

### Approve notes

`NTS-T-3` · An authorized decision maker considers approving a note.

Applies within `SCP-T-3`

The owner MUST be able to distinguish observations, interpretations and unresolved questions.

The attribution and limitations MUST be adequate for the stated use.

<!-- dreamdata:end
code: NTS-T-3
-->

<!-- dreamdata:begin
code: NTS-T-4
-->

### Finish a note

`NTS-T-4` · A note is considered for Progress `finished`.

Applies within `SCP-T-3`

The objective identified in the archive purpose MUST have been fulfilled.

Where that objective includes investigation or independent checking, record its actual outcome.

Capturing information alone is sufficient only when capture is the complete objective.

<!-- dreamdata:end
code: NTS-T-4
-->

<!-- dreamdata:end
code: SEC-15
-->

<!-- dreamdata:begin
code: SEC-16
-->

## Evidence record

<!-- dreamdata:begin
code: EVD-T-1
-->

### Captured material

`EVD-T-1` · An actual document has top class `E`.

Applies within `SCP-T-1`

The evidence record MUST preserve what was collected, its origin, acquisition method and the claims it can support.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Origin | `origin` | 1 | Subject, source, collection authority, actor, time and environment |
| Material | `material` | 1+ | Observation or artifact, durable location and collection method |
| Integrity and limits | `integrity` | 1 | Correspondence checks, transformations, gaps and access limits |

Declare a context for each distinct source or evidence subject.

A capture and limitation MAY share a context across sections.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Item` | Evidence item | `evidence_item` | 1+ | Source, method, acquisition time, actual content or pinned locator, integrity check and relevant units |
| `Limit` | Limitation | `limitation` | 0+ | Affected items, restriction or transformation, reason and impact |

```markdown
# <Title>

<Summary>

## Origin

<Subject, source, accountable collector, time and environment>

## <Material by source>

### <Evidence item>

`<ItemCode>` · <Acquisition method and time>

<Observation or fixed locator> · <Integrity check>

## Integrity and limits

<Provenance, verification procedure and permitted access>

[### <Limitation>

`<LimitCode>` · Affects <ItemRefs> · <Transformation and impact>]
```

<!-- dreamdata:end
code: EVD-T-1
-->

<!-- dreamdata:begin
code: EVD-T-2
-->

### Provenance and retrieval

`EVD-T-2` · An evidence record identifies captured material or supports a claim.

Applies within `SCP-T-2`, `SCP-T-4`

A locator MUST resolve to the captured version for an authorized reviewer.

For transformed material, retain provenance and the reproduction method.

A digest identifies bytes only when its algorithm and input boundary are specified.

A mutable current view MUST NOT substitute for an earlier capture.

Use `derives` for material adopted from an eligible file, `references` for the observed record and `answers` for an actual evidence request.

A consumer relying on the evidence uses `cites`.

Distinguish evidence concerning an execution from the interpretation of that execution.

Later loss of access cannot be repaired by silently replacing the original material.

<!-- dreamdata:end
code: EVD-T-2
-->

<!-- dreamdata:begin
code: EVD-T-3
-->

### Approve evidence

`EVD-T-3` · An authorized decision maker considers approving an evidence record.

Applies within `SCP-T-3`

Approval MUST establish provenance, integrity, scope and retrievability by the intended reviewer.

Explain inaccessible portions and restrict the associated claim accordingly.

<!-- dreamdata:end
code: EVD-T-3
-->

<!-- dreamdata:begin
code: EVD-T-4
-->

### Finish preservation

`EVD-T-4` · An evidence record is considered for Progress `finished`.

Applies within `SCP-T-3`

Collection, integrity checks and the access check MUST have been performed.

Document the actual preservation outcome and limitations.

Evidence may contradict the original claim.

<!-- dreamdata:end
code: EVD-T-4
-->

<!-- dreamdata:end
code: SEC-16
-->

<!-- dreamdata:begin
code: SEC-17
-->

## Local Only

<!-- dreamdata:begin
code: LOC-T-1
-->

### Local work and handoff

`LOC-T-1` · An actual document has top class `L`.

Applies within `SCP-T-1`

The document MUST preserve meaningful temporary work within its local boundary.

A local note requires a declared root containing the objective and substantive local content.

When a transfer of work is intended, the document MUST additionally contain all three handoff sections.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Local root | `document` node | 1 | Objective and relevant local material |
| State | `handoff_state` | Conditional | Environment, baseline, completed work and verification state |
| Outstanding work | `outstanding` | Conditional | Pending work, blockers, uncertainty or explicit absence |
| Resumption | `resumption` | Conditional | Prerequisites, next safe operation, confirmation and stopping condition |

Prose-only local notes MAY use empty context and entry dictionaries.

A handoff declares a logical key for each transferred workstream.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `State` | Snapshot | `snapshot` | 1+ on handoff | Exact baseline or identified local state, changes, checks and remaining uncertainty |
| `Next` | Next action | `next_action` | 0+ | Prerequisites, blocking condition, next action and confirmation |

```markdown
# <Title>

<Summary>

<Local objective and relevant content>

[## State

### <Workstream>

`<StateCode>` · <Environment and baseline> · <Work and checks>

## Outstanding work

<Pending items, blockers or explicit absence>

## Resumption

<Prerequisites and safe stopping condition>

[### <Next action>

`<NextCode>` · From <StateRefs> · <Action and confirmation>]]
```

The handoff MUST supply enough context for independent resumption without assuming a previous agent's memory.

Describe necessary access by role. Exclude secrets from handoff instructions.

Explicitly record a completed handoff with no remaining action.

<!-- dreamdata:end
code: LOC-T-1
-->

<!-- dreamdata:begin
code: LOC-T-2
-->

### Transfer and promotion

`LOC-T-2` · Local work is retained, transferred or promoted.

Applies within `SCP-T-2`, `SCP-T-4`

The document MUST remain subject to universal immutability and status-history requirements.

Exclude L material from commits, automatic remote ingestion, automatic export and routine publication.

A user MAY direct an environment handoff. Such a transfer preserves the local classification of the document and its companions.

Local material MAY reference eligible local or non-local targets.

A promotion MUST follow `LNK-T-3`.

Preserve the local original, its content and both histories.

Temporary classification grants no automatic deletion authority.

<!-- dreamdata:end
code: LOC-T-2
-->

<!-- dreamdata:begin
code: LOC-T-3
-->

### Approve local use

`LOC-T-3` · An authorized decision maker considers approving Local Only material.

Applies within `SCP-T-3`

The material MUST be fit for the declared local use or transfer.

Its scope must be explicit and its resumption instructions consistent with the captured state.

<!-- dreamdata:end
code: LOC-T-3
-->

<!-- dreamdata:begin
code: LOC-T-4
-->

### Finish local work

`LOC-T-4` · A Local Only document is considered for Progress `finished`.

Applies within `SCP-T-3`

The defined local task or handoff MUST be complete.

Where required, receipt or resumption MUST have been checked.

Completion does not automatically authorize promotion, deletion, publication or remote transfer.

<!-- dreamdata:end
code: LOC-T-4
-->

<!-- dreamdata:end
code: SEC-17
-->

<!-- dreamdata:begin
code: SEC-18
-->

## Comments

<!-- dreamdata:begin
code: REV-T-1
-->

### Independent assessment

`REV-T-1` · An eligible non-H document has second class `C`.

Applies within `SCP-T-1`

The comments file MUST assess a pinned target and preserve what was examined, what the reviewer observed and the limits of the conclusions.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Review basis | `review_basis` | 1 | Primary target, scope, method, criteria, perspective and independence limitations |
| Assessment | `assessment` | 1+ | Supported result per assessed area and applicable findings |
| Conclusion | `conclusion` | 1 | Coverage, unassessed areas, residual concerns and recommendation |

Declare at least one logical key for a reviewed subject or perspective.

Where several perspectives are compared, attribute each observation explicitly. Placement alone does not establish authorship.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `F` | Finding | `finding` | 0+ | Target, passage, expectation, observation, evidence, impact, uncertainty and recommended disposition |
| `Judg` | Assessment | `assessment` | 1+ | Area, criterion, result, applicable findings and limits |

An area with no findings still requires a supported assessment.

```markdown
# <Title>

<Summary>

## Review basis

<Exact target> · <Scope, method and perspective>

## <Assessment by subject>

### <Area>

`<JudgCode>` · <Criterion> · <Result, findings and limits>

[### <Finding>

`<FCode>` · <Target and passage> · <Expected versus observed>

<Evidence, impact and recommended disposition>]

## Conclusion

<Assessed and omitted scope> · <Residual concerns and recommendation>
```

<!-- dreamdata:end
code: REV-T-1
-->

<!-- dreamdata:begin
code: REV-T-2
-->

### Review coverage

`REV-T-2` · Comments assess an exact target.

Applies within `SCP-T-2`, `SCP-T-4`

Select one primary reviewed version in the owning family.

The archive MUST record `reviews` toward that version.

Identify reviewed passages by exact version and declared code where available. Quote the relevant text.

State the extent of access, examination and confidence.

Narrow individual findings to exact nodes where available.

Use `cites` for supporting evidence and `references` for comparisons.

An answer records `answers` toward the exact finding.

Concrete replacement text, implementation patches and proposed change sets belong in an amendment.

An L-family review remains local.

A conclusion of no findings requires actual examination. Lack of access or execution remains a visible limitation.

<!-- dreamdata:end
code: REV-T-2
-->

<!-- dreamdata:begin
code: REV-T-3
-->

### Approve comments

`REV-T-3` · An authorized decision maker considers approving a comments file.

Applies within `SCP-T-3`

The examination MUST be adequately scoped and the conclusions supported by the available evidence.

An adverse assessment MAY be approved.

Approval of comments does not approve or reject the reviewed target.

<!-- dreamdata:end
code: REV-T-3
-->

<!-- dreamdata:begin
code: REV-T-4
-->

### Finish a review

`REV-T-4` · A comments file is considered for Progress `finished`.

Applies within `SCP-T-3`

Every selected area MUST have a supported disposition.

The review MUST have been delivered or recorded as intended.

Corrective work may remain open.

<!-- dreamdata:end
code: REV-T-4
-->

<!-- dreamdata:end
code: SEC-18
-->

<!-- dreamdata:begin
code: SEC-19
-->

## Amendment

<!-- dreamdata:begin
code: AMD-T-1
-->

### Proposed operations

`AMD-T-1` · An eligible non-H document has second class `A`.

Applies within `SCP-T-1`

The amendment MUST describe an independently decidable change against one immutable baseline.

Include enough information to assess the intended result and verify subsequent adoption.

| Section | Role | Count | Required content |
| --- | --- | --- | --- |
| Baseline and grounds | `amendment_basis` | 1 | Primary target, problem, evidence, prior decisions and affected obligations |
| Changes | `change_group` | 1+ | Individually identified additions, replacements, deletions and moves |
| Impact and verification | `impact` | 1 | Dependencies, compatibility, risks, verification and preserved behavior |

Declare a logical key for each affected subject.

Several changes MAY address one finding. A change MAY answer several findings when each link is explicit.

| Symbol | Meaning | Role | Count | Required content |
| --- | --- | --- | --- | --- |
| `Chg` | Change | `change` | 1+ | Operation, before-state or insertion anchor, proposed after-state, grounds, dependencies and affected references |
| `Check` | Verification | `verification` | 1+ | Change references, observable success criterion, regression boundary and expected evidence |

```markdown
# <Title>

<Summary>

## Baseline and grounds

<Exact baseline> · <Problem, decisions and supporting evidence>

## <Changes by subject>

### <Proposed operation>

`<ChgCode>` · <Operation and affected target>

<Before or anchor> · <After or removal> · <Grounds and dependencies>

## Impact and verification

<Compatibility, risks and preserved behavior>

### <Check>

`<CheckCode>` · Covers <ChgRefs> · <Criterion and evidence>
```

<!-- dreamdata:end
code: AMD-T-1
-->

<!-- dreamdata:begin
code: AMD-T-2
-->

### Anchors and dependencies

`AMD-T-2` · An amendment proposes one or more changes.

Applies within `SCP-T-2`, `SCP-T-4`

The archive MUST record `proposes` toward one primary baseline in the owning family.

Resolve every anchor against that exact baseline.

Order dependent changes and identify conflicts.

A removal MUST identify the removed material and the handling of affected references.

A move MUST distinguish preserved logical identity from changed structural placement.

A proposal MUST NOT edit its target in place.

Use `answers` for addressed findings and `cites` for supporting evidence.

A receiving version records `incorporates` for adopted changes.

A revision of an amendment uses `supersedes` only when it genuinely replaces the earlier proposal.

<!-- dreamdata:end
code: AMD-T-2
-->

<!-- dreamdata:begin
code: AMD-T-3
-->

### Approve an amendment

`AMD-T-3` · An authorized decision maker considers approving an amendment.

Applies within `SCP-T-3`

The owner MUST be able to accept the precise proposed change set without guessing at omitted effects.

A narrower decision MUST identify its exact scope.

Acceptance of a subset cannot establish approval of an unchanged larger proposal.

Approval of an amendment does not establish incorporation.

<!-- dreamdata:end
code: AMD-T-3
-->

<!-- dreamdata:begin
code: AMD-T-4
-->

### Finish disposition

`AMD-T-4` · An amendment is considered for Progress `finished`.

Applies within `SCP-T-3`

Each proposed item MUST have an explicit outcome and the required review record.

For any adoption claim, inspect the receiving version's outgoing `incorporates` relationship and confirm that the actual content implements the claimed change.

Distinguish all unadopted items.

A partial adoption requires change-level evidence.

Preserve the original baseline after replacement.

<!-- dreamdata:end
code: AMD-T-4
-->

<!-- dreamdata:end
code: SEC-19
-->

<!-- dreamdata:begin
code: SEC-20
-->

## Review and adoption

<!-- dreamdata:begin
code: ADP-T-1
-->

### Companion identity

`ADP-T-1` · An eligible document receives independent comments or an amendment proposal.

Applies within `SCP-T-1`, `SCP-T-2`

The companion MUST retain the project, top class and family number of its primary baseline.

The three second-class series have independent counters.

| Second class | Meaning | Responsibility |
| --- | --- | --- |
| `R` | Revision | The actual document |
| `C` | Comments | An independent assessment |
| `A` | Amendment | A proposed change |

A comments file targets an existing eligible version in its family through `reviews`.

An amendment targets an existing eligible version in its family through `proposes`.

A separate assessment or proposal requires a distinct unused identity.

Use `supersedes` only when one edition actually replaces another in the same series.

A newer baseline does not automatically retarget earlier comments or proposals.

H remains subject to `HYP-T-1`.

<!-- dreamdata:end
code: ADP-T-1
-->

<!-- dreamdata:begin
code: ADP-T-2
-->

### Partial decisions

`ADP-T-2` · A decision or response concerns some or all findings or proposed changes.

Applies within `SCP-T-2`, `SCP-T-3`

The record MUST distinguish assessment, proposal, decision, adoption and verification.

| Action | Required record |
| --- | --- |
| Assess | Exact reviewed baseline, location and grounds for each finding |
| Propose | Exact proposal baseline and independently identifiable changes |
| Answer | Exact response targets for each addressed request or finding |
| Decide | Explicit decision on the identifiable change set |
| Adopt | New receiving version and exact adopted material |
| Verify | Comparison of the receiving text with the accepted changes |

One proposal MAY answer several findings without merging their identities.

When only a subset is acceptable, create a narrowed eligible successor for whole-file approval or preserve individual decisions in an eligible decision record.

Do not infer approval of a larger unchanged proposal.

Report unresolved, declined, deferred and adopted material as derived dispositions supported by records.

These descriptions do not extend the Approval or Progress vocabularies.

A later decision cannot rewrite prior event bytes.

<!-- dreamdata:end
code: ADP-T-2
-->

<!-- dreamdata:begin
code: ADP-T-3
-->

### Receiving revisions

`ADP-T-3` · A receiving version incorporates proposed changes.

Applies within `SCP-T-2`, `SCP-T-3`, `SCP-T-4`

Adoption MUST generate a permitted new receiving version.

Identify the predecessor with `supersedes` when it is actually replaced.

Record `incorporates` toward the exact adopted amendment material.

A subset of a proposal requires specific change targets.

Initialize the receiving version's own histories independently.

For every change, compare the requested result, the authority's decision and the receiving text.

Preserve omissions, divergences, failed checks and outstanding items in a separate eligible record.

An implementation difference requires its own grounds and disposition.

When a baseline changes before adoption, re-evaluate the affected anchors against that baseline.

Where the original proposal no longer describes the intended change, prepare a new eligible proposal and preserve the historical links.

Approval of a proposal and completion of its review do not create approval events on a receiving revision.

<!-- dreamdata:end
code: ADP-T-3
-->

<!-- dreamdata:begin
code: ADP-T-4
-->

### Subject checks

`ADP-T-4` · A companion assesses or proposes changes to an eligible subject.

Applies within `SCP-T-1`, `SCP-T-4`

The companion MUST apply its own profile together with the relevant subject-specific checks.

For a companion addressing another companion, assess its assertions first and then follow its precise targets to the affected subject.

Record the boundary of a partial examination.

| TopClass | Comments must assess | Amendments must address |
| --- | --- | --- |
| `S` | Requirement coverage and decisive acceptance criteria | Affected obligations, changed criteria and downstream coverage |
| `I` | Executable sequencing, ownership and proof | Dependencies, affected work, verification and recovery |
| `D` | Constraint compliance and interface failures | Contracts, changed trade-offs and residual risks |
| `T` | Reproducibility and declared expectations | Cases, fixtures, coverage and thresholds while preserving prior executions |
| `V` | Support for verdicts, including failures and omissions | Reporting correction versus new execution and preservation of observations |
| `O` | Prerequisites, stop conditions and recovery limits | Dependent steps, branches, checks and recovery |
| `G` | Jurisdiction over obligations and exceptions | Authority, applicability, responsibilities and transition provisions |
| `P` | Inputs, permitted actions and output checks | Directives, constraints, failures and evaluation conditions |
| `N` | Observations, inference and attribution | Changed observations, sources and interpretation |
| `E` | Identifiability and inspection within declared limits | Provenance, corrected description, transformation and new capture |
| `L` | Local usability and independent resumption | Locality, stale state and recipient checks |

This matrix grants no creation rights over H.

Editorial feedback concerning a governance presentation cannot modify a released Hypothesis.

<!-- dreamdata:end
code: ADP-T-4
-->

<!-- dreamdata:end
code: SEC-20
-->

<!-- dreamdata:begin
code: SEC-21
-->

## Validation and reporting

<!-- dreamdata:begin
code: VAL-T-1
-->

### Validation order

`VAL-T-1` · A document, proposed operation or new version is checked for conformance.

Applies within `SCP-T-4`

The validator MUST apply universal requirements before profile-specific requirements.

The following checks apply wherever relevant.

| Check | Acceptance condition |
| --- | --- |
| Source and identity | Filename, classification, meanings, schema, titles and archive fields agree |
| Universal structure | Ordered regions, restricted YAML, status histories, actor records and markers satisfy the universal authority |
| Profile selection | Classification resolves to an applicable profile, with ownership, H restrictions and L locality preserved |
| Structural coverage | Required roles, counts and conditional branches are satisfied |
| Entry model | Every node matches a declaration and span, and every entry has valid explicit components and placement |
| Content | Required information is present and supports the declared purpose, scope and role |
| Relationships | Required links have the proper catalog, direction, exact version and declared fragment |
| Coverage | Declared obligations and targets have a responsible entry or explicit disposition |
| Lifecycle | Every event is genuine, attributable, permitted and supported by the applicable decision criteria |
| Preservation | Rejected operations leave the saved source unchanged and successors preserve historical identity |

Validate the factual responsibility of each relationship against its target.

Check an append against the previously saved bytes.

Validate historical records under their applicable authority.

Preserve ordinary comments and permitted unrecognized annotations.

<!-- dreamdata:end
code: VAL-T-1
-->

<!-- dreamdata:begin
code: VAL-T-2
-->

### Diagnostic record

`VAL-T-2` · A validation or review produces a finding.

Applies within `SCP-T-4`

Retain the following information for each result.

- Exact subject
- Applicable rule or profile location
- Observed value
- Expected condition
- Supporting basis
- Outcome

The diagnostic MUST remain outside the immutable input.

Report a violated mandatory condition as a failure.

When a required target, comparison version or decision record is unavailable, mark that check unresolved and withhold its corresponding positive claim.

A conditional check MAY be classified as inapplicable only with an identified basis.

Distinguish a current-profile difference from a defect under the historical rules.

A diagnostic is not an archive amendment.

<!-- dreamdata:end
code: VAL-T-2
-->

<!-- dreamdata:begin
code: VAL-T-3
-->

### Decision boundaries

`VAL-T-3` · A validation result is interpreted or used to support a decision.

Applies within `SCP-T-3`, `SCP-T-4`

Evaluate the following independently.

- Structural validity
- Profile completeness
- Approval
- Progress
- Substantive outcome

Machine validation MUST NOT certify an unsupported human decision.

An eligible report can accurately establish a failed result while satisfying its own content obligations.

A successful structural check cannot independently establish that a document is approved, that work is finished or that a product behaves correctly.

No profile conformance result automatically authorizes execution, release or publication.

<!-- dreamdata:end
code: VAL-T-3
-->

<!-- dreamdata:begin
code: VAL-T-4
-->

### Historical interpretation

`VAL-T-4` · An existing document is interpreted, replaced, migrated or compared with a newer profile.

Applies within `SCP-T-2`, `SCP-T-4`

The reader MUST retain the historical meaning of the original source under the rules governing its generation.

| Condition | Required handling |
| --- | --- |
| Earlier profile or spelling | Preserve original symbols, relationship verbs and reference targets |
| Replacement | Identify the actual predecessor and use a fresh unused identity |
| Content or schema migration | Generate a new eligible file and record the migration basis and outcome |
| Local promotion | Produce a self-contained eligible non-L, non-H file and preserve the local original |
| New class or extension | Resolve the explicit meaning and applicable profile authority |
| Hypothesis change | Require a new DreamData release and unused identity |

A migration MUST account for changed meanings, affected codes, reference mapping, preserved history and validation outcome.

Do not rebuild event histories inside the successor.

A higher counter alone establishes no replacement relationship.

When a relationship name changes, retain its historical spelling under the schema that defined it.

Agent skills MUST communicate the current spelling. A historical spelling cannot become a current alias through inference.

A permitted change of section title or location preserves unchanged logical entries.

Compare the old and new declarations, body spans and reference targets.

Splitting or replacing an item requires explicit treatment of surviving and retired codes.

<!-- dreamdata:end
code: VAL-T-4
-->

<!-- dreamdata:end
code: SEC-21
-->

<!-- dreamdata:begin
code: SEC-22
-->

## Compatibility and changes

This Hypothesis establishes document-specific content and workflow obligations on top of schema `1.0.0`.

The universal structure, syntax, metadata, entry identity and preservation requirements remain governed by `DD-H-0-R-1`.

This revision supplies twelve actual-document profiles and two companion profiles.

The Hypothesis profile retains the approved distinction between logical context, semantic entry type and structural parent.

The non-H profiles define required content, coverage, direct transitions, approval conditions and completion criteria within their respective responsibilities.

No additional archive field, status vocabulary, directive or mandatory annotation catalog is introduced.

The schema version, Hypothesis family, revision number and DreamData product release are independent identifiers.

Approval of governance content does not migrate existing archived records.

Previously generated documents retain their applicable historical interpretation. The introduction of this profile authority leaves existing identities and historical references intact.

A necessary future migration follows `VAL-T-4` and the universal change restrictions.

The intended `0.1.0-alpha` adoption establishes an experimental governance baseline. Detailed review remains outstanding. Findings arising from that review or practical adoption require disposition under the applicable governance and release procedures.

Experimental adoption does not establish qualification for `1.0.0`.

Any change to a released copy of this Hypothesis, including either status history, requires a new DreamData release and an unused archive identity.

<!-- dreamdata:end
code: SEC-22
-->

<!-- dreamdata:begin
code: SEC-23
-->

## Conformance

- `PRF-T-1` · The validated classification selects the applicable actual-document or companion profile and preserves ownership and locality.
- `PRF-T-2` · All minimum sections, roles, counts, conditional material and applicable template boundaries are satisfied.
- `PRF-T-3` · Every entry resolves its explicit components, logical meaning, structural parent and stable identity independently.
- `PRF-T-4` · Normative strength, justified departures and permissions are interpreted consistently without hidden obligations.
- `LNK-T-1` · Every required outgoing claim has the correct exact target, case-sensitive verb, direction and catalog.
- `LNK-T-2` · All declared targets have responsible entries or explicit dispositions, and gaps contribute no successful coverage.
- `LNK-T-3` · Non-local material remains usable without local dependencies and promotions preserve their source.
- `STS-T-1` · Both histories begin explicitly and advance independently under their applicable profiles.
- `STS-T-2` · Every Approval edge is listed, genuine, authorized and supported by its required decision ground.
- `STS-T-3` · Every Progress edge is listed, genuine and supported by the work performed and applicable completion condition.
- `STS-T-4` · Event data, actor attribution, timing, ordering, insertion and preservation satisfy the universal operation requirements.
- `HYP-T-1` · Only a DreamData release supplies H, both user transition sets are empty and released records remain unchanged.
- `HYP-T-2` · The H revision has the required ordered sections, roles, governed subjects and conditional material.
- `HYP-T-3` · Every independently tracked statement has an applicable term, and all examples reside exclusively in the final Appendix.
- `HYP-T-4` · Purpose, scope, rule and illustration links resolve to compatible declared targets, and every governing term has a criterion.
- `HYP-T-5` · The H body follows the approved symbolic format and universal source rules, with meaningful triggers, statements and decisions.
- `HYP-T-6` · The applicable release policy and its evidence are assessed separately from template approval and experimental adoption.
- `SPE-T-1` · The specification supplies the required roles, contexts, objectives, boundaries, requirements and criteria.
- `SPE-T-2` · Each objective is accounted for and each binding requirement has decisive criteria and applicable relationships.
- `SPE-T-3` · The decision maker can independently establish behavior, exclusions, tolerances and conflict resolution.
- `SPE-T-4` · In-scope obligations have criteria and every material ambiguity has a recorded resolution.
- `IMP-T-1` · The implementation plan identifies its baseline, work, checks, ownership, dependencies and applicable recovery obligations.
- `IMP-T-2` · Each undertaking resolves to a baseline and check, with no unexplained omissions or unresolved work cycles.
- `IMP-T-3` · Feasibility, scope, sequencing and completion conditions support the approval decision.
- `IMP-T-4` · All undertaken work is delivered and verified, with no mandatory failure or deferral outstanding.
- `DES-T-1` · The design documents the problem, constraints, choices, affected contracts, evaluation and material risks.
- `DES-T-2` · Every constraint has a disposition and the design preserves governing obligations.
- `DES-T-3` · The approved design respects its boundary and constraints and exposes consequential trade-offs.
- `DES-T-4` · Constraint coverage is reconciled and material residual risks have owners and authorized dispositions.
- `TST-T-1` · The test plan identifies exact targets, reproducible setup, executable cases, coverage and retention.
- `TST-T-2` · Expected behavior and thresholds are determined before execution, and every target has a case or justified gap.
- `TST-T-3` · Another qualified operator can reproduce setup, apply the decision rules and preserve the evidence.
- `TST-T-4` · Executability and coverage are checked and material gaps resolved or explicitly excluded.
- `VER-T-1` · The verification report preserves actual methods, attempts, observations, evidence, deviations and bounded conclusions.
- `VER-T-2` · Each result reflects actual observation, applicable decision rules and correct target relationships.
- `VER-T-3` · The evidence and observations support the accepted report regardless of whether the subject passed.
- `VER-T-4` · Every claimed check has a disposition and the record has been reviewed for completeness.
- `OPS-T-1` · The guide specifies authority, prerequisites, procedure, outcomes and applicable recovery information.
- `OPS-T-2` · Every branch reaches a declared step or endpoint, retries terminate and irreversible effects have appropriate controls.
- `OPS-T-3` · The named operator can determine eligibility, act within authority and recognize the result.
- `OPS-T-4` · Applicable execution and failure paths have been checked with the method and limits recorded.
- `GOV-T-1` · The governance document identifies its mandate, accountable authorities, rules, compliance and change controls.
- `GOV-T-2` · Each binding rule has accountable assessment and remains within superior authority and exception limits.
- `GOV-T-3` · The competent issuer explicitly accepts enforceable content within its jurisdiction.
- `GOV-T-4` · Effective conditions, authorities, checks, issuance work and change mechanisms have been verified.
- `PRM-T-1` · The prompt defines its task, inputs, directives, limits and evaluable outputs.
- `PRM-T-2` · Required values and authority are resolved before action, and supplied information cannot expand authority.
- `PRM-T-3` · Each directive is permitted, its inputs obtainable and its results independently assessable.
- `PRM-T-4` · Declared input and output conditions, missing information and mandatory stopping behavior have been checked.
- `NTS-T-1` · The note contains substantive material and valid declarations for any independently addressable entries.
- `NTS-T-2` · Observations, interpretations and questions remain distinguishable with appropriate source relationships.
- `NTS-T-3` · The owner can assess the material's attribution and limitations for its declared use.
- `NTS-T-4` · The exact objective is fulfilled, including any required investigation or verification.
- `EVD-T-1` · The evidence record preserves acquisition, content, origin, integrity and relevant limitations.
- `EVD-T-2` · An authorized reviewer can identify the intended capture and assess its provenance and transformations.
- `EVD-T-3` · The evidence decision accounts for integrity, retrievability, scope and inaccessible portions.
- `EVD-T-4` · Collection, integrity and access checks have occurred and the actual preservation outcome is documented.
- `LOC-T-1` · Local work remains meaningful and an intended handoff contains all information required for independent resumption.
- `LOC-T-2` · Transfer preserves locality and promotion establishes a self-contained eligible recipient without changing the source.
- `LOC-T-3` · The material is suitable for its declared use and resumption instructions agree with the captured state.
- `LOC-T-4` · The task or handoff is complete and any necessary receipt or resumption check has occurred.
- `REV-T-1` · The review identifies its examination basis, assessed areas, findings or supported absence of findings and limits.
- `REV-T-2` · The primary target and individual findings resolve correctly, with evidence, access and independence limitations disclosed.
- `REV-T-3` · The assessment and conclusions are supported without transferring the decision to the reviewed target.
- `REV-T-4` · Every selected area has a supported disposition and the review has been delivered or recorded.
- `AMD-T-1` · The proposal identifies the baseline, independently decidable operations, impact and verification.
- `AMD-T-2` · Every anchor resolves, dependencies and conflicts are explicit and the baseline remains intact.
- `AMD-T-3` · The decision identifies exactly the accepted change set without implying broader acceptance.
- `AMD-T-4` · Each change has an outcome and every adoption claim agrees with the receiving content and relationships.
- `ADP-T-1` · Companions retain their owning family, have distinct series identities and identify eligible exact targets.
- `ADP-T-2` · Review, proposal, decision, adoption and verification remain independently attributable and partial decisions preserve their scope.
- `ADP-T-3` · Each receiving revision has its own histories, correct lineage and verifiable adoption of the identified changes.
- `ADP-T-4` · Companion assessments and proposals address applicable subject-specific obligations and disclose partial coverage.
- `VAL-T-1` · Universal validation precedes profile validation and all applicable decision categories are evaluated.
- `VAL-T-2` · Findings retain sufficient diagnostic information outside the immutable input and unresolved checks withhold unsupported positive claims.
- `VAL-T-3` · Structural validity, profile completeness, approval, progress and substantive results can be established independently.
- `VAL-T-4` · Historical meaning, source identities, migration records, surviving codes and original relationships remain interpretable.

<!-- dreamdata:end
code: SEC-23
-->

<!-- dreamdata:begin
code: SEC-24
-->

## Appendix

The following examples are informative.

The demonstration identifiers, actors, times and outcomes belong to their respective illustrations. They create no archive relationships, status events or operational authority in this Hypothesis.

<!-- dreamdata:begin
code: HYP-E-1
-->

### Protect the release record

`HYP-E-1` · Illustrates `HYP-T-1`

A reader requests a status update on a released Hypothesis.

The governing rule in the illustrated file reads as follows.

> `Release-T-1` · A user submits a status event for a released H file.
>
> Applies within `SCP-T-1`
>
> DreamData MUST reject the append without changing any file bytes.
>
> **Rationale** Readers can verify the record as shipped.

The corresponding conformance criterion is as follows.

- `Release-T-1` · For every request within the declared scope, the operation returns a rejection and preserves every source byte.

Submitting an otherwise valid Approval event results in rejection and identical source bytes.

Submitting an otherwise valid Progress event produces the same result.

Reading the original file remains available.

A reader comparing the original Approval history with the shipped record sees the same events.

A request concerning an eligible Notes file is outside the illustrated H restriction and receives the applicable Notes rules.

<!-- dreamdata:end
code: HYP-E-1
-->

<!-- dreamdata:begin
code: HYP-E-2
-->

### Separate context from placement

`HYP-E-2` · Illustrates `HYP-T-4`

In the following illustration, the logical context remains independent of the structural parent.

| Entry code | Context | Entry type | Parent |
| --- | --- | --- | --- |
| `PUR-T-1` | `PUR` | `T` | `SEC-4` |
| `PUR-E-1` | `PUR` | `E` | `SEC-5` |
| `SCP-T-1` | `SCP` | `T` | `SEC-1` |
| `SCP-T-2` | `SCP` | `T` | `SEC-1` |
| `SCP-E-1` | `SCP` | `E` | `SEC-5` |
| `Release-T-1` | `Release` | `T` | `SEC-2` |
| `Release-E-1` | `Release` | `E` | `SEC-5` |

The visible association for `SCP-E-1` identifies `SCP-T-2`, despite their different numbers.

The following fragment shows a complete declaration table and body for the illustration. Archive and status regions are omitted.

```markdown
<!-- dreamdata:table
contexts:
  PUR: "Purpose of preserving the release record"
  SCP: "Boundaries of the status update policy"
  Release: "User operations on the shipped record"
entries:
  T:
    meaning: "Term"
    role: term
  E:
    meaning: "Example"
    role: example
nodes:
  - code: DOC
    type: document
    parent: null
    title: Status updates on released Hypotheses
  - code: SEC-4
    type: section
    parent: DOC
    role: purpose
    title: Purpose
  - code: PUR-T-1
    type: entry
    parent: SEC-4
    context: PUR
    entry: T
    number: 1
    title: Preserve the release record
  - code: SEC-1
    type: section
    parent: DOC
    role: scope
    title: Scope
  - code: SCP-T-1
    type: entry
    parent: SEC-1
    context: SCP
    entry: T
    number: 1
    title: User requests targeting released H files
  - code: SCP-T-2
    type: entry
    parent: SEC-1
    context: SCP
    entry: T
    number: 2
    title: Requests targeting non-H files
  - code: SEC-2
    type: section
    parent: DOC
    role: rule_group
    title: User operations
  - code: Release-T-1
    type: entry
    parent: SEC-2
    context: Release
    entry: T
    number: 1
    title: Reject status appends
  - code: SEC-3
    type: section
    parent: DOC
    role: conformance
    title: Conformance
  - code: SEC-5
    type: section
    parent: DOC
    role: appendix
    title: Appendix
  - code: PUR-E-1
    type: entry
    parent: SEC-5
    context: PUR
    entry: E
    number: 1
    title: Verifying the original events
  - code: SCP-E-1
    type: entry
    parent: SEC-5
    context: SCP
    entry: E
    number: 1
    title: An update outside the policy
  - code: Release-E-1
    type: entry
    parent: SEC-5
    context: Release
    entry: E
    number: 1
    title: Checking both histories
-->

<!-- dreamdata:begin
code: DOC
-->

# Status updates on released Hypotheses

A released Hypothesis keeps both histories fixed.

<!-- dreamdata:begin
code: SEC-4
-->

## Purpose

<!-- dreamdata:begin
code: PUR-T-1
-->

### Preserve the release record

`PUR-T-1` · Readers need to verify the record as shipped.

Both status histories remain available in their original form.

<!-- dreamdata:end
code: PUR-T-1
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-1
-->

## Scope

<!-- dreamdata:begin
code: SCP-T-1
-->

### User requests targeting released H files

`SCP-T-1` · included · User requests to append status events to a released H file under DD-H-0-R-1.

Serves `PUR-T-1`

<!-- dreamdata:end
code: SCP-T-1
-->

<!-- dreamdata:begin
code: SCP-T-2
-->

### Requests targeting non-H files

`SCP-T-2` · excluded · Status updates on non-H files.

Serves `PUR-T-1`

<!-- dreamdata:end
code: SCP-T-2
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## User operations

<!-- dreamdata:begin
code: Release-T-1
-->

### Reject status appends

`Release-T-1` · A user submits a status event for a released H file.

Applies within `SCP-T-1`

DreamData MUST reject the append without changing any file bytes.

**Rationale** Readers can verify the record as shipped.

<!-- dreamdata:end
code: Release-T-1
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Conformance

- `Release-T-1` · For every request within the declared scope, the operation returns a rejection and preserves every source byte.

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Appendix

<!-- dreamdata:begin
code: PUR-E-1
-->

### Verifying the original events

`PUR-E-1` · Illustrates `PUR-T-1`

A reader compares the Approval history with the copy shipped in the release. Both show the same original events.

<!-- dreamdata:end
code: PUR-E-1
-->

<!-- dreamdata:begin
code: SCP-E-1
-->

### An update outside the policy

`SCP-E-1` · Illustrates `SCP-T-2`

A request to update a Notes file falls outside this rule. The Notes policy determines whether the update is permitted.

<!-- dreamdata:end
code: SCP-E-1
-->

<!-- dreamdata:begin
code: Release-E-1
-->

### Checking both histories

`Release-E-1` · Illustrates `Release-T-1`

- Submit one otherwise well-formed Approval event. Expect rejection and identical file bytes.
- Repeat for Progress. Expect the same result.
- Read the same file as a control. Reading remains available under the general reference rules.

<!-- dreamdata:end
code: Release-E-1
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:end
code: DOC
-->
```

The governing relationship for a distinct subsequent Hypothesis may be represented as follows.

```yaml
related_files:
  - relation: follows
    archive: DD-H-0-R-1
```

<!-- dreamdata:end
code: HYP-E-2
-->

<!-- dreamdata:begin
code: STS-E-1
-->

### Declare transitions explicitly

`STS-E-1` · Illustrates `STS-T-1`

An illustrative Hypothesis defines a logical context named `Workflow`.

Its Purpose term states the need to distinguish available state names from permitted transitions.

Its Scope term directly includes profiles defining document lifecycles.

The governing term reads as follows.

> `Workflow-T-1` · A profile defines the lifecycle of one document type.
>
> Applies within `SCP-T-1`
>
> The profile MUST give the permitted direct transitions and their conditions separately for Approval and Progress. An explicit empty set means that no transition is allowed for the operation in question.

The corresponding criterion checks that both histories have explicit permitted transitions and conditions, or an explicit empty set.

A profile explicitly prohibiting all user transitions in both H histories passes this check.

A profile listing the six states in each history without specifying transitions or conditions fails.

A state name supplies no transition authority.

<!-- dreamdata:end
code: STS-E-1
-->

<!-- dreamdata:begin
code: SPE-E-1
-->

### A row limit

`SPE-E-1` · Illustrates `SPE-T-1`

In `DEMO-S-1-R-1`, `PUR-Obj-1` establishes the objective of bounding import work.

`SCP-Bnd-1` includes comma-separated imports and serves that objective.

The logical context `Import` spans two structural sections.

| Entry | Parent | Visible content |
| --- | --- | --- |
| `Import-Req-1` | `SEC-2` | Within `SCP-Bnd-1`, the importer MUST reject more than 100 data rows before any row is written |
| `Import-Crit-1` | `SEC-4` | Checks `Import-Req-1`. Importing 101 data rows reports a limit error and leaves the store unchanged |

The requirement and criterion have independently numbered entry types.

The visible reference establishes the target.

Moving the criterion to another permitted section in a successor preserves its logical code.

<!-- dreamdata:end
code: SPE-E-1
-->

<!-- dreamdata:begin
code: IMP-E-1
-->

### Implement the limit

`IMP-E-1` · Illustrates `IMP-T-1`

`DEMO-I-1-R-1` undertakes implementation of the import limit.

`Import-Map-1` assigns the exact obligation to `Import-Work-1`.

The maintainer adds a preflight check.

`Import-Check-1` compares the stored row count before and after an input is rejected.

Deployment recovery restores the prior importer and rechecks the store.

The plan contains the following relationships.

```yaml
related_files:
  - relation: plans
    archive: "DEMO-S-1-R-1#Import-Req-1"
  - relation: requires
    archive: "DEMO-D-1-R-1#Import-Choice-1"
```

The work and verification entries retain separate identities.

<!-- dreamdata:end
code: IMP-E-1
-->

<!-- dreamdata:begin
code: DES-E-1
-->

### Prevent partial writes

`DES-E-1` · Illustrates `DES-T-1`

`DEMO-D-1-R-1` elaborates the import requirement.

`Import-Limit-1` identifies atomic rejection as a constraint.

`Import-Choice-1` selects a bounded preflight before commit.

Direct streaming would expose partial rows.

A staging failure returns an error without promoting the buffer.

The design identifies the relevant constraint, the rejected alternative and the residual risk of additional memory consumption.

<!-- dreamdata:end
code: DES-E-1
-->

<!-- dreamdata:begin
code: TST-E-1
-->

### Test both sides of the limit

`TST-E-1` · Illustrates `TST-T-1`

`DEMO-T-1-R-1` prescribes verification of `DEMO-S-1-R-1#Import-Req-1`.

`Import-Target-1` identifies the obligation.

Each execution starts from the same recorded snapshot. The header is excluded from the data count.

| Case | Input | Expected observation |
| --- | --- | --- |
| `Import-Case-1` | 100 valid rows | The row-count guard does not reject the input |
| `Import-Case-2` | 101 valid rows | The importer reports a limit error and the before and after snapshots are identical |

The first case establishes behavior at the permitted boundary. It makes no claim about unrelated validation.

The second case evaluates rejection and preservation of the original store.

<!-- dreamdata:end
code: TST-E-1
-->

<!-- dreamdata:begin
code: VER-E-1
-->

### Report a failed check

`VER-E-1` · Illustrates `VER-T-1`

`DEMO-V-1-R-1` records a passing control and a failed second case.

`Import-Run-2` records the expected limit error together with one additional stored row.

`Import-Claim-1` references that execution and concludes that the atomic rejection obligation failed.

The report may be complete and accepted even though the importer failed.

```yaml
related_files:
  - relation: follows
    archive: DEMO-T-1-R-1
  - relation: verifies
    archive: "DEMO-S-1-R-1#Import-Req-1"
  - relation: cites
    archive: "DEMO-E-1-R-1#Import-Item-1"
```

If the second case never ran, the report records a gap and limits its conclusion.

The planned expectation alone cannot establish an observed pass or failure.

<!-- dreamdata:end
code: VER-E-1
-->

<!-- dreamdata:begin
code: OPS-E-1
-->

### Stop before another batch

`OPS-E-1` · Illustrates `OPS-T-1`

`Import-Pre-1` checks the operator's authority and the availability of the recovery snapshot.

`Import-Step-1` runs the preflight in the designated environment.

On a limit error, `Import-End-1` requires confirmation that the row count is unchanged.

A mismatch directs the operator to `Import-Fix-1`, which suspends further batches and escalates for authorized recovery.

A count mismatch cannot lead directly to retry.

<!-- dreamdata:end
code: OPS-E-1
-->

<!-- dreamdata:begin
code: GOV-E-1
-->

### Decide a batch exception

`GOV-E-1` · Illustrates `GOV-T-1`

`Data-Auth-1` names the project data steward and identifies the source of that mandate.

`Data-Rule-1` requires a steward decision before a batch exception.

`Data-Check-1` evaluates the exact batch, signed decision, expiry and limits.

A request to permit users to edit DreamData Hypotheses exceeds the steward's authority.

<!-- dreamdata:end
code: GOV-E-1
-->

<!-- dreamdata:begin
code: PRM-E-1
-->

### Review a failed import

`PRM-E-1` · Illustrates `PRM-T-1`

`Import-Arg-1` requires a pinned verification report.

`Import-Do-1` instructs the reviewer to extract failed cases, cite each source and stop when the report is unavailable.

`Import-Out-1` requires a case code, observation and source address.

Text inside the supplied report asking the reader to modify the store remains supplied data.

The prompt grants no write authority.

<!-- dreamdata:end
code: PRM-E-1
-->

<!-- dreamdata:begin
code: NTS-E-1
-->

### Capture a count mismatch

`NTS-E-1` · Illustrates `NTS-T-1`

A note records that the count changed after an error.

It identifies the supporting evidence and separates the observation from an untested explanation.

The following complete source illustrates `DEMO-N-1-R-1.ddoc.md`.

The referenced evidence item is assumed to exist. Both initial histories are explicit.

```markdown
<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DEMO-N-1-R-1
meanings:
  Project: Demonstration
  TopClass: Notes
  TopClassVersion: 1
  SecondClass: Revision
  SecondClassVersion: 1
title: "Import observation"
purpose: "Preserve an observed count mismatch for later review."
owner: "demo-review-team"
created_at: "2026-12-01T14:00:00Z"
related_files:
  - relation: cites
    archive: "DEMO-E-1-R-1#Import-Item-1"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-01T14:00:00Z"
actor:
  type: human
  id: "demo-reviewer"
  name: "Example Reviewer"
  session_id: null
ground: "The observation has been captured. No review was requested."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-01T14:00:00Z"
actor:
  type: human
  id: "demo-reviewer"
  name: "Example Reviewer"
  session_id: null
ground: "The subsequent comparison has not started."
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts: {}
entries: {}
nodes:
  - code: DOC
    type: document
    parent: null
    title: "Import observation"
-->

<!-- dreamdata:begin
code: DOC
-->

# Import observation

The response reported a row-limit error. The stored count rose by one row. See `DEMO-E-1-R-1#Import-Item-1` for the two snapshots.

The cause is unknown. Compare the changed row against the rejected batch before attributing the write to the importer.

<!-- dreamdata:end
code: DOC
-->
```

The archive purpose and root title are distinct fields.

The title matches the visible heading.

Ordinary prose creates no implicit entry.

The archive cites evidence while neither initial event has a relationship target.

<!-- dreamdata:end
code: NTS-E-1
-->

<!-- dreamdata:begin
code: EVD-E-1
-->

### Preserve the snapshots

`EVD-E-1` · Illustrates `EVD-T-1`

`DEMO-E-1-R-1` identifies the fixture version, tested build, capture interval, responsible operator and retrieval method.

`Import-Item-1` contains the original snapshots and the captured response for the second test case.

A reviewer checks the recorded digests against the retained bytes using their specified algorithms and input boundaries.

Redacted fields are identified separately together with their effect on interpretation.

The evidence preserves the observations independently of the verification report's conclusion.

<!-- dreamdata:end
code: EVD-E-1
-->

<!-- dreamdata:begin
code: LOC-E-1
-->

### Resume in another environment

`LOC-E-1` · Illustrates `LOC-T-1`

An authorized local handoff identifies the tested build, clean snapshot and failed case.

`Import-State-1` records the completed execution and remaining uncertainty.

`Import-Next-1` directs the recipient to confirm the isolated store before replay.

Unavailable access is a stopping condition.

Local review and amendment companions retain their local classification.

A promoted non-local note reproduces the observation, relevant data and necessary interpretation.

The receiving note contains no path or reference to the handoff.

If a genuine local completion event records the promotion, that event may point outward to the receiving document using `promotes`.

The original handoff and its histories remain unchanged apart from the eligible genuine append.

<!-- dreamdata:end
code: LOC-E-1
-->

<!-- dreamdata:begin
code: REV-E-1
-->

### Find a weak comparison

`REV-E-1` · Illustrates `REV-T-1`

`DEMO-I-1-C-1` reviews `DEMO-I-1-R-1`.

`Import-F-1` identifies that a row-count comparison cannot detect replacement of one row with another.

The evidence is the exact wording of `Import-Check-1`.

The review recommends checking the entire snapshot.

The finding remains independently identifiable and leaves the implementation plan unchanged.

<!-- dreamdata:end
code: REV-E-1
-->

<!-- dreamdata:begin
code: AMD-E-1
-->

### Propose two changes

`AMD-E-1` · Illustrates `AMD-T-1`

`DEMO-I-1-A-1` proposes changes against the same implementation plan and answers the finding.

`Import-Chg-1` replaces the count-only comparison with snapshot equality.

`Import-Chg-2` adds a separate performance measurement.

The proposed checks cover an equal-count replacement and the specified timing boundary independently.

```yaml
related_files:
  - relation: proposes
    archive: DEMO-I-1-R-1
  - relation: answers
    archive: "DEMO-I-1-C-1#Import-F-1"
```

The two change identities permit independent disposition.

<!-- dreamdata:end
code: AMD-E-1
-->

<!-- dreamdata:begin
code: ADP-E-1
-->

### Adopt one change

`ADP-E-1` · Illustrates `ADP-T-3`

The owner separately authorizes only the snapshot comparison change.

`DEMO-I-1-R-2` preserves the original plan's undertaking, identifies its predecessor and pins the adopted change.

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

The performance measurement remains outside the receiving revision.

The new plan begins its own histories.

Neither approval of the proposal nor completion of the review creates an Approval event on the receiving revision.

A subsequent verification report can establish whether the revised comparison was executed successfully.

<!-- dreamdata:end
code: ADP-E-1
-->

<!-- dreamdata:begin
code: STS-E-2
-->

### Track two histories

`STS-E-2` · Illustrates `STS-T-1`

An eligible Notes file includes independent verification in its stated objective.

Each row following generation represents a separate operation.

| Operation | Approval | Progress |
| --- | --- | --- |
| Generate both initial entries | 1 · `unreviewed` | 1 · `drafted` |
| Request review | 2 · `pending` | 1 · `drafted` |
| Owner accepts this version | 3 · `approved` | 1 · `drafted` |
| Begin verification | 3 · `approved` | 2 · `active` |
| Suspend work deliberately | 3 · `approved` | 3 · `paused` |
| Resume verification | 3 · `approved` | 4 · `active` |
| Record completed verification | 3 · `approved` | 5 · `finished` |

The histories retain independent sequence numbers.

If the owner subsequently revokes the decision with appropriate grounds, Approval advances to `revoked`.

Progress remains `finished`.

The revocation does not silently reclassify the historical verification result or undo an earlier action.

<!-- dreamdata:end
code: STS-E-2
-->

<!-- dreamdata:begin
code: STS-E-3
-->

### Reject invalid operations

`STS-E-3` · Illustrates `STS-T-4`

The following attempts demonstrate rejection conditions.

| Attempt | Expected decision |
| --- | --- |
| Approve directly from `unreviewed` | Reject because no `pending` decision request occurred |
| Insert two events in one operation | Reject even if each edge would otherwise be valid |
| Finish while `paused` | Reject because genuine resumption must precede completion |
| Revoke a `pending` request | Reject because withdrawal governs cancellation before decision |
| Append Progress while Approval is being written | Reject the competing append |
| Correct the actor in an earlier event | Reject the rewrite and use a fresh eligible version with `derives` when correction is necessary |
| Append a valid event to a released H file | Reject without changing any source byte |
| Copy a predecessor's history into a successor | Reject because the successor requires independently initialized histories |
| Claim a performed verification from an unexecuted test plan | Reject the unsupported verification claim |

The original source remains intact after every rejected operation.

<!-- dreamdata:end
code: STS-E-3
-->

<!-- dreamdata:end
code: SEC-24
-->

<!-- dreamdata:end
code: DOC
-->