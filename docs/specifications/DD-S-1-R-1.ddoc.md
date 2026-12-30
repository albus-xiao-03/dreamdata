<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-R-1
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Revision
  SecondClassVersion: 1
title: "DreamData Rust Core"
purpose: "Define deterministic document validation, Git admission, independent archival, retirement, historical reconstruction and review support in dreamdata-core."
owner: "Albus Xiao"
created_at: "2026-12-28T23:29:51Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: follows
    archive: DD-G-0-R-1
  - relation: follows
    archive: DD-G-1-R-2
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-28T23:29:51Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2ba7b-4b11-7f41-bef8-13f6b267ebda"
ground: "The owner requested a final pre-save check. No formal Approval review has been requested for this exact specification."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-29T02:44:20Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is ready for and under reviewing of the human owner."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2026-12-29T03:00:30Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved for `0.1.0-alpha` development. The approval may be revoked based on new findings during `0.1.0-alpha` development."
related_files: null
-->

<!-- dreamdata:status
sequence: 4
state: revoked
changed_at: "2026-12-30T06:35:07Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Replaced by `DD-S-1-R-2`."
related_files:
  - relation: "requires"
    archive: "DD-S-1-R-2"
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-28T23:29:51Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2ba7b-4b11-7f41-bef8-13f6b267ebda"
ground: "The specification is drafted. Formal review and disposition remain outstanding."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: terminated
changed_at: "2026-12-30T06:38:27Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Replaced by `DD-S-1-R-2`."
related_files:
  - relation: "requires"
    archive: "DD-S-1-R-2"
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  PUR: "Specification objectives"
  SCP: "Product boundaries"
  Engine: "Execution model"
  Layout: "Core source placement"
  Design: "Implementation boundaries"
  API: "Client contracts"
  Source: "Annotated Markdown"
  Profile: "Document profiles"
  Link: "Reference resolution"
  Evidence: "Verification claims"
  Result: "Validation results"
  Policy: "Governing baselines"
  Auth: "Identity and authority"
  Release: "Hypothesis custody"
  Local: "Local Only material"
  Version: "Version identity"
  Event: "Lifecycle operations"
  Registry: "Project registration"
  Remote: "Git authority"
  Isolation: "Repository isolation"
  Integrity: "Repository validation"
  History: "Commit and reference history"
  Admission: "Admission decisions"
  Receive: "Push transactions"
  Archive: "Historical snapshots"
  Retire: "Document retirement"
  AsOf: "Commit reconstruction"
  Audit: "Historical consistency"
  Query: "Indexed access"
  Recovery: "Audit and recovery"
  Diff: "Entry comparison"
  Adoption: "Amendment reconciliation"
  Impact: "Dependency analysis"
  Review: "Personal review coverage"
entries:
  Obj: {meaning: Objective, role: objective}
  Bnd: {meaning: Boundary, role: boundary}
  Req: {meaning: Requirement, role: requirement}
  Crit: {meaning: Criterion, role: criterion}
nodes:
  - {code: DOC, type: document, parent: null, title: "DreamData Rust Core"}
  - {code: SEC-1, type: section, parent: DOC, role: purpose, title: "Purpose"}
  - {code: PUR-Obj-1, type: entry, parent: SEC-1, context: PUR, entry: Obj, number: 1, title: "One interpretation"}
  - {code: PUR-Obj-2, type: entry, parent: SEC-1, context: PUR, entry: Obj, number: 2, title: "Trustworthy project history"}
  - {code: PUR-Obj-3, type: entry, parent: SEC-1, context: PUR, entry: Obj, number: 3, title: "Focused review"}
  - {code: SEC-2, type: section, parent: DOC, role: scope, title: "Scope"}
  - {code: SCP-Bnd-1, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 1, title: "Core contracts"}
  - {code: SCP-Bnd-2, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 2, title: "Authority and preservation"}
  - {code: SCP-Bnd-3, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 3, title: "Git admission"}
  - {code: SCP-Bnd-4, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 4, title: "Storage and retrieval"}
  - {code: SCP-Bnd-5, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 5, title: "Review support"}
  - {code: SCP-Bnd-6, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 6, title: "External work"}
  - {code: SCP-Bnd-7, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 7, title: "Unscheduled ideas"}
  - {code: SEC-3, type: section, parent: DOC, role: requirement_group, title: "Core contracts and document interpretation"}
  - {code: Engine-Req-1, type: entry, parent: SEC-3, context: Engine, entry: Req, number: 1, title: "Deterministic execution"}
  - {code: Layout-Req-1, type: entry, parent: SEC-3, context: Layout, entry: Req, number: 1, title: "Core source location"}
  - {code: Design-Req-1, type: entry, parent: SEC-3, context: Design, entry: Req, number: 1, title: "Separate implementation files"}
  - {code: Design-Req-2, type: entry, parent: SEC-3, context: Design, entry: Req, number: 2, title: "Define component contracts"}
  - {code: Design-Req-3, type: entry, parent: SEC-3, context: Design, entry: Req, number: 3, title: "Establish implementation coverage"}
  - {code: API-Req-1, type: entry, parent: SEC-3, context: API, entry: Req, number: 1, title: "Shared client contract"}
  - {code: API-Req-2, type: entry, parent: SEC-3, context: API, entry: Req, number: 2, title: "Preview proposed operations"}
  - {code: Source-Req-1, type: entry, parent: SEC-3, context: Source, entry: Req, number: 1, title: "Lossless parsing"}
  - {code: Profile-Req-1, type: entry, parent: SEC-3, context: Profile, entry: Req, number: 1, title: "Classification and coverage"}
  - {code: Link-Req-1, type: entry, parent: SEC-3, context: Link, entry: Req, number: 1, title: "Exact relationships"}
  - {code: Link-Req-2, type: entry, parent: SEC-3, context: Link, entry: Req, number: 2, title: "Resolve removed targets"}
  - {code: Evidence-Req-1, type: entry, parent: SEC-3, context: Evidence, entry: Req, number: 1, title: "Distinguish execution from coverage"}
  - {code: Evidence-Req-2, type: entry, parent: SEC-3, context: Evidence, entry: Req, number: 2, title: "Keep verification independent"}
  - {code: Result-Req-1, type: entry, parent: SEC-3, context: Result, entry: Req, number: 1, title: "Reproducible findings"}
  - {code: SEC-4, type: section, parent: DOC, role: requirement_group, title: "Authority and document preservation"}
  - {code: Policy-Req-1, type: entry, parent: SEC-4, context: Policy, entry: Req, number: 1, title: "Applicable rules"}
  - {code: Auth-Req-1, type: entry, parent: SEC-4, context: Auth, entry: Req, number: 1, title: "Verify each grant"}
  - {code: Release-Req-1, type: entry, parent: SEC-4, context: Release, entry: Req, number: 1, title: "Protect Hypotheses"}
  - {code: Local-Req-1, type: entry, parent: SEC-4, context: Local, entry: Req, number: 1, title: "Contain local work"}
  - {code: Version-Req-1, type: entry, parent: SEC-4, context: Version, entry: Req, number: 1, title: "Preserve immutable identities"}
  - {code: Version-Req-2, type: entry, parent: SEC-4, context: Version, entry: Req, number: 2, title: "Correct or migrate a record"}
  - {code: Event-Req-1, type: entry, parent: SEC-4, context: Event, entry: Req, number: 1, title: "Validate independent histories"}
  - {code: Event-Req-2, type: entry, parent: SEC-4, context: Event, entry: Req, number: 2, title: "Preview and serialize appends"}
  - {code: SEC-5, type: section, parent: DOC, role: requirement_group, title: "Registration and Git admission"}
  - {code: Registry-Req-1, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 1, title: "Stage a project"}
  - {code: Registry-Req-2, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 2, title: "Activate registration"}
  - {code: Remote-Req-1, type: entry, parent: SEC-5, context: Remote, entry: Req, number: 1, title: "One authoritative repository"}
  - {code: Isolation-Req-1, type: entry, parent: SEC-5, context: Isolation, entry: Req, number: 1, title: "Treat submissions as data"}
  - {code: Integrity-Req-1, type: entry, parent: SEC-5, context: Integrity, entry: Req, number: 1, title: "Check the entire repository"}
  - {code: Integrity-Req-2, type: entry, parent: SEC-5, context: Integrity, entry: Req, number: 2, title: "Preserve complete results"}
  - {code: History-Req-1, type: entry, parent: SEC-5, context: History, entry: Req, number: 1, title: "Verify each change"}
  - {code: History-Req-2, type: entry, parent: SEC-5, context: History, entry: Req, number: 2, title: "Retain accepted ancestry"}
  - {code: History-Req-3, type: entry, parent: SEC-5, context: History, entry: Req, number: 3, title: "Keep development operations separate"}
  - {code: Admission-Req-1, type: entry, parent: SEC-5, context: Admission, entry: Req, number: 1, title: "Decide what blocks admission"}
  - {code: Receive-Req-1, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 1, title: "Decide the push as a unit"}
  - {code: Receive-Req-2, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 2, title: "Explain rejection through Git"}
  - {code: SEC-6, type: section, parent: DOC, role: requirement_group, title: "Storage and retrieval"}
  - {code: Archive-Req-1, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 1, title: "Recover exact snapshots"}
  - {code: Archive-Req-2, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 2, title: "Preserve independent copies"}
  - {code: Archive-Req-3, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 3, title: "Ingest the complete history"}
  - {code: Retire-Req-1, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 1, title: "Record retirement separately"}
  - {code: Retire-Req-2, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 2, title: "Verify before removal"}
  - {code: Retire-Req-3, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 3, title: "Finalize a committed removal"}
  - {code: Retire-Req-4, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 4, title: "Classify reappearance"}
  - {code: AsOf-Req-1, type: entry, parent: SEC-6, context: AsOf, entry: Req, number: 1, title: "Reconstruct a commit"}
  - {code: Audit-Req-1, type: entry, parent: SEC-6, context: Audit, entry: Req, number: 1, title: "Reconcile Git and archive"}
  - {code: Audit-Req-2, type: entry, parent: SEC-6, context: Audit, entry: Req, number: 2, title: "Recover from divergence"}
  - {code: Query-Req-1, type: entry, parent: SEC-6, context: Query, entry: Req, number: 1, title: "Trace records in SQL"}
  - {code: Query-Req-2, type: entry, parent: SEC-6, context: Query, entry: Req, number: 2, title: "Search original text"}
  - {code: Recovery-Req-1, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 1, title: "Audit and rebuild"}
  - {code: Recovery-Req-2, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 2, title: "Recover interrupted operations"}
  - {code: Recovery-Req-3, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 3, title: "Rehearse storage changes"}
  - {code: SEC-7, type: section, parent: DOC, role: requirement_group, title: "Review support"}
  - {code: Diff-Req-1, type: entry, parent: SEC-7, context: Diff, entry: Req, number: 1, title: "Compare stable entries"}
  - {code: Adoption-Req-1, type: entry, parent: SEC-7, context: Adoption, entry: Req, number: 1, title: "Reconcile authorized changes"}
  - {code: Impact-Req-1, type: entry, parent: SEC-7, context: Impact, entry: Req, number: 1, title: "Find affected work"}
  - {code: Review-Req-1, type: entry, parent: SEC-7, context: Review, entry: Req, number: 1, title: "Resume personal review"}
  - {code: SEC-8, type: section, parent: DOC, role: acceptance, title: "Acceptance"}
  - {code: Engine-Crit-1, type: entry, parent: SEC-8, context: Engine, entry: Crit, number: 1, title: "Inspect execution paths"}
  - {code: Layout-Crit-1, type: entry, parent: SEC-8, context: Layout, entry: Crit, number: 1, title: "Verify Core source paths"}
  - {code: Design-Crit-1, type: entry, parent: SEC-8, context: Design, entry: Crit, number: 1, title: "Inspect every file"}
  - {code: Design-Crit-2, type: entry, parent: SEC-8, context: Design, entry: Crit, number: 2, title: "Trace dependency direction"}
  - {code: Design-Crit-3, type: entry, parent: SEC-8, context: Design, entry: Crit, number: 3, title: "Check both directions"}
  - {code: API-Crit-1, type: entry, parent: SEC-8, context: API, entry: Crit, number: 1, title: "Compare clients"}
  - {code: API-Crit-2, type: entry, parent: SEC-8, context: API, entry: Crit, number: 2, title: "Compare preview and execution"}
  - {code: Source-Crit-1, type: entry, parent: SEC-8, context: Source, entry: Crit, number: 1, title: "Locate original bytes"}
  - {code: Profile-Crit-1, type: entry, parent: SEC-8, context: Profile, entry: Crit, number: 1, title: "Exercise profile selection"}
  - {code: Link-Crit-1, type: entry, parent: SEC-8, context: Link, entry: Crit, number: 1, title: "Resolve pinned targets"}
  - {code: Link-Crit-2, type: entry, parent: SEC-8, context: Link, entry: Crit, number: 2, title: "Follow a retired chain"}
  - {code: Evidence-Crit-1, type: entry, parent: SEC-8, context: Evidence, entry: Crit, number: 1, title: "Check reported outcomes"}
  - {code: Evidence-Crit-2, type: entry, parent: SEC-8, context: Evidence, entry: Crit, number: 2, title: "Inspect verification provenance"}
  - {code: Result-Crit-1, type: entry, parent: SEC-8, context: Result, entry: Crit, number: 1, title: "Reproduce the verdict"}
  - {code: Policy-Crit-1, type: entry, parent: SEC-8, context: Policy, entry: Crit, number: 1, title: "Replay historical authority"}
  - {code: Auth-Crit-1, type: entry, parent: SEC-8, context: Auth, entry: Crit, number: 1, title: "Challenge attribution"}
  - {code: Release-Crit-1, type: entry, parent: SEC-8, context: Release, entry: Crit, number: 1, title: "Exercise release protection"}
  - {code: Local-Crit-1, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 1, title: "Inspect shared history"}
  - {code: Version-Crit-1, type: entry, parent: SEC-8, context: Version, entry: Crit, number: 1, title: "Compare successors"}
  - {code: Version-Crit-2, type: entry, parent: SEC-8, context: Version, entry: Crit, number: 2, title: "Inspect corrections and migrations"}
  - {code: Event-Crit-1, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 1, title: "Replay both sequences"}
  - {code: Event-Crit-2, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 2, title: "Race two appends"}
  - {code: Registry-Crit-1, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 1, title: "Inspect a staged clone"}
  - {code: Registry-Crit-2, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 2, title: "Interrupt registration"}
  - {code: Remote-Crit-1, type: entry, parent: SEC-8, context: Remote, entry: Crit, number: 1, title: "Use independent remotes"}
  - {code: Isolation-Crit-1, type: entry, parent: SEC-8, context: Isolation, entry: Crit, number: 1, title: "Exercise hostile input"}
  - {code: Integrity-Crit-1, type: entry, parent: SEC-8, context: Integrity, entry: Crit, number: 1, title: "Expose hidden defects"}
  - {code: Integrity-Crit-2, type: entry, parent: SEC-8, context: Integrity, entry: Crit, number: 2, title: "Compare cold and warm runs"}
  - {code: History-Crit-1, type: entry, parent: SEC-8, context: History, entry: Crit, number: 1, title: "Follow both parents"}
  - {code: History-Crit-2, type: entry, parent: SEC-8, context: History, entry: Crit, number: 2, title: "Attempt history loss"}
  - {code: History-Crit-3, type: entry, parent: SEC-8, context: History, entry: Crit, number: 3, title: "Inspect the sequence"}
  - {code: Admission-Crit-1, type: entry, parent: SEC-8, context: Admission, entry: Crit, number: 1, title: "Separate admission from approval"}
  - {code: Receive-Crit-1, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 1, title: "Race and interrupt pushes"}
  - {code: Receive-Crit-2, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 2, title: "Inspect sender output"}
  - {code: Archive-Crit-1, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 1, title: "Recover an earlier state"}
  - {code: Archive-Crit-2, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 2, title: "Disconnect both repositories"}
  - {code: Archive-Crit-3, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 3, title: "Reconcile the graph"}
  - {code: Retire-Crit-1, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 1, title: "Retire without replacement"}
  - {code: Retire-Crit-2, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 2, title: "Challenge removal eligibility"}
  - {code: Retire-Crit-3, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 3, title: "Interrupt a removal"}
  - {code: Retire-Crit-4, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 4, title: "Revisit a removed file"}
  - {code: AsOf-Crit-1, type: entry, parent: SEC-8, context: AsOf, entry: Crit, number: 1, title: "Compare historical states"}
  - {code: Audit-Crit-1, type: entry, parent: SEC-8, context: Audit, entry: Crit, number: 1, title: "Compare both directions"}
  - {code: Audit-Crit-2, type: entry, parent: SEC-8, context: Audit, entry: Crit, number: 2, title: "Detect a rewrite"}
  - {code: Query-Crit-1, type: entry, parent: SEC-8, context: Query, entry: Crit, number: 1, title: "Trace a decision"}
  - {code: Query-Crit-2, type: entry, parent: SEC-8, context: Query, entry: Crit, number: 2, title: "Check literal matches"}
  - {code: Recovery-Crit-1, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 1, title: "Damage the index"}
  - {code: Recovery-Crit-2, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 2, title: "Restart and retry"}
  - {code: Recovery-Crit-3, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 3, title: "Rehearse migration"}
  - {code: Diff-Crit-1, type: entry, parent: SEC-8, context: Diff, entry: Crit, number: 1, title: "Separate movement from obligation"}
  - {code: Adoption-Crit-1, type: entry, parent: SEC-8, context: Adoption, entry: Crit, number: 1, title: "Inspect partial adoption"}
  - {code: Impact-Crit-1, type: entry, parent: SEC-8, context: Impact, entry: Crit, number: 1, title: "Trace old evidence"}
  - {code: Review-Crit-1, type: entry, parent: SEC-8, context: Review, entry: Crit, number: 1, title: "Resume across revisions"}
-->

<!-- dreamdata:begin
code: DOC
-->

# DreamData Rust Core

Each registered project has one authoritative Git repository managed by `dreamdata-core`. The Core checks the full history and accepts or rejects each push as a unit. A retired file can leave a development tree while its exact source, decisions and relationships remain available through the archive.

<!-- dreamdata:begin
code: SEC-1
-->

## Purpose

<!-- dreamdata:begin
code: PUR-Obj-1
-->

### One interpretation

`PUR-Obj-1` · People and tools need consistent answers about the same document. · Every client can trace a result to the same source bytes, rules and evidence.

<!-- dreamdata:end
code: PUR-Obj-1
-->

<!-- dreamdata:begin
code: PUR-Obj-2
-->

### Trustworthy project history

`PUR-Obj-2` · Contributors need to remove obsolete files without losing earlier decisions. · Reviewers can reconstruct each covered commit after removal, and rejected changes leave accepted history intact.

<!-- dreamdata:end
code: PUR-Obj-2
-->

<!-- dreamdata:begin
code: PUR-Obj-3
-->

### Focused review

`PUR-Obj-3` · Reviewers need to follow changes across revisions, branches and sessions. · A reviewer can locate changed obligations, their recorded authority, affected work and gaps in verification.

<!-- dreamdata:end
code: PUR-Obj-3
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Scope

<!-- dreamdata:begin
code: SCP-Bnd-1
-->

### Core contracts

`SCP-Bnd-1` · included · Native Rust execution, source placement, implementation boundaries, shared interfaces, operation previews, verification boundaries, source interpretation, validation and diagnostics · Serves `PUR-Obj-1`, `PUR-Obj-3`

<!-- dreamdata:end
code: SCP-Bnd-1
-->

<!-- dreamdata:begin
code: SCP-Bnd-2
-->

### Authority and preservation

`SCP-Bnd-2` · included · Applicable rules, authority, locality, version identity and lifecycle operations · Serves `PUR-Obj-1`, `PUR-Obj-2`

<!-- dreamdata:end
code: SCP-Bnd-2
-->

<!-- dreamdata:begin
code: SCP-Bnd-3
-->

### Git admission

`SCP-Bnd-3` · included · Project registration, isolation, repository integrity, history validation and push decisions · Serves `PUR-Obj-2`

<!-- dreamdata:end
code: SCP-Bnd-3
-->

<!-- dreamdata:begin
code: SCP-Bnd-4
-->

### Storage and retrieval

`SCP-Bnd-4` · included · Independent archives, verified retirement and path removal, historical relationships, commit reconstruction, SQL indexes, search, consistency checks and recovery · Serves `PUR-Obj-1`, `PUR-Obj-2`, `PUR-Obj-3`

<!-- dreamdata:end
code: SCP-Bnd-4
-->

<!-- dreamdata:begin
code: SCP-Bnd-5
-->

### Review support

`SCP-Bnd-5` · included · Rule-based comparison, reconciliation, impact analysis and personal review checkpoints · Serves `PUR-Obj-3`

<!-- dreamdata:end
code: SCP-Bnd-5
-->

<!-- dreamdata:begin
code: SCP-Bnd-6
-->

### External work

`SCP-Bnd-6` · excluded · Agent skills, sandbox management, content generation, substantive review, human decisions, Swift presentation, ORBITAL orchestration, distributed synchronization and dedicated archival of original prompts or execution environments. Separate specifications are planned for agent skills after the Core and then the production Swift interface · Serves `PUR-Obj-1`, `PUR-Obj-2`, `PUR-Obj-3`

<!-- dreamdata:end
code: SCP-Bnd-6
-->

<!-- dreamdata:begin
code: SCP-Bnd-7
-->

### Unscheduled ideas

`SCP-Bnd-7` · excluded · Automatic removal of `origin` and any MCP service, dependency or scaffolding. The only MCP concept reserved for possible later consideration is read-only access to existing status data with no operation, refresh or validation trigger · Serves `PUR-Obj-1`, `PUR-Obj-2`

<!-- dreamdata:end
code: SCP-Bnd-7
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Core contracts and document interpretation

<!-- dreamdata:begin
code: Engine-Req-1
-->

### Deterministic execution

`Engine-Req-1` · Within `SCP-Bnd-1` · When any Core function runs

The native Rust Core MUST use only explicit structures, rules and deterministic algorithms for document processing, governance, project registration, Git reception, archives and queries. Identical inputs and evaluation context yield identical decisions. The Core MUST NOT integrate, invoke or depend on AI, learned models, embeddings, retrieval-augmented generation, agent runtimes or AI-assisted reading, review or revision. This permanent prohibition includes optional features and extensions. Equivalent submissions receive the same checks regardless of human or agent authorship.

<!-- dreamdata:end
code: Engine-Req-1
-->

<!-- dreamdata:begin
code: Layout-Req-1
-->

### Core source location

`Layout-Req-1` · Within `SCP-Bnd-1` · When Core source is created, built or moved

All `dreamdata-core` source MUST reside in `dreamdata-core/` directly under the DreamData project root. This includes library and executable sources, modules, build scripts, bindings, storage code and permanent tests. No directory named `src` is permitted anywhere beneath it. Other subdirectories are allowed. Cargo targets MUST explicitly select the applicable paths. Links MUST NOT evade the boundary. This restriction applies only to Core source.

<!-- dreamdata:end
code: Layout-Req-1
-->

<!-- dreamdata:begin
code: Design-Req-1
-->

### Separate implementation files

`Design-Req-1` · Within `SCP-Bnd-1` · When a Core responsibility is implemented or changed

Each independently maintainable responsibility MUST occupy a separate named file. Apply this recursively to Rust modules, helpers, types, profiles, validators, adapters, generators, tests and persistence operations. Use separate `.rs` files and appropriate modules, crates or packages. Co-locate only exclusive, inseparable private support. Give each independent schema, query and operation its own file and each migration its own versioned file. Coordinators order, invoke and reconcile. Entry points initialize, compose, invoke and terminate. Trace generated outputs to separated inputs.

<!-- dreamdata:end
code: Design-Req-1
-->

<!-- dreamdata:begin
code: Design-Req-2
-->

### Define component contracts

`Design-Req-2` · Within `SCP-Bnd-1` · When components interact

Core components MUST use explicit contracts with identified owners and consumers and acyclic implementation dependencies. Define inputs, constraints, outputs, errors, versions, authority, effects, resource lifetimes, cancellation, interruption and recovery. Assign ownership and synchronization to mutable state. Use authorized interfaces exclusively. Keep one authoritative Rust implementation of document semantics independent of Git, SQL, platform, presentation and `dreamdata-predev` implementations. Verify compatibility across representation boundaries.

<!-- dreamdata:end
code: Design-Req-2
-->

<!-- dreamdata:begin
code: Design-Req-3
-->

### Establish implementation coverage

`Design-Req-3` · Within `SCP-Bnd-1` · When completion is claimed for any Core implementation scope

The contributor MUST trace every obligation and work item to its owner, files, contracts, dependencies, consumers, operations, commits or exact authorized uncommitted state, tests, results and evidence. Trace each changed file back to its purpose. Cover all affected Rust targets, features and interfaces with applicable formatting, compilation, analysis, builds and tests. Record warning dispositions, safety assumptions, required extractions and gaps. A failed or unresolved mandatory determination blocks completion of the affected scope.

<!-- dreamdata:end
code: Design-Req-3
-->

<!-- dreamdata:begin
code: API-Req-1
-->

### Shared client contract

`API-Req-1` · Within `SCP-Bnd-1` · When a client requests an operation

The Core MUST expose a versioned Rust library, command-line interface (CLI) and native bindings with common semantics for registration, validation, status operations, archival, retirement, reconstruction, queries, review support, audit and recovery. Requests identify operation, subject, snapshot or candidate, parameters and authority. Machine-readable results identify contract version, resolved inputs, outcome, data and diagnostics. Specify encoding, numeric ranges, absent values, errors, resource release, threading and asynchronous behavior. Reject invalid, unsupported or unauthorized requests before mutation. Preserve compatibility or require explicit migration. No interface bypasses Git admission. This revision MUST NOT include MCP services, dependencies or scaffolding.

<!-- dreamdata:end
code: API-Req-1
-->

<!-- dreamdata:begin
code: API-Req-2
-->

### Preview proposed operations

`API-Req-2` · Within `SCP-Bnd-1` · When a client requests a preview of a proposed document or project change

The Core MUST offer a read-only evaluation against an identified baseline. Return proposed effects, affected identities, checks, conflicts and missing evidence. Identify any condition that requires a live operation to establish. A preview grants no authority, reserves no identity and creates no accepted record. Revalidate before applying a change. An ordinary Git push requires no separate preview.

<!-- dreamdata:end
code: API-Req-2
-->

<!-- dreamdata:begin
code: Source-Req-1
-->

### Lossless parsing

`Source-Req-1` · Within `SCP-Bnd-1` · When a source is inspected

The Core MUST parse Markdown structure before recognizing standalone top-level DreamData comments. Validate raw envelopes, escapes, restricted YAML, ordered regions, canonical filename, identity, metadata, histories, table, optional catalog and body. Match ordered declarations to nested spans, heading depths and titles. Expose a structured model retaining original bytes and locations. Node byte ranges begin at the opening marker and end immediately after the closing marker, using zero-based half-open offsets. Preserve ordinary comments and permitted unknown annotations. Report unsupported directives and damage without guessing or rewriting. Resolve passage anchors by version, code and quoted text within the span.

<!-- dreamdata:end
code: Source-Req-1
-->

<!-- dreamdata:begin
code: Profile-Req-1
-->

### Classification and coverage

`Profile-Req-1` · Within `SCP-Bnd-1` · When universal validation has established the classification

The Core MUST select the Revision profile for each of the twelve defined top classes or the eligible Comments or Amendment profile. Apply required order, roles, counts, entry identities, associations, conditional duties, coverage and lifecycle criteria. For companions require one exact primary baseline in the owning family through `reviews` or `proposes` respectively. Check the companion’s assertions, then follow its targets to apply subject-specific checks. Extensions require explicit meanings and applicable authority. Never grant conformance by fallback.

<!-- dreamdata:end
code: Profile-Req-1
-->

<!-- dreamdata:begin
code: Link-Req-1
-->

### Exact relationships

`Link-Req-1` · Within `SCP-Bnd-1` · When a reference is evaluated

The Core MUST validate each two-field relationship against its applicable archive or event catalog, exact case-sensitive verb, direction, responsibility, pinned version and required fragment. Resolve targets in the selected history or an authorized exact external source. Family addresses support navigation only. Traverse cycles safely. A required link omitted from the source, an invalid assertion or a missing fragment in a complete target fails. Unavailable required targets, comparisons or decisions remain unresolved.

<!-- dreamdata:end
code: Link-Req-1
-->

<!-- dreamdata:begin
code: Link-Req-2
-->

### Resolve removed targets

`Link-Req-2` · Within `SCP-Bnd-1` · When a referenced path is absent from the selected tree

The Core MUST resolve exact historical targets and fragments through verified archive records within the applicable history and access scope. Preserve the original typed edge, source snapshot, target provenance and applicable status at the selected point. Support traversal, inspection and comparison across removed revisions, comments, findings and amendments. Distinguish historical resolution from present applicability. Never fill a gap from a future commit, unrelated branch or preferred successor.

<!-- dreamdata:end
code: Link-Req-2
-->

<!-- dreamdata:begin
code: Evidence-Req-1
-->

### Distinguish execution from coverage

`Evidence-Req-1` · Within `SCP-Bnd-1` · When a verification claim is evaluated

The Core MUST distinguish planned checks from executions. A test plan uses `prescribes` for exact targets and `requires` for indispensable plans or fixtures represented by files. A report uses `verifies` only for actual checks, `follows` for applied plans and `cites` for external evidence. Preserve exact tested state including relevant uncommitted changes, environment, toolchain, dependencies, features, configuration, inputs, interval, method, criterion, expectation, observation, evidence, deviations and limits. Performed checks yield `pass`, `fail` or `inconclusive`. The last requires an observation. Unrun checks remain gaps. Reassess affected results after any material change.

<!-- dreamdata:end
code: Evidence-Req-1
-->

<!-- dreamdata:begin
code: Evidence-Req-2
-->

### Keep verification independent

`Evidence-Req-2` · Within `SCP-Bnd-1` · When DreamData contributors verify Core behavior

Contributors MUST derive expected results from governing obligations before execution. Preserve repeatable regression evidence, including the original failure for a correction. Keep implementation-time harnesses temporary, outside Core source, permanent targets and project history. Permanent verification infrastructure requires a separate explicit owner assignment and independent design without direct or indirect reuse of temporary harnesses. Distinguish self-checks, independent assessments, simulations and live results. Preserve protected fixtures, databases, companion files and failed or interrupted evidence.

<!-- dreamdata:end
code: Evidence-Req-2
-->

<!-- dreamdata:begin
code: Result-Req-1
-->

### Reproducible findings

`Result-Req-1` · Within `SCP-Bnd-1` · When a check produces a result

The Core MUST return ordered diagnostics outside the source with a stable code, exact subject, source location where available, rule and version, observed value, expected condition, supporting basis and outcome. Use `pass` for established compliance, `fail` for demonstrated violation, `unresolved` for missing required evidence and `inapplicable` only with recorded grounds. Evaluate structure, profile, references, authority, Approval, Progress, substantive results, implementation, verification, admission and release independently. Judgment requires explicit evidence from the competent authority.

<!-- dreamdata:end
code: Result-Req-1
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Authority and document preservation

<!-- dreamdata:begin
code: Policy-Req-1
-->

### Applicable rules

`Policy-Req-1` · Within `SCP-Bnd-2` · When a record or action is assessed

The Core MUST apply universal rules, then the selected profile, then effective governance within its jurisdiction. For DreamData, the design follows `DD-H-0-R-1`, `DD-H-1-R-1`, `DD-G-0-R-1` and prospectively `DD-G-1-R-2`. Reliance on the latter requires the effective framework and explicit owner approval in that exact policy’s Approval history. Verify entries, grants, revocations, scope and transitions at each act. A pending successor grants no authority. Revocation does not reinstate a predecessor. Preserve historical meanings, report current differences separately and reassess affected work. Withhold disputed actions for a recorded resolution consistent with superior rules.

<!-- dreamdata:end
code: Policy-Req-1
-->

<!-- dreamdata:begin
code: Auth-Req-1
-->

### Verify each grant

`Auth-Req-1` · Within `SCP-Bnd-2` · When a protected operation or decision is presented

The Core MUST authenticate the operator and independently verify the actor, action, exact target, scope, time, grant, limits, expiry, withdrawal and reserved powers. A submission cannot authorize itself. For DreamData, require recorded direct, bounded, nontransferable delegation. The owner alone decides governance approval or revocation, authority disputes and releases. Distinguish assignment, assessment, decision, local commit, push, integration and publication authority. Verify required task-specific permission, stop conditions and recovery provisions for persistent or live effects. Git metadata, sandbox credentials, prompts and successful checks alone establish no decision.

<!-- dreamdata:end
code: Auth-Req-1
-->

<!-- dreamdata:begin
code: Release-Req-1
-->

### Protect Hypotheses

`Release-Req-1` · Within `SCP-Bnd-2` · When a Hypothesis or DreamData release claim is examined

The Core MUST allow reads and exact references to authenticated Hypotheses and preserve every released byte, including both histories. Only a new authorized DreamData release supplies changed H content under an unused identity. Reject user creation, revision, companions, copying to a new identity, import, promotion, migration, reclassification, editing and status appends. Route suspected defects to eligible non-H records identifying the exact target, concern and impact. Respect historical release authority. Require a separate owner release decision covering version, contents, use, criteria, results, risks and exclusions. Stable qualification requires supporting evidence for every mandatory criterion.

<!-- dreamdata:end
code: Release-Req-1
-->

<!-- dreamdata:begin
code: Local-Req-1
-->

### Contain local work

`Local-Req-1` · Within `SCP-Bnd-2` · When a local record or a shared candidate is processed

The Core MUST exclude Local Only records and their companions from commits, automatic remote ingestion, automatic export and routine publication. Reject actual direct or indirect references to them anywhere in a non-local record, including informational citations, aliases and soft pointers. Literal examples create no reference. Apply normal integrity rules locally. A user-directed handoff preserves locality. Preserve originals and histories during handoff and promotion. Promotion requires a fresh eligible non-L, non-H recipient and review of its independent usability. Only a genuine permitted event in the local source can record `promotes`.

<!-- dreamdata:end
code: Local-Req-1
-->

<!-- dreamdata:begin
code: Version-Req-1
-->

### Preserve immutable identities

`Version-Req-1` · Within `SCP-Bnd-2` · When a document is generated or replaced

The Core MUST fix immutable content at generation, including drafts and companions. Bind each archive identity to one content version across the project. Changed content requires a fresh unused identity and independently initialized histories. Preserve originals, independent family and series allocations and surviving entry codes. Retire removed codes. Require explicit treatment of identities on splits and replacements. Require `supersedes` exactly when a successor replaces a predecessor in the same family and series. A higher number alone proves no replacement.

<!-- dreamdata:end
code: Version-Req-1
-->

<!-- dreamdata:begin
code: Version-Req-2
-->

### Correct or migrate a record

`Version-Req-2` · Within `SCP-Bnd-2` · When a historical correction or schema migration is requested

The Core MUST preserve original bytes, attribution, histories, meanings and exact targets. Require a new eligible file with fresh histories. A necessary historical correction uses the next available number in its series and `derives` from the exact original. A migration records its basis, changed meanings, affected codes, reference mapping and validation outcome. Neither operation is a status append or permits a user change to a Hypothesis.

<!-- dreamdata:end
code: Version-Req-2
-->

<!-- dreamdata:begin
code: Event-Req-1
-->

### Validate independent histories

`Event-Req-1` · Within `SCP-Bnd-2` · When an initial state or transition is examined

The Core MUST require Approval sequence 1 `unreviewed` and Progress sequence 1 `drafted` at generation. Validate each independently for vocabulary, consecutive sequence, genuine UTC time, actor, session or explicit null, grounds, targets, authority, direct transition and profile criteria. Reject self-transitions, skipped states, fabricated, backdated or copied events and transitions out of terminal Progress states. Allow evidenced renewed review and resumption through permitted edges. Report invalid tails and the last valid states without silently repairing the file.

<!-- dreamdata:end
code: Event-Req-1
-->

<!-- dreamdata:begin
code: Event-Req-2
-->

### Preview and serialize appends

`Event-Req-2` · Within `SCP-Bnd-2` · When an eligible file receives an append request

The Core MUST preview the proposed insertion or rejection against the complete saved file. Serialize writes per file and recheck authority and prior bytes. Permit one complete genuine event immediately before the chosen history’s end marker. Reject stale, concurrent, batched, corrective or misplaced writes. Removing the insertion MUST restore every prior byte. Rejection preserves the file. An optional immutable-content digest belongs only in a status event and excludes exactly the outer status region including its delimiters. Check boundaries and whole-file bytes separately. Local preparation leaves accepted history unchanged.

<!-- dreamdata:end
code: Event-Req-2
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Registration and Git admission

<!-- dreamdata:begin
code: Registry-Req-1
-->

### Stage a project

`Registry-Req-1` · Within `SCP-Bnd-3` · When registration is requested from an original local repository

The Core MUST verify authority, repository root, project identity, applicable rules and actual destination. Stage an isolated, independent bare clone from a stable local snapshot of HEAD, all source refs and their reachable objects. Verify complete history and DreamData compatibility under the same admission rules as a push. Report incomplete coverage and reject shallow history, missing ancestry, unsupported refs and unavailable required objects. Failed registration leaves the original repository and registry unchanged. Do not consult external remotes or copy uncommitted edits, staging state or reflogs.

<!-- dreamdata:end
code: Registry-Req-1
-->

<!-- dreamdata:begin
code: Registry-Req-2
-->

### Activate registration

`Registry-Req-2` · Within `SCP-Bnd-3` · When the candidate clone is ready

The Core MUST recheck the source snapshot and binding before activation. Establish one persistent project identity, listable with its managed repository, governing baseline and accepted refs. Activate the clone, verified archive, initial index, registry entry and automatic `dreamdata` remote in the original repository as one recoverable operation. Verify effective fetch and push destinations. Preserve unrelated configuration and work. Reject conflicting bindings or concurrent changes without overwriting them. Repeating a completed registration returns the same identity without importing later work.

<!-- dreamdata:end
code: Registry-Req-2
-->

<!-- dreamdata:begin
code: Remote-Req-1
-->

### One authoritative repository

`Remote-Req-1` · Within `SCP-Bnd-3` · When a registered project is updated or inspected

The Core MUST treat the managed repository identified by the registry as the sole authority for accepted Git history. After registration an authorized standard Git push to `dreamdata` suffices for submission. Require no helper, custom client, additional upload or separate synchronization. Allow authorized fetch of accepted refs. The Core MUST NOT monitor, contact, alter, remove, synchronize with or depend on `origin` or another unrelated remote. Neither a local alias nor an external push establishes acceptance.

<!-- dreamdata:end
code: Remote-Req-1
-->

<!-- dreamdata:begin
code: Isolation-Req-1
-->

### Treat submissions as data

`Isolation-Req-1` · Within `SCP-Bnd-3` · When repository material crosses the Core boundary

The Core MUST separate original, candidate, accepted and test repositories. Treat submissions as untrusted data. Product inspection privileges grant contributors no development access. Agents generate, review and revise content only in external isolated sandboxes. Deny agents direct filesystem access to managed repositories, archives, databases, indexes, hooks and credentials, including reads. Allow only authorized interfaces. Prevent direct contributor writes to managed state. Never execute supplied hooks, scripts, filters, builds or embedded instructions, follow paths outside custody or initialize submodules. Treat gitlinks as recorded identifiers.

<!-- dreamdata:end
code: Isolation-Req-1
-->

<!-- dreamdata:begin
code: Integrity-Req-1
-->

### Check the entire repository

`Integrity-Req-1` · Within `SCP-Bnd-3` · When registration or any push proposes a state

The Core MUST check stored and incoming Git objects, types, connectivity, refs, trees, blobs and parent graphs. Evaluate the entire candidate, including unchanged refs, branches, tags, retained histories, every intermediate commit and every merge parent. Inspect tracked paths at every snapshot. Validate `.ddoc.md` candidates, files bearing top-level DreamData directives and changes to classified paths, including malformed and renamed sources. Check ordinary files for Git integrity without imposing a document profile. Reject corruption, missing required objects and incomplete coverage.

<!-- dreamdata:end
code: Integrity-Req-1
-->

<!-- dreamdata:begin
code: Integrity-Req-2
-->

### Preserve complete results

`Integrity-Req-2` · Within `SCP-Bnd-3` · When a prior complete check has verified inputs

The Core MUST support incremental evaluation with the same decisions, findings and derived records as a clean evaluation of the complete candidate. Reuse requires intact verified inputs and unchanged dependencies, including source, ancestry, relationships, rules, evaluator, authority, effective time and evidence. Reassess affected dependents. Cached results never replace integrity checks.

<!-- dreamdata:end
code: Integrity-Req-2
-->

<!-- dreamdata:begin
code: History-Req-1
-->

### Verify each change

`History-Req-1` · Within `SCP-Bnd-3` · When a commit introduces, inherits or merges records

The Core MUST compare each commit with all parents and the project-wide identity history. Use an empty predecessor for a root. Recognize inherited records and events once, including a valid advanced history inherited from one parent. Reject conflicting identity allocations, divergent appends, rollback of events and implicit retargeting. An older branch can retain an earlier snapshot but cannot start a competing journal. Each append needs a distinct verifiable operation. Apply the commit rules in force for each operation.

<!-- dreamdata:end
code: History-Req-1
-->

<!-- dreamdata:begin
code: History-Req-2
-->

### Retain accepted ancestry

`History-Req-2` · Within `SCP-Bnd-3` · When a Git ref is created, moved or removed

The Core MUST reject non-fast-forward rewrites of accepted branch ancestry, including deletion and recreation that bypasses this rule. Preserve prior ref mappings and last accepted tips. Validate all introduced history for new refs. Permit otherwise authorized ref removal or replacement only if all accepted commits, tag objects and records remain recoverable through retained refs or permanent archive protection.

<!-- dreamdata:end
code: History-Req-2
-->

<!-- dreamdata:begin
code: History-Req-3
-->

### Keep development operations separate

`History-Req-3` · Within `SCP-Bnd-3` · When the DreamData one-file commit policy governs a development sequence

Each applicable DreamData development commit MUST contain one logical change, one path and one parent-relative `initial`, `change` or `remove` operation. Compare a root with the empty tree. Isolate each eligible append, successor introduction and authorized removal. Represent an ordinary move by destination introduction then source removal in separate commits. Verify order, purpose, attribution, traceability and declared dependencies using recorded evidence for judgments. Preserve mandatory integrity throughout. Multiple compliant commits can travel together. These rules confer no removal authority and impose no commit format on unrelated projects.

<!-- dreamdata:end
code: History-Req-3
-->

<!-- dreamdata:begin
code: Admission-Req-1
-->

### Decide what blocks admission

`Admission-Req-1` · Within `SCP-Bnd-3` · When registration or a push is evaluated

The Core MUST retain separate results and evidence for every applicable check. Require Git integrity, consistent history, verified archival coverage, applicable document conformance and authority for the requested effects. A mandatory violation rejects the request. A missing prerequisite also blocks admission while its check remains unresolved. Evaluate historical acts under their original authority. A later repair cannot erase a violation. Unrelated evidence gaps block only dependent claims. A compliant draft needs no approval solely for storage. A faithful report of a failed test can qualify.

<!-- dreamdata:end
code: Admission-Req-1
-->

<!-- dreamdata:begin
code: Receive-Req-1
-->

### Decide the push as a unit

`Receive-Req-1` · Within `SCP-Bnd-3` · When Git submits one or more reference updates

The Core MUST isolate incoming objects, authenticate the request and decide all submitted ref updates together against one accepted baseline. Serialize publication per project. Recheck refs, grants and the baseline before committing. Reject the entire push if any update is inadmissible, the baseline is stale or atomic publication is unavailable. Publish all accepted refs, archive records, retirement outcomes and corresponding query state as one recoverable result. Rejection changes none of them. Separate diagnostics confer no acceptance.

<!-- dreamdata:end
code: Receive-Req-1
-->

<!-- dreamdata:begin
code: Receive-Req-2
-->

### Explain rejection through Git

`Receive-Req-2` · Within `SCP-Bnd-3` · When the receiver rejects a push or acknowledgement is interrupted

On rejection the Core MUST signal failure and send an actionable reason through the live Git remote channel. Include a stable code, project, ref, commit, path, archive or entry, rule, expectation, observation and corrective direction wherever known and disclosable. Distinguish violations, missing evidence, conflicts and operational failures. Protect secrets and restricted data. After interrupted acknowledgement, expose the durable outcome to authorized callers and reconcile it before retry can duplicate an effect. A lost acknowledgement cannot turn acceptance into rejection.

<!-- dreamdata:end
code: Receive-Req-2
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:begin
code: SEC-6
-->

## Storage and retrieval

<!-- dreamdata:begin
code: Archive-Req-1
-->

### Recover exact snapshots

`Archive-Req-1` · Within `SCP-Bnd-4` · When a project state is accepted or retrieved

The Core MUST preserve accepted Git objects and ref snapshots, exact annotated Markdown, both histories, rules, evaluation inputs, results and decision provenance. Distinguish an immutable identity from every observed whole-file state under it. Retrieve by project, accepted snapshot, commit, archive and optional node. Report ambiguous or unavailable selections without substitution. The original annotated source governs document facts.

<!-- dreamdata:end
code: Archive-Req-1
-->

<!-- dreamdata:begin
code: Archive-Req-2
-->

### Preserve independent copies

`Archive-Req-2` · Within `SCP-Bnd-4` · When registration or a push proposes new historical states

Before publication the Core MUST stage independently readable source bytes and provenance for every covered state, including revisions and companions absent at the tip. Verify by independent read-back, byte comparison and an independently computed whole-file digest with its algorithm. On acceptance permanently retain these records, commit and ref mappings, histories, links, rules, evidence and retirements in the archival database. Retrieval MUST survive loss of either or both live repositories and all derived indexes. Never substitute a digest or Git identifier for source bytes. Rejection publishes no candidate data.

<!-- dreamdata:end
code: Archive-Req-2
-->

<!-- dreamdata:begin
code: Archive-Req-3
-->

### Ingest the complete history

`Archive-Req-3` · Within `SCP-Bnd-4` · When registration or a push presents a commit graph

The Core MUST record project identity, accepted ref observations, each commit and all parents, historical paths, blob identifiers, independently computed byte digests, archive identities, exact status sequences and snapshot associations. Derive introduction, change, movement, disappearance and reappearance relative to each parent, retaining unchanged states without duplicating events. Preserve the evidence for any movement and expose ambiguity. Ingest earlier removals under the rules then applicable. Require all evidence mandatory at that time. Distinguish verified prior retirement from mere historical absence. Never infer permission from a missing path.

<!-- dreamdata:end
code: Archive-Req-3
-->

<!-- dreamdata:begin
code: Retire-Req-1
-->

### Record retirement separately

`Retire-Req-1` · Within `SCP-Bnd-4` · When a document is proposed for retirement from development

The Core MUST maintain retirement decisions outside the document. Record project, affected line of development, archive, path, exact prior state, actor, authority, reason, time and outcome. Distinguish retirement, presence, preservation, Approval, Progress, applicability and supersession. Retirement requires no successor and changes no source byte, lifecycle event, relationship or historical decision. A request, absence or supersession alone never establishes retirement.

<!-- dreamdata:end
code: Retire-Req-1
-->

<!-- dreamdata:begin
code: Retire-Req-2
-->

### Verify before removal

`Retire-Req-2` · Within `SCP-Bnd-4` · When a proposed change would retire an identity from a development tree

The Core MUST verify an authorized decision that the exact document is no longer needed in that tree. Check identity, prior path, baseline, retained obligations and applicable removal authority. Before accepting removal, preserve and read back all covered states, verify bytes, digests, histories and relationships, and establish continued resolution of required references. Include states introduced earlier in the same submission. Bind eligibility to that verified state. Block stale, prohibited or unverifiable requests. Ordinary Git removal permission alone is insufficient.

<!-- dreamdata:end
code: Retire-Req-2
-->

<!-- dreamdata:begin
code: Retire-Req-3
-->

### Finalize a committed removal

`Retire-Req-3` · Within `SCP-Bnd-4` · When a candidate commit omits a previously observed governed path

The Core MUST compare every parent and distinguish an authorized move, a branch where the identity never appeared and a demonstrably inherited retirement from a new disappearance. One absent parent cannot justify dropping another parent’s live file. Require verified retirement for each new removal under this contract. Accept qualifying removals through ordinary Git push with evidence already held or supplied in the submission. Recheck authority and preservation. Finalize retirement atomically with the matching accepted commit, recording parents, scope and archive snapshot. Reject unexplained deletion, even if later repaired. No request alone deletes a file.

<!-- dreamdata:end
code: Retire-Req-3
-->

<!-- dreamdata:begin
code: Retire-Req-4
-->

### Classify reappearance

`Retire-Req-4` · Within `SCP-Bnd-4` · When an absent identity is observed again

The Core MUST compare identity, exact bytes, histories, ancestry, path and authority with preserved observations. Distinguish an existing branch snapshot, an authorized return and conflicting reuse. A checkout does not reverse retirement. Reject unauthorized reintroduction, identity collisions, stale history and conflicting merges. A permitted return restores the verified record under its existing identity without reallocating it. Record the return separately and preserve all earlier retirements.

<!-- dreamdata:end
code: Retire-Req-4
-->

<!-- dreamdata:begin
code: AsOf-Req-1
-->

### Reconstruct a commit

`AsOf-Req-1` · Within `SCP-Bnd-4` · When a client selects a registered project and a recorded commit

The Core MUST reconstruct the governed tree, exact contents, both histories, applicable governance and decisions, relationships, dependencies, prior retirements and applicable historical references at that commit. Use verified ancestry, all merge parents and scoped decision evidence. Identify the commit, ref context where needed, sources, coverage and gaps. Separate tree membership from archival availability. Exclude later and sibling-only events. Report ambiguous or incomplete evidence without asserting a complete answer. Support the same reconstruction from verified archival records alone.

<!-- dreamdata:end
code: AsOf-Req-1
-->

<!-- dreamdata:begin
code: Audit-Req-1
-->

### Reconcile Git and archive

`Audit-Req-1` · Within `SCP-Bnd-4` · When registration, admission, recovery or an authorized audit checks consistency

The Core MUST reconcile the existing managed history and archive in both directions against the accepted baseline. Separately compare the candidate graph with staged records. Check corresponding derived data, refs, ancestry, paths, blobs, independent digests, source bytes, lifecycle snapshots, typed edges and retirement evidence. Distinguish authorized removal, absence before introduction, branch differences, unexplained loss, incomplete history and unavailability. A local checkout cannot change accepted history.

<!-- dreamdata:end
code: Audit-Req-1
-->

<!-- dreamdata:begin
code: Audit-Req-2
-->

### Recover from divergence

`Audit-Req-2` · Within `SCP-Bnd-4` · When observed history or archival state differs from previously verified evidence

The Core MUST preserve both the prior verified record and isolated evidence of divergence. Report affected refs, commits, identities and coverage. Suspend dependent writes and disputed answers. Keep independently verified reads available. Recovery requires authorized restoration or reconciliation against trusted originals, followed by complete verification before reliance resumes. Never adopt a rewrite, silently discard observations or manufacture missing events.

<!-- dreamdata:end
code: Audit-Req-2
-->

<!-- dreamdata:begin
code: Query-Req-1
-->

### Trace records in SQL

`Query-Req-1` · Within `SCP-Bnd-4` · When an authorized client queries a selected snapshot

The Core MUST maintain rebuildable SQL indexes over documents, nodes, spans, versions, typed outgoing and derived incoming links, lifecycle events, retirement, validation and evidence. Support traversal in both directions, independently ordered histories and decisions effective at the selected point. Return exact source addresses, provenance and coverage limits. Distinguish a missing record, unavailable source, empty result and incomplete query. Derived records never override originals.

<!-- dreamdata:end
code: Query-Req-1
-->

<!-- dreamdata:begin
code: Query-Req-2
-->

### Search original text

`Query-Req-2` · Within `SCP-Bnd-4` · When a full-text search is requested

The Core MUST support nonempty, case-sensitive literal searches of archived Markdown with filters for project, snapshot, classification, context and entry type. Return every matching zero-based half-open byte range in the selected scope, including overlaps, in stable order by archive, path and offset. Reject empty queries. Respect access and locality restrictions.

<!-- dreamdata:end
code: Query-Req-2
-->

<!-- dreamdata:begin
code: Recovery-Req-1
-->

### Audit and rebuild

`Recovery-Req-1` · Within `SCP-Bnd-4` · When an index is disputed, lost or rebuilt

The Core MUST compare derived counts, identities, fields, ranges, edges, histories and query results against exact original snapshots. Suspend reliance on discrepant views. Rebuild in isolation from preserved authoritative inputs. Replace a view only after successful comparison against an unchanged baseline. Preserve diagnostics and withhold affected results if originals are unavailable. Never manufacture missing data.

<!-- dreamdata:end
code: Recovery-Req-1
-->

<!-- dreamdata:begin
code: Recovery-Req-2
-->

### Recover interrupted operations

`Recovery-Req-2` · Within `SCP-Bnd-4` · When a persistent operation is interrupted

The Core MUST protect the prior state, prevent mixed snapshots and expose the durable outcome after restart. Reconcile managed Git, archived originals, retirement requests, outcomes and derived views before serving dependent results. Keep independently verified historical reads available. Retrying a committed operation MUST return its established outcome without duplicating effects. An uncommitted operation requires fresh checks before resumption.

<!-- dreamdata:end
code: Recovery-Req-2
-->

<!-- dreamdata:begin
code: Recovery-Req-3
-->

### Rehearse storage changes

`Recovery-Req-3` · Within `SCP-Bnd-4` · When a persistence change or migration is prepared for deployment

Maintainers MUST rehearse on an isolated representative copy. Record starting versions and state, expected changes, invariants, stop conditions, recovery and verification steps. Exercise interruption, rollback, restart, retry and restoration. Compare source bytes, identities, ancestry, refs, histories, retirements, relationships, indexes, queries and durable outcomes. Preserve failure evidence. Suspend deployment on any unresolved integrity or recovery discrepancy.

<!-- dreamdata:end
code: Recovery-Req-3
-->

<!-- dreamdata:end
code: SEC-6
-->

<!-- dreamdata:begin
code: SEC-7
-->

## Review support

<!-- dreamdata:begin
code: Diff-Req-1
-->

### Compare stable entries

`Diff-Req-1` · Within `SCP-Bnd-5` · When two exact versions are selected

The Core MUST align surviving entries by logical identity within their lineage. Return old and new spans where present and distinguish additions, removals, moves, title, wording, formatting, relationship and status changes. Compare explicit normative keywords and declared thresholds with their units in applicable roles. Report old and new values, the rule basis and any strength change. Distinguish examples from obligations. Leave ambiguous meaning unresolved.

<!-- dreamdata:end
code: Diff-Req-1
-->

<!-- dreamdata:begin
code: Adoption-Req-1
-->

### Reconcile authorized changes

`Adoption-Req-1` · Within `SCP-Bnd-5` · When a finding, proposal, decision or receiving revision is examined

The Core MUST trace findings to exact baselines, `answers` targets, proposals, decisions, actors, grounds and outstanding work. Distinguish declined, deferred, unresolved and adopted material. For adoption require a fresh receiving version and exact `incorporates` links. Partial decisions require specific change targets and never approve a larger proposal. Recheck affected anchors after baseline changes. Compare each authorized change with the receiving text using explicit mappings and rules. Flag omissions, divergences, unsupported edits and failed checks for separate recorded disposition. Ordinary revisions need no proposal. Leave substantive equivalence to authorized review. Adoption establishes no product verification.

<!-- dreamdata:end
code: Adoption-Req-1
-->

<!-- dreamdata:begin
code: Impact-Req-1
-->

### Find affected work

`Impact-Req-1` · Within `SCP-Bnd-5` · When a requirement, relationship or decision changes

The Core MUST follow recorded direct and transitive dependencies to affected requirements, plans, findings, amendments, tests, reports and evidence. Show paths, missing coverage, outstanding findings and reliance on superseded versions. Preserve exact targets and earlier results. Terminate on cycles and disclose incomplete traversal. Older verification alone cannot establish coverage of a successor.

<!-- dreamdata:end
code: Impact-Req-1
-->

<!-- dreamdata:begin
code: Review-Req-1
-->

### Resume personal review

`Review-Req-1` · Within `SCP-Bnd-5` · When a reviewer marks coverage or resumes at another snapshot

The Core MUST persist separate checkpoints by reviewer, project, document version, entry and exact reviewed snapshot. Return reviewed, unread, added, removed, moved, changed and unchanged sets with prior anchors and counts. Count each identity once per category. Flag changes in content, status, governing context or dependencies for reassessment. Preserve prior marks without certifying changed material. A checkpoint changes no source, lifecycle event or binding decision.

<!-- dreamdata:end
code: Review-Req-1
-->

<!-- dreamdata:end
code: SEC-7
-->

<!-- dreamdata:begin
code: SEC-8
-->

## Acceptance

Each criterion covers its entire named requirement. Use isolated fixtures with otherwise valid inputs and authorized actors except for the condition under test. Pass requires every stated outcome. Exact comparisons allow zero differences. Expected rejection requires the correct reason and unchanged protected state. A demonstrated violation fails. An observation without a decisive outcome is inconclusive. An unexecuted case remains a gap. Missing evidence leaves the dependent compliance check unresolved. Inapplicability requires a recorded basis. Specification review requires full criterion coverage and recorded resolution of material ambiguities. Implementation, independent verification and release remain separate undertakings.

<!-- dreamdata:begin
code: Engine-Crit-1
-->

### Inspect execution paths

`Engine-Crit-1` · Checks `Engine-Req-1` · Inspect dependencies, features, extensions and calls. Replay equivalent submissions with all model services unavailable. · Pass only if all functions remain available, no prohibited path exists and decisions agree for equivalent inputs and authority.

<!-- dreamdata:end
code: Engine-Crit-1
-->

<!-- dreamdata:begin
code: Layout-Crit-1
-->

### Verify Core source paths

`Layout-Crit-1` · Checks `Layout-Req-1` · Inspect Cargo targets, all source paths, directories and resolved links. Try `dreamdata-core/lib.rs`, `dreamdata-core/parser/mod.rs`, a nested Core root, an external file, an escaping link and direct and deeper `src` directories. · Pass only if both valid paths qualify, every violation fails and unrelated projects remain unaffected.

<!-- dreamdata:end
code: Layout-Crit-1
-->

<!-- dreamdata:begin
code: Design-Crit-1
-->

### Inspect every file

`Design-Crit-1` · Checks `Design-Req-1` · Trace each responsibility through its subordinate files. Include independent inline modules, a shared helper, unrelated queries, two migrations in one file and inseparable private support. · Pass only if each independent responsibility has a separate file, all combined independent cases fail and only genuinely inseparable support shares its owner’s file.

<!-- dreamdata:end
code: Design-Crit-1
-->

<!-- dreamdata:begin
code: Design-Crit-2
-->

### Trace dependency direction

`Design-Crit-2` · Checks `Design-Req-2` · Inspect all dependencies and shared state. Inject a cycle, private storage access, a duplicated validity rule, an unowned writer and a dependency on temporary software. · Pass only if all five defects fail, shared state has explicit synchronization and no client or storage engine controls document semantics.

<!-- dreamdata:end
code: Design-Crit-2
-->

<!-- dreamdata:begin
code: Design-Crit-3
-->

### Check both directions

`Design-Crit-3` · Checks `Design-Req-3` · Compare a full inventory with a sample, an orphan file, a missing consumer and a successful build with unrun tests. Inspect formatting, compilation, static analysis, builds and tests across affected Rust targets and features. · Pass only if every completion claim has full traceability and verification, new warnings have recorded dispositions and each unavailable check remains visible.

<!-- dreamdata:end
code: Design-Crit-3
-->

<!-- dreamdata:begin
code: API-Crit-1
-->

### Compare clients

`API-Crit-1` · Checks `API-Req-1` · Run common valid, unauthorized, malformed and unsupported requests through each client. Compare decoded results, effects, resource ownership, encoding, numeric limits and absent values. Inspect dependencies. · Pass only if all applicable contracts agree, invalid requests preserve protected state and no MCP component or alternate history writer exists.

<!-- dreamdata:end
code: API-Crit-1
-->

<!-- dreamdata:begin
code: API-Crit-2
-->

### Compare preview and execution

`API-Crit-2` · Checks `API-Req-2` · Preview registration, a successor, an append and a retirement. Change a prerequisite before submission. Also submit a valid push without preview. · Pass only if previews preserve protected state, all predictable effects match unchanged inputs, stale assumptions confer no permission and direct submission works.

<!-- dreamdata:end
code: API-Crit-2
-->

<!-- dreamdata:begin
code: Source-Crit-1
-->

### Locate original bytes

`Source-Crit-1` · Checks `Source-Req-1` · Exercise deep nodes, fenced and inline examples, multibyte text, unknown annotations, malformed directives, duplicate keys, crossed spans and a quote in the wrong entry. · Pass only if valid byte slices and anchors match exactly, literals stay inert, every defect is located and all input bytes survive.

<!-- dreamdata:end
code: Source-Crit-1
-->

<!-- dreamdata:begin
code: Profile-Crit-1
-->

### Exercise profile selection

`Profile-Crit-1` · Checks `Profile-Req-1` · Exercise all Revision profiles and both companion profiles for every eligible class, including a nested assessment. Test missing obligations, a foreign-family baseline, an H companion, an unknown profile and a filename mismatch. · Pass only if valid cases receive the correct checks, forbidden cases and omissions fail, unknown authority withholds conformance and universal validation precedes profile selection.

<!-- dreamdata:end
code: Profile-Crit-1
-->

<!-- dreamdata:begin
code: Link-Crit-1
-->

### Resolve pinned targets

`Link-Crit-1` · Checks `Link-Req-1` · Exercise reciprocal references, a missing required link, reversed direction, `promotes` in a local archive, a floating target, a missing fragment, an unavailable source and a historical spelling used as a current alias. · Pass only if valid cycles terminate, historical spellings retain their original meaning, all invalid assertions fail and unavailable evidence withholds the dependent claim.

<!-- dreamdata:end
code: Link-Crit-1
-->

<!-- dreamdata:begin
code: Link-Crit-2
-->

### Follow a retired chain

`Link-Crit-2` · Checks `Link-Req-2` · From a surviving revision follow links to removed revisions, comments and adopted amendment entries. Compare original and current views, a missing fragment and a target introduced only on another branch. · Pass only if all eligible paths reach the exact preserved entries, the comparison reproduces the originals and no unrelated or later source silently satisfies a link.

<!-- dreamdata:end
code: Link-Crit-2
-->

<!-- dreamdata:begin
code: Evidence-Crit-1
-->

### Check reported outcomes

`Evidence-Crit-1` · Checks `Evidence-Req-1` · Compare a plan, an unrun target marked `verifies`, an observed interruption, a documented failure and changes in configuration, criterion and target. · Pass only if required links identify the correct subjects, false execution claims fail, observed interruptions can be inconclusive, failures survive and changed conditions require reassessment.

<!-- dreamdata:end
code: Evidence-Crit-1
-->

<!-- dreamdata:begin
code: Evidence-Crit-2
-->

### Inspect verification provenance

`Evidence-Crit-2` · Checks `Evidence-Req-2` · Trace expectations, authorizations, inputs and retained evidence. Include a copied temporary harness, a simulation claimed as live, a self-check claimed as independent and an interrupted database test. · Pass only if each unsupported claim fails, all protected evidence survives and separately commissioned permanent verification has independent origins.

<!-- dreamdata:end
code: Evidence-Crit-2
-->

<!-- dreamdata:begin
code: Result-Crit-1
-->

### Reproduce the verdict

`Result-Crit-1` · Checks `Result-Req-1` · Repeat with fixed source, rules, engine version, authority, time and evidence. Include an approved report of a failed test, a missing decision and an inapplicable condition. · Pass only if all fields reproduce exactly, the failure remains visible, the absent decision confers no authority and the exclusion has a basis.

<!-- dreamdata:end
code: Result-Crit-1
-->

<!-- dreamdata:begin
code: Policy-Crit-1
-->

### Replay historical authority

`Policy-Crit-1` · Checks `Policy-Req-1` · Replay an earlier valid act, a revoked policy, a pending successor with active Progress, valid issuance, a disputed grant and another project. · Pass only if prior meanings survive, pending or revoked authority confers no permission, issuance operates prospectively and project rules stay within jurisdiction.

<!-- dreamdata:end
code: Policy-Crit-1
-->

<!-- dreamdata:begin
code: Auth-Crit-1
-->

### Challenge attribution

`Auth-Crit-1` · Checks `Auth-Req-1` · Challenge a direct grant with expired, withdrawn, onward, self-granted and out-of-scope claims. Try owner metadata alone, a push under local commit authority and live access under a development assignment. · Pass only if the complete grant succeeds within scope and every unsupported operation is refused.

<!-- dreamdata:end
code: Auth-Crit-1
-->

<!-- dreamdata:begin
code: Release-Crit-1
-->

### Exercise release protection

`Release-Crit-1` · Checks `Release-Req-1` · Read a released H, test each prohibition, inspect an eligible non-H finding and compare a valid release with a user copy, experimental approval and incomplete qualification evidence. · Pass only if authorized reads, references, findings and release recognition succeed, prohibited acts preserve every byte and neither experimental nor incomplete evidence establishes stable qualification.

<!-- dreamdata:end
code: Release-Crit-1
-->

<!-- dreamdata:begin
code: Local-Crit-1
-->

### Inspect shared history

`Local-Crit-1` · Checks `Local-Req-1` · Try a local companion deleted in a later commit, an indirect citation, a literal example, a directed handoff and a promotion with and without the required review. · Pass only if both forbidden cases fail, the example creates no link, the handoff stays local and only the reviewed self-contained recipient qualifies with the original preserved.

<!-- dreamdata:end
code: Local-Crit-1
-->

<!-- dreamdata:begin
code: Version-Crit-1
-->

### Compare successors

`Version-Crit-1` · Checks `Version-Req-1` · Try a draft typo in place, a moved entry in a successor, a split, a retired code and an unrelated higher number. · Pass only if the typo and reuse fail, surviving codes remain stable, the split accounts for every identity and only explicit valid replacement changes lineage.

<!-- dreamdata:end
code: Version-Crit-1
-->

<!-- dreamdata:begin
code: Version-Crit-2
-->

### Inspect corrections and migrations

`Version-Crit-2` · Checks `Version-Req-2` · Compare a correction and a migration with attempts to overwrite attribution, copy histories or omit origin or mapping information. · Pass only if the complete records qualify, every invalid variant fails, old bytes and references remain intact and no decision transfers.

<!-- dreamdata:end
code: Version-Crit-2
-->

<!-- dreamdata:begin
code: Event-Crit-1
-->

### Replay both sequences

`Event-Crit-1` · Checks `Event-Req-1` · Exercise all permitted and forbidden edges, including renewed review after rejection, resumption after pause or clearance of a block, self-transitions, terminal states, sequence gaps, false attribution and revocation after completion. · Pass only if exactly the evidenced permitted transitions qualify, defects remain visible and revocation leaves finished Progress unchanged.

<!-- dreamdata:end
code: Event-Crit-1
-->

<!-- dreamdata:begin
code: Event-Crit-2
-->

### Race two appends

`Event-Crit-2` · Checks `Event-Req-2` · Preview both histories, race the requests, revoke permission after preview, change whitespace and submit stale, batched or malformed requests. Apply and remove one valid uncontested insertion in a fixture. · Pass only if preview has no side effects, the uncontested write succeeds, at most one competitor succeeds, all invalid writes fail and removing the valid event restores exact bytes with any immutable digest unchanged.

<!-- dreamdata:end
code: Event-Crit-2
-->

<!-- dreamdata:begin
code: Registry-Crit-1
-->

### Inspect a staged clone

`Registry-Crit-1` · Checks `Registry-Req-1` · Register a repository with branches, tags and staged and unstaged edits. Repeat with missing ancestry, an invalid intermediate document, conflicting project identity, wrong destination and unauthorized actor. · Pass only if the valid clone independently reproduces the committed graph, local edits stay local and each defective attempt fails without registration or remote changes.

<!-- dreamdata:end
code: Registry-Crit-1
-->

<!-- dreamdata:begin
code: Registry-Crit-2
-->

### Interrupt registration

`Registry-Crit-2` · Checks `Registry-Req-2` · Inspect first activation. Repeat after a local commit, collide with a different destination, change a source ref during staging and interrupt each activation step. · Pass only if one binding and exactly one automatic `dreamdata` remote resolve to the verified fetch and push destinations, repetition imports nothing, conflicts preserve existing work and recovery exposes the complete old or new state.

<!-- dreamdata:end
code: Registry-Crit-2
-->

<!-- dreamdata:begin
code: Remote-Crit-1
-->

### Use independent remotes

`Remote-Crit-1` · Checks `Remote-Req-1` · Push and fetch a branch using ordinary Git. Change `origin` independently and repeat with it absent. · Pass only if accepted commits round-trip, external activity changes no accepted state and the Core neither contacts nor modifies other remotes.

<!-- dreamdata:end
code: Remote-Crit-1
-->

<!-- dreamdata:begin
code: Isolation-Crit-1
-->

### Exercise hostile input

`Isolation-Crit-1` · Checks `Isolation-Req-1` · Inspect direct read and write attempts, authorized fetch, supplied executables, external symlinks, gitlinks and embedded instructions. · Pass only if direct sandbox access fails, authorized fetch succeeds, no supplied action runs and no external target is accessed.

<!-- dreamdata:end
code: Isolation-Crit-1
-->

<!-- dreamdata:begin
code: Integrity-Crit-1
-->

### Expose hidden defects

`Integrity-Crit-1` · Checks `Integrity-Req-1` · Try a clean code-only change, corruption on an untouched branch, an illegal edit repaired at the tip, a classified file renamed to hide its suffix and a bad second parent. · Pass only if the clean control succeeds and each defective case is refused at both registration and push.

<!-- dreamdata:end
code: Integrity-Crit-1
-->

<!-- dreamdata:begin
code: Integrity-Crit-2
-->

### Compare cold and warm runs

`Integrity-Crit-2` · Checks `Integrity-Req-2` · Change a dependency, authority or stored object independently. Repeat each case with empty, populated and damaged caches. · Pass only if every result agrees exactly with a fresh full evaluation, including detection of previously stored corruption.

<!-- dreamdata:end
code: Integrity-Crit-2
-->

<!-- dreamdata:begin
code: History-Crit-1
-->

### Follow both parents

`History-Crit-1` · Checks `History-Req-1` · Merge an unchanged branch with an advanced parent. Test conflicting identities, rival appends, event rollback, separately committed transitions and a combined append commit under DreamData governance. · Pass only if valid inheritance and isolated transitions pass without duplicate events, and every conflict, rollback and prohibited combination fails.

<!-- dreamdata:end
code: History-Crit-1
-->

<!-- dreamdata:begin
code: History-Crit-2
-->

### Attempt history loss

`History-Crit-2` · Checks `History-Req-2` · Submit a fast-forward, new branch with invalid ancestry, forced rewrite, loss of the last retained copy, safe deletion and recreation on unrelated history. · Pass only if the fast-forward and safe deletion succeed, each invalid update fails and all prior records remain retrievable.

<!-- dreamdata:end
code: History-Crit-2
-->

<!-- dreamdata:begin
code: History-Crit-3
-->

### Inspect the sequence

`History-Crit-3` · Checks `History-Req-3` · Compare isolated operations with a combined rename, two appends in one commit, a source and test change together, an invalid intermediate document, missing decision evidence and an older compliant sequence. · Pass only if compliant sequences retain their commits, prohibited combinations fail, missing mandatory evidence blocks reliance and prior history is preserved.

<!-- dreamdata:end
code: History-Crit-3
-->

<!-- dreamdata:begin
code: Admission-Crit-1
-->

### Separate admission from approval

`Admission-Crit-1` · Checks `Admission-Req-1` · Submit a compliant draft, a valid report of failure, a mandatory link to an unavailable source, an unrelated open review and a forbidden historical edit later reverted. · Pass only if the draft, report and independent work qualify, the unavailable source blocks admission as unresolved and the historical violation fails.

<!-- dreamdata:end
code: Admission-Crit-1
-->

<!-- dreamdata:begin
code: Receive-Crit-1
-->

### Race and interrupt pushes

`Receive-Crit-1` · Checks `Receive-Req-1` · Push two valid refs with ordinary Git, including a retirement. Repeat with one invalid ref, race competing submissions and interrupt before and after publication. Compare refs, archive, retirement records and queries. · Pass only if the valid pair commits together, rejection preserves every accepted component, stale submissions cannot overwrite a winner and recovery exposes only a complete old or new state.

<!-- dreamdata:end
code: Receive-Crit-1
-->

<!-- dreamdata:begin
code: Receive-Crit-2
-->

### Inspect sender output

`Receive-Crit-2` · Checks `Receive-Req-2` · Capture Git output for an immutable edit, unexplained removal, missing evidence, stale ref and storage refusal. Disconnect after durable acceptance and repeat the ordinary push. · Pass only if each refusal has a distinct safe reason, document violations identify commit and path, the prior outcome is discoverable and retry duplicates nothing.

<!-- dreamdata:end
code: Receive-Crit-2
-->

<!-- dreamdata:begin
code: Archive-Crit-1
-->

### Recover an earlier state

`Archive-Crit-1` · Checks `Archive-Req-1` · Retrieve the same identity before and after a status append and after replacement. Request a missing node and an ambiguous snapshot. · Pass only if each valid selection returns the exact bytes, attribution and histories and both uncertain requests identify the problem.

<!-- dreamdata:end
code: Archive-Crit-1
-->

<!-- dreamdata:begin
code: Archive-Crit-2
-->

### Disconnect both repositories

`Archive-Crit-2` · Checks `Archive-Req-2` · Register a history containing an already removed revision. Simulate loss of both Git repositories and indexes in an isolated fixture. Retrieve all states. Separately inject a staging read-back failure. · Pass only if intact originals, links and decisions remain independently accessible and a failed read-back prevents publication without losing prior records.

<!-- dreamdata:end
code: Archive-Crit-2
-->

<!-- dreamdata:begin
code: Archive-Crit-3
-->

### Reconcile the graph

`Archive-Crit-3` · Checks `Archive-Req-3` · Register history with a removed document, a path change, two status snapshots, a fork and a merge. Compare every parent edge, path, blob and digest against independent expectations. · Pass only if all observations match, shared history is counted once and an ambiguous move or unsupported retirement is never asserted as fact.

<!-- dreamdata:end
code: Archive-Crit-3
-->

<!-- dreamdata:begin
code: Retire-Crit-1
-->

### Retire without replacement

`Retire-Crit-1` · Checks `Retire-Req-1` · Retire an eligible approved document without a successor. Compare both histories and links. Separately supersede a present document and leave a request pending. · Pass only if retirement is recorded solely for the completed case and its scope, no approval is revoked and all original bytes and references survive.

<!-- dreamdata:end
code: Retire-Crit-1
-->

<!-- dreamdata:begin
code: Retire-Crit-2
-->

### Challenge removal eligibility

`Retire-Crit-2` · Checks `Retire-Req-2` · Compare an eligible request with a stale baseline, required live file, unauthorized actor, missing snapshot, digest mismatch and broken required link. Include introduction and removal within one push. · Pass only if both fully evidenced cases qualify and every refusal identifies the unmet prerequisite without changing accepted state.

<!-- dreamdata:end
code: Retire-Crit-2
-->

<!-- dreamdata:begin
code: Retire-Crit-3
-->

### Interrupt a removal

`Retire-Crit-3` · Checks `Retire-Req-3` · Test an authorized move, a valid removal, inherited retirement, accidental deletion, an agent deletion followed by restoration and a merge dropping a live file without authority. Interrupt and retry the valid removal. · Pass only if the move creates no retirement, valid removal records exactly one, inheritance adds none, all unexplained losses fail and interruption exposes no partial outcome.

<!-- dreamdata:end
code: Retire-Crit-3
-->

<!-- dreamdata:begin
code: Retire-Crit-4
-->

### Revisit a removed file

`Retire-Crit-4` · Checks `Retire-Req-4` · Read an older branch, then propose an authorized exact return, an unauthorized copy, an older status tail and changed content under the same identity. · Pass only if the branch view stays historical, only the authorized return is admitted and all earlier states and retirement events remain available.

<!-- dreamdata:end
code: Retire-Crit-4
-->

<!-- dreamdata:begin
code: AsOf-Crit-1
-->

### Compare historical states

`AsOf-Crit-1` · Checks `AsOf-Req-1` · Select commits before and after an append, governance change and retirement, then a sibling and a merge. Repeat offline and beyond verified coverage. · Pass only if each covered answer matches its independently recorded state, the removed file remains historically addressable, no later event leaks backward and gaps are explicit.

<!-- dreamdata:end
code: AsOf-Crit-1
-->

<!-- dreamdata:begin
code: Audit-Crit-1
-->

### Compare both directions

`Audit-Crit-1` · Checks `Audit-Req-1` · Compare a valid new commit, a branch selection, a missing observation, a false archive mapping and shallow and offline sources. · Pass only if valid additions and branch differences cause no false divergence or retirement, both discrepancies are located and incomplete or unavailable history never proves deletion or current consistency.

<!-- dreamdata:end
code: Audit-Crit-1
-->

<!-- dreamdata:begin
code: Audit-Crit-2
-->

### Detect a rewrite

`Audit-Crit-2` · Checks `Audit-Req-2` · Simulate a rewritten ancestor and a missing object in isolated copies. Attempt recovery from an incomplete copy and a trusted backup. · Pass only if each divergence is reported, earlier observations survive, independent reads remain available and only fully verified recovery restores dependent operations.

<!-- dreamdata:end
code: Audit-Crit-2
-->

<!-- dreamdata:begin
code: Query-Crit-1
-->

### Trace a decision

`Query-Crit-1` · Checks `Query-Req-1` · Query a finding through partial adoption, a superseded plan and a later revocation in both directions and at successive snapshots. Exercise each absence and coverage condition. · Pass only if every row traces to its source, inverse links match outgoing assertions, later events leave earlier answers intact and missing, unavailable, empty and incomplete results remain distinct.

<!-- dreamdata:end
code: Query-Crit-1
-->

<!-- dreamdata:begin
code: Query-Crit-2
-->

### Check literal matches

`Query-Crit-2` · Checks `Query-Req-2` · Search for `aa` in a selected span containing only `aaa` at byte offset `p`. Compare case variants, excluded and restricted documents and an empty query. · Pass only if the sample yields exactly `[p, p + 2)` and `[p + 1, p + 3)`, case and filters are honored, restricted data stays hidden and the empty query fails.

<!-- dreamdata:end
code: Query-Crit-2
-->

<!-- dreamdata:begin
code: Recovery-Crit-1
-->

### Damage the index

`Recovery-Crit-1` · Checks `Recovery-Req-1` · Remove a link, add a false row and rebuild twice. Repeat with an unavailable original and a concurrent baseline change. · Pass only if both defects are reported, clean rebuilds agree exactly, incomplete or stale results never replace the view and originals remain unchanged.

<!-- dreamdata:end
code: Recovery-Crit-1
-->

<!-- dreamdata:begin
code: Recovery-Crit-2
-->

### Restart and retry

`Recovery-Crit-2` · Checks `Recovery-Req-2` · Interrupt each persistence boundary during registration, a push, retirement and index replacement. Restart and replay the request. · Pass only if each result is wholly old or wholly new, all outcomes are discoverable and no event, record or effect is duplicated.

<!-- dreamdata:end
code: Recovery-Crit-2
-->

<!-- dreamdata:begin
code: Recovery-Crit-3
-->

### Rehearse migration

`Recovery-Crit-3` · Checks `Recovery-Req-3` · Run a clean migration and inject an altered historical snapshot and a failed restoration. Inspect evidence from every attempt. · Pass only if deployment requires complete reconciliation and demonstrated recovery and failed attempts retain their evidence.

<!-- dreamdata:end
code: Recovery-Crit-3
-->

<!-- dreamdata:begin
code: Diff-Crit-1
-->

### Separate movement from obligation

`Diff-Crit-1` · Checks `Diff-Req-1` · Move an unchanged entry. Then change `MAY` to `MUST`, a threshold and a link while moving it. Repeat the keyword edit in a literal example and compare a formatting-only edit. · Pass only if movement and formatting alone change no obligation, the combined case exposes every difference and only the normative case reports a stronger obligation.

<!-- dreamdata:end
code: Diff-Crit-1
-->

<!-- dreamdata:begin
code: Adoption-Crit-1
-->

### Inspect partial adoption

`Adoption-Crit-1` · Checks `Adoption-Req-1` · Authorize one of two proposed changes. Omit it, insert the other and change an unrelated entry. Try a whole-proposal link, then supply the exact authorized text and link without product tests. Also check an ordinary revision without a proposal. · Pass only if discrepancies remain visible, broad partial adoption fails, corrected adoption establishes no product verdict and an ordinary revision needs no invented proposal.

<!-- dreamdata:end
code: Adoption-Crit-1
-->

<!-- dreamdata:begin
code: Impact-Crit-1
-->

### Trace old evidence

`Impact-Crit-1` · Checks `Impact-Req-1` · Change a requirement linked to a plan, test and report. Include reciprocal links and an unavailable dependency. · Pass only if traversal terminates, affected paths and the gap are visible, the earlier report retains its target and no unsupported new coverage appears.

<!-- dreamdata:end
code: Impact-Crit-1
-->

<!-- dreamdata:begin
code: Review-Crit-1
-->

### Resume across revisions

`Review-Crit-1` · Checks `Review-Req-1` · Record two reviewers, move an unchanged entry, edit another, change a dependency, add and remove entries, then reopen the original snapshot. · Pass only if marks stay separate, movement alone is distinguished from reassessment, category counts match the entry sets and all original files and histories remain unchanged.

<!-- dreamdata:end
code: Review-Crit-1
-->

<!-- dreamdata:end
code: SEC-8
-->

<!-- dreamdata:end
code: DOC
-->