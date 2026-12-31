<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-R-3
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Revision
  SecondClassVersion: 3
title: "DreamData Rust Core"
purpose: "Specify how dreamdata-core validates and protects documents, registers projects under exclusive custody, hosts Git, preserves history and recovers shared and Local Only work."
owner: "Albus Xiao"
created_at: "2026-12-31T18:49:16Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: follows
    archive: DD-G-0-R-1
  - relation: follows
    archive: DD-G-1-R-2
  - relation: follows
    archive: "DD-H-0-A-1"
  - relation: follows
    archive: "DD-G-2-R-1"
  - relation: supersedes
    archive: "DD-S-1-R-2"
  - relation: incorporates
    archive: "DD-S-1-A-1"
  - relation: cites
    archive: "DD-S-1-R-2"
  - relation: cites
    archive: "DD-S-1-A-1"
  - relation: cites
    archive: "DD-H-0-A-1"
  - relation: cites
    archive: "DD-G-0-R-1"
  - relation: cites
    archive: "DD-G-2-R-1"
  - relation: references
    archive: "DD-S-1-A-1#SEC-1"
  - relation: references
    archive: "DD-S-1-A-1#SEC-5"
  - relation: references
    archive: "DD-S-1-A-1#Recovery-Chg-1"
  - relation: references
    archive: "DD-S-1-A-1#Recovery-Chg-2"
  - relation: references
    archive: "DD-S-1-A-1#Recovery-Chg-3"
  - relation: references
    archive: "DD-S-1-A-1#Recovery-Chg-4"
  - relation: references
    archive: "DD-S-1-A-1#Registry-Chg-1"
  - relation: references
    archive: "DD-S-1-A-1#Registry-Chg-2"
  - relation: references
    archive: "DD-S-1-A-1#Registry-Chg-3"
  - relation: references
    archive: "DD-S-1-A-1#Local-Chg-1"
  - relation: references
    archive: "DD-S-1-A-1#Local-Chg-2"
  - relation: references
    archive: "DD-S-1-A-1#Local-Chg-3"
  - relation: references
    archive: "DD-G-2-R-1#Trust-Rule-1"
  - relation: references
    archive: "DD-G-2-R-1#Scope-Rule-2"
  - relation: references
    archive: "DD-G-2-R-1#Origin-Rule-1"
  - relation: references
    archive: "DD-G-2-R-1#Origin-Rule-2"
  - relation: references
    archive: "DD-G-2-R-1#Finding-Rule-1"
  - relation: references
    archive: "DD-G-2-R-1#Finding-Rule-2"
  - relation: references
    archive: "DD-G-2-R-1#Admission-Rule-1"
  - relation: references
    archive: "DD-G-2-R-1#Admission-Rule-3"
  - relation: references
    archive: "DD-G-2-R-1#Continuity-Rule-1"
  - relation: references
    archive: "DD-G-2-R-1#Custody-Rule-2"
  - relation: references
    archive: "DD-G-2-R-1#Basis-Rule-3"
  - relation: references
    archive: "DD-G-2-R-1#Basis-Rule-4"
  - relation: references
    archive: DD-H-0-A-1
  - relation: references
    archive: "DD-G-1-R-2#ADM-Rule-1"
  - relation: references
    archive: "DD-G-1-R-2#DB-Rule-3"
  - relation: references
    archive: "DD-H-0-R-1#CHG-T-1"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-2"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-3"
  - relation: references
    archive: "DD-H-0-A-1#Local-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Record-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Record-Chg-2"
  - relation: references
    archive: "DD-H-0-A-1#Record-Chg-3"
  - relation: references
    archive: "DD-H-0-A-1#Protection-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Preservation-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Release-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Release-Chg-2"
  - relation: references
    archive: "DD-G-1-R-2#GIT-Rule-3"
  - relation: references
    archive: "DD-G-1-R-2#GIT-Rule-2"
  - relation: references
    archive: "DD-G-1-R-2#GIT-Rule-4"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-31T18:49:16Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2c9ee-f529-76b2-b5a1-76bd5c6519cd"
ground: "The owner requested a successor specification. Formal Approval review of this exact revision has not begun."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-31T21:11:48.465Z"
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
changed_at: "2026-12-31T21:27:00Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved for `0.1.0-alpha` development. "
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-31T18:49:16Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2c9ee-f529-76b2-b5a1-76bd5c6519cd"
ground: "The revised requirements and acceptance criteria are drafted. Review of the receiving revision remains open."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-31T21:32:05Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The `DreamData` `0.1.0-alpha` specified by `DD-S-1-R-3` is under development. "
related_files: null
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
  Generation: "Candidate and registered document versions"
  Version: "Version identity"
  Event: "Lifecycle operations"
  Service: "Git service lifecycle and custody"
  Transport: "Standard Git client access"
  Access: "Git service permissions and visibility"
  Limit: "Service capacity and admission limits"
  Registry: "Project and repository registration"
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
  - {code: PUR-Obj-4, type: entry, parent: SEC-1, context: PUR, entry: Obj, number: 4, title: "A clear end to authoring"}
  - {code: PUR-Obj-5, type: entry, parent: SEC-1, context: PUR, entry: Obj, number: 5, title: "One Git endpoint"}
  - {code: SEC-2, type: section, parent: DOC, role: scope, title: "Scope"}
  - {code: SCP-Bnd-1, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 1, title: "Core contracts"}
  - {code: SCP-Bnd-2, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 2, title: "Authority and preservation"}
  - {code: SCP-Bnd-3, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 3, title: "Git admission"}
  - {code: SCP-Bnd-8, type: entry, parent: SEC-2, context: SCP, entry: Bnd, number: 8, title: "Native Git service"}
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
  - {code: Policy-Req-2, type: entry, parent: SEC-4, context: Policy, entry: Req, number: 2, title: "Select the generation rule"}
  - {code: Auth-Req-1, type: entry, parent: SEC-4, context: Auth, entry: Req, number: 1, title: "Verify each grant"}
  - {code: Auth-Req-2, type: entry, parent: SEC-4, context: Auth, entry: Req, number: 2, title: "Respect current access to historical records"}
  - {code: Release-Req-1, type: entry, parent: SEC-4, context: Release, entry: Req, number: 1, title: "Protect Hypotheses"}
  - {code: Local-Req-1, type: entry, parent: SEC-4, context: Local, entry: Req, number: 1, title: "Contain local work"}
  - {code: Local-Req-2, type: entry, parent: SEC-4, context: Local, entry: Req, number: 2, title: "Register a local version offline"}
  - {code: Local-Req-3, type: entry, parent: SEC-4, context: Local, entry: Req, number: 3, title: "Open an exceptional local recovery assessment"}
  - {code: Local-Req-4, type: entry, parent: SEC-4, context: Local, entry: Req, number: 4, title: "Establish one trustworthy continuation"}
  - {code: Local-Req-5, type: entry, parent: SEC-4, context: Local, entry: Req, number: 5, title: "Decide and reconcile exceptional recovery"}
  - {code: Generation-Req-1, type: entry, parent: SEC-4, context: Generation, entry: Req, number: 1, title: "Keep unfinished work out of submissions"}
  - {code: Generation-Req-2, type: entry, parent: SEC-4, context: Generation, entry: Req, number: 2, title: "Register and protect in one decision"}
  - {code: Generation-Req-3, type: entry, parent: SEC-4, context: Generation, entry: Req, number: 3, title: "Admit earlier generations without restarting protection"}
  - {code: Generation-Req-4, type: entry, parent: SEC-4, context: Generation, entry: Req, number: 4, title: "Complete self-review before submission"}
  - {code: Version-Req-1, type: entry, parent: SEC-4, context: Version, entry: Req, number: 1, title: "Preserve immutable identities"}
  - {code: Version-Req-2, type: entry, parent: SEC-4, context: Version, entry: Req, number: 2, title: "Correct or migrate a record"}
  - {code: Event-Req-1, type: entry, parent: SEC-4, context: Event, entry: Req, number: 1, title: "Validate independent histories"}
  - {code: Event-Req-2, type: entry, parent: SEC-4, context: Event, entry: Req, number: 2, title: "Preview and serialize appends"}
  - {code: Event-Req-3, type: entry, parent: SEC-4, context: Event, entry: Req, number: 3, title: "Preserve source times and initial events"}
  - {code: Event-Req-4, type: entry, parent: SEC-4, context: Event, entry: Req, number: 4, title: "Evaluate each operation in order"}
  - {code: SEC-9, type: section, parent: DOC, role: requirement_group, title: "Native Git service"}
  - {code: Service-Req-1, type: entry, parent: SEC-9, context: Service, entry: Req, number: 1, title: "Host Git inside the Core service boundary"}
  - {code: Service-Req-2, type: entry, parent: SEC-9, context: Service, entry: Req, number: 2, title: "Start, drain and recover the service"}
  - {code: Service-Req-3, type: entry, parent: SEC-9, context: Service, entry: Req, number: 3, title: "Maintain retained objects safely"}
  - {code: Transport-Req-1, type: entry, parent: SEC-9, context: Transport, entry: Req, number: 1, title: "Use standard Git over HTTPS"}
  - {code: Transport-Req-2, type: entry, parent: SEC-9, context: Transport, entry: Req, number: 2, title: "Control network exposure"}
  - {code: Access-Req-1, type: entry, parent: SEC-9, context: Access, entry: Req, number: 1, title: "Authorize the Git operation"}
  - {code: Access-Req-2, type: entry, parent: SEC-9, context: Access, entry: Req, number: 2, title: "Serve one authorized snapshot"}
  - {code: Limit-Req-1, type: entry, parent: SEC-9, context: Limit, entry: Req, number: 1, title: "Bound concurrent work"}
  - {code: SEC-5, type: section, parent: DOC, role: requirement_group, title: "Registration and Git admission"}
  - {code: Registry-Req-1, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 1, title: "Stage a project"}
  - {code: Registry-Req-2, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 2, title: "Activate registration"}
  - {code: Registry-Req-3, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 3, title: "Ask the operator to close competing applications"}
  - {code: Registry-Req-4, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 4, title: "Exclude competing access throughout registration"}
  - {code: Registry-Req-5, type: entry, parent: SEC-5, context: Registry, entry: Req, number: 5, title: "Reconcile and release registration custody"}
  - {code: Remote-Req-1, type: entry, parent: SEC-5, context: Remote, entry: Req, number: 1, title: "One authoritative repository"}
  - {code: Remote-Req-2, type: entry, parent: SEC-5, context: Remote, entry: Req, number: 2, title: "Close alternative write paths"}
  - {code: Isolation-Req-1, type: entry, parent: SEC-5, context: Isolation, entry: Req, number: 1, title: "Treat submissions as data"}
  - {code: Integrity-Req-1, type: entry, parent: SEC-5, context: Integrity, entry: Req, number: 1, title: "Check the entire repository"}
  - {code: Integrity-Req-2, type: entry, parent: SEC-5, context: Integrity, entry: Req, number: 2, title: "Preserve complete results"}
  - {code: History-Req-1, type: entry, parent: SEC-5, context: History, entry: Req, number: 1, title: "Verify each change"}
  - {code: History-Req-2, type: entry, parent: SEC-5, context: History, entry: Req, number: 2, title: "Retain accepted ancestry"}
  - {code: History-Req-3, type: entry, parent: SEC-5, context: History, entry: Req, number: 3, title: "Keep development operations separate"}
  - {code: History-Req-4, type: entry, parent: SEC-5, context: History, entry: Req, number: 4, title: "Require one linear add per identity"}
  - {code: History-Req-5, type: entry, parent: SEC-5, context: History, entry: Req, number: 5, title: "Distinguish relocation from a second introduction"}
  - {code: Admission-Req-1, type: entry, parent: SEC-5, context: Admission, entry: Req, number: 1, title: "Decide what blocks admission"}
  - {code: Receive-Req-1, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 1, title: "Decide the push as a unit"}
  - {code: Receive-Req-2, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 2, title: "Explain rejection through Git"}
  - {code: Receive-Req-3, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 3, title: "Publish one recoverable snapshot"}
  - {code: Receive-Req-4, type: entry, parent: SEC-5, context: Receive, entry: Req, number: 4, title: "Identify an interrupted submission"}
  - {code: SEC-6, type: section, parent: DOC, role: requirement_group, title: "Storage and retrieval"}
  - {code: Archive-Req-1, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 1, title: "Recover exact snapshots"}
  - {code: Archive-Req-2, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 2, title: "Preserve independent copies"}
  - {code: Archive-Req-3, type: entry, parent: SEC-6, context: Archive, entry: Req, number: 3, title: "Ingest the complete history"}
  - {code: Retire-Req-1, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 1, title: "Record retirement separately"}
  - {code: Retire-Req-2, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 2, title: "Verify before removal"}
  - {code: Retire-Req-3, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 3, title: "Finalize a committed removal"}
  - {code: Retire-Req-4, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 4, title: "Classify reappearance"}
  - {code: Retire-Req-5, type: entry, parent: SEC-6, context: Retire, entry: Req, number: 5, title: "Check the effect on each development tree"}
  - {code: AsOf-Req-1, type: entry, parent: SEC-6, context: AsOf, entry: Req, number: 1, title: "Reconstruct a commit"}
  - {code: Audit-Req-1, type: entry, parent: SEC-6, context: Audit, entry: Req, number: 1, title: "Reconcile Git and archive"}
  - {code: Audit-Req-2, type: entry, parent: SEC-6, context: Audit, entry: Req, number: 2, title: "Recover from divergence"}
  - {code: Query-Req-1, type: entry, parent: SEC-6, context: Query, entry: Req, number: 1, title: "Trace records in SQL"}
  - {code: Query-Req-2, type: entry, parent: SEC-6, context: Query, entry: Req, number: 2, title: "Search original text"}
  - {code: Recovery-Req-1, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 1, title: "Audit and rebuild"}
  - {code: Recovery-Req-2, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 2, title: "Recover interrupted operations"}
  - {code: Recovery-Req-3, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 3, title: "Rehearse storage changes"}
  - {code: Recovery-Req-4, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 4, title: "Configure an additional recovery destination"}
  - {code: Recovery-Req-5, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 5, title: "Create and verify a recovery point"}
  - {code: Recovery-Req-6, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 6, title: "Report protection and handle loss of the destination"}
  - {code: Recovery-Req-7, type: entry, parent: SEC-6, context: Recovery, entry: Req, number: 7, title: "Restore from additional custody"}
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
  - {code: Policy-Crit-2, type: entry, parent: SEC-8, context: Policy, entry: Crit, number: 2, title: "Check the release transition"}
  - {code: Auth-Crit-1, type: entry, parent: SEC-8, context: Auth, entry: Crit, number: 1, title: "Challenge attribution"}
  - {code: Auth-Crit-2, type: entry, parent: SEC-8, context: Auth, entry: Crit, number: 2, title: "Revoke access after archival"}
  - {code: Release-Crit-1, type: entry, parent: SEC-8, context: Release, entry: Crit, number: 1, title: "Exercise release protection"}
  - {code: Local-Crit-1, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 1, title: "Inspect shared history"}
  - {code: Local-Crit-2, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 2, title: "Transfer a registered local record"}
  - {code: Local-Crit-3, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 3, title: "Separate recovery from ordinary handoff"}
  - {code: Local-Crit-4, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 4, title: "Challenge continuity with a copied writer"}
  - {code: Local-Crit-5, type: entry, parent: SEC-8, context: Local, entry: Crit, number: 5, title: "Recover once and test a returning custodian"}
  - {code: Generation-Crit-1, type: entry, parent: SEC-8, context: Generation, entry: Crit, number: 1, title: "Correct one candidate repeatedly"}
  - {code: Generation-Crit-2, type: entry, parent: SEC-8, context: Generation, entry: Crit, number: 2, title: "Locate the first durable acceptance"}
  - {code: Generation-Crit-3, type: entry, parent: SEC-8, context: Generation, entry: Crit, number: 3, title: "Replay historical admission"}
  - {code: Generation-Crit-4, type: entry, parent: SEC-8, context: Generation, entry: Crit, number: 4, title: "Compare the reviewed and submitted sources"}
  - {code: Version-Crit-1, type: entry, parent: SEC-8, context: Version, entry: Crit, number: 1, title: "Compare successors"}
  - {code: Version-Crit-2, type: entry, parent: SEC-8, context: Version, entry: Crit, number: 2, title: "Inspect corrections and migrations"}
  - {code: Event-Crit-1, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 1, title: "Replay both sequences"}
  - {code: Event-Crit-2, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 2, title: "Race two appends"}
  - {code: Event-Crit-3, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 3, title: "Delay acceptance"}
  - {code: Event-Crit-4, type: entry, parent: SEC-8, context: Event, entry: Crit, number: 4, title: "Bind a review request to exact bytes"}
  - {code: Service-Crit-1, type: entry, parent: SEC-8, context: Service, entry: Crit, number: 1, title: "Run on a host without Git"}
  - {code: Service-Crit-2, type: entry, parent: SEC-8, context: Service, entry: Crit, number: 2, title: "Exercise service transitions"}
  - {code: Service-Crit-3, type: entry, parent: SEC-8, context: Service, entry: Crit, number: 3, title: "Maintain a repository during use"}
  - {code: Transport-Crit-1, type: entry, parent: SEC-8, context: Transport, entry: Crit, number: 1, title: "Round-trip with ordinary clients"}
  - {code: Transport-Crit-2, type: entry, parent: SEC-8, context: Transport, entry: Crit, number: 2, title: "Inspect every listener"}
  - {code: Access-Crit-1, type: entry, parent: SEC-8, context: Access, entry: Crit, number: 1, title: "Separate access from decision authority"}
  - {code: Access-Crit-2, type: entry, parent: SEC-8, context: Access, entry: Crit, number: 2, title: "Read during publication"}
  - {code: Limit-Crit-1, type: entry, parent: SEC-8, context: Limit, entry: Crit, number: 1, title: "Exercise each configured maximum"}
  - {code: Registry-Crit-1, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 1, title: "Inspect a staged clone"}
  - {code: Registry-Crit-2, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 2, title: "Interrupt registration"}
  - {code: Registry-Crit-3, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 3, title: "Observe operator preparation"}
  - {code: Registry-Crit-4, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 4, title: "Race acquisition and activation"}
  - {code: Registry-Crit-5, type: entry, parent: SEC-8, context: Registry, entry: Crit, number: 5, title: "Observe release and crash recovery"}
  - {code: Remote-Crit-1, type: entry, parent: SEC-8, context: Remote, entry: Crit, number: 1, title: "Use independent remotes"}
  - {code: Remote-Crit-2, type: entry, parent: SEC-8, context: Remote, entry: Crit, number: 2, title: "Attempt alternate publication"}
  - {code: Isolation-Crit-1, type: entry, parent: SEC-8, context: Isolation, entry: Crit, number: 1, title: "Exercise hostile input"}
  - {code: Integrity-Crit-1, type: entry, parent: SEC-8, context: Integrity, entry: Crit, number: 1, title: "Expose hidden defects"}
  - {code: Integrity-Crit-2, type: entry, parent: SEC-8, context: Integrity, entry: Crit, number: 2, title: "Compare cold and warm runs"}
  - {code: History-Crit-1, type: entry, parent: SEC-8, context: History, entry: Crit, number: 1, title: "Follow both parents"}
  - {code: History-Crit-2, type: entry, parent: SEC-8, context: History, entry: Crit, number: 2, title: "Attempt history loss"}
  - {code: History-Crit-3, type: entry, parent: SEC-8, context: History, entry: Crit, number: 3, title: "Inspect the sequence"}
  - {code: History-Crit-4, type: entry, parent: SEC-8, context: History, entry: Crit, number: 4, title: "Count introductions across all refs"}
  - {code: History-Crit-5, type: entry, parent: SEC-8, context: History, entry: Crit, number: 5, title: "Compare a move with an independent copy"}
  - {code: Admission-Crit-1, type: entry, parent: SEC-8, context: Admission, entry: Crit, number: 1, title: "Separate admission from approval"}
  - {code: Receive-Crit-1, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 1, title: "Race and interrupt pushes"}
  - {code: Receive-Crit-2, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 2, title: "Inspect sender output"}
  - {code: Receive-Crit-3, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 3, title: "Interrupt every publication boundary"}
  - {code: Receive-Crit-4, type: entry, parent: SEC-8, context: Receive, entry: Crit, number: 4, title: "Find a lost result after later work"}
  - {code: Archive-Crit-1, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 1, title: "Recover an earlier state"}
  - {code: Archive-Crit-2, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 2, title: "Disconnect both repositories"}
  - {code: Archive-Crit-3, type: entry, parent: SEC-8, context: Archive, entry: Crit, number: 3, title: "Reconcile the graph"}
  - {code: Retire-Crit-1, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 1, title: "Retire without replacement"}
  - {code: Retire-Crit-2, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 2, title: "Challenge removal eligibility"}
  - {code: Retire-Crit-3, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 3, title: "Interrupt a removal"}
  - {code: Retire-Crit-4, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 4, title: "Revisit a removed file"}
  - {code: Retire-Crit-5, type: entry, parent: SEC-8, context: Retire, entry: Crit, number: 5, title: "Advance a ref without new objects"}
  - {code: AsOf-Crit-1, type: entry, parent: SEC-8, context: AsOf, entry: Crit, number: 1, title: "Compare historical states"}
  - {code: AsOf-Crit-2, type: entry, parent: SEC-8, context: AsOf, entry: Crit, number: 2, title: "Reconstruct a file absent at the first visible tip"}
  - {code: Audit-Crit-1, type: entry, parent: SEC-8, context: Audit, entry: Crit, number: 1, title: "Compare both directions"}
  - {code: Audit-Crit-2, type: entry, parent: SEC-8, context: Audit, entry: Crit, number: 2, title: "Detect a rewrite"}
  - {code: Query-Crit-1, type: entry, parent: SEC-8, context: Query, entry: Crit, number: 1, title: "Trace a decision"}
  - {code: Query-Crit-2, type: entry, parent: SEC-8, context: Query, entry: Crit, number: 2, title: "Check literal matches"}
  - {code: Recovery-Crit-1, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 1, title: "Damage the index"}
  - {code: Recovery-Crit-2, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 2, title: "Restart and retry"}
  - {code: Recovery-Crit-3, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 3, title: "Rehearse migration"}
  - {code: Recovery-Crit-4, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 4, title: "Run with and without a second device"}
  - {code: Recovery-Crit-5, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 5, title: "Verify a backup during publication"}
  - {code: Recovery-Crit-6, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 6, title: "Expose an uncovered interval"}
  - {code: Recovery-Crit-7, type: entry, parent: SEC-8, context: Recovery, entry: Crit, number: 7, title: "Recover without rewinding history"}
  - {code: Diff-Crit-1, type: entry, parent: SEC-8, context: Diff, entry: Crit, number: 1, title: "Separate movement from obligation"}
  - {code: Adoption-Crit-1, type: entry, parent: SEC-8, context: Adoption, entry: Crit, number: 1, title: "Inspect partial adoption"}
  - {code: Impact-Crit-1, type: entry, parent: SEC-8, context: Impact, entry: Crit, number: 1, title: "Trace old evidence"}
  - {code: Review-Crit-1, type: entry, parent: SEC-8, context: Review, entry: Crit, number: 1, title: "Resume across revisions"}
-->

<!-- dreamdata:additional
annotations:
  generating_tools: [Codex]
  external_sources:
    - title: "Retired file archiving discussion"
      uri: "chatgpt-conversation://6b32a3ff-4a0c-83ea-8624-311c0eb2be24"
    - title: "Git HTTP protocol"
      uri: "https://git-scm.com/docs/gitprotocol-http"
    - title: "Git pack protocol"
      uri: "https://git-scm.com/docs/gitprotocol-pack"
-->

<!-- dreamdata:begin
code: DOC
-->

# DreamData Rust Core

`dreamdata-core` hosts each registered project’s Git remote. On acceptance, the Core makes the submitted history, independent archival records and matching query results visible together. A file can leave a development tree while reviewers can still retrieve its exact contents and decisions at any covered commit.

This revision supersedes `DD-S-1-R-2`, whose histories record Approval `revoked` and Progress `terminated`. It incorporates `DD-S-1-A-1` in full. Approval sequence 3 of the amendment records Albus Xiao’s approval for `0.1.0-alpha` development. This revision has its own histories. Existing decisions, plans and reports retain their original targets.

**What changes.** The Core can keep an additional verified copy on independent storage. Ordinary use needs no second device. Mandatory archival and recovery protections apply in either configuration. To register a project, the Core asks the operator to stop competing access, checks the original repository, holds it exclusively and releases it automatically when safe. After loss of a Local Only custodian, a separately authorized recovery can resume writing only on proof of one current, exclusive continuation.

**Amendment coverage.** Each row identifies the approved change, its new requirement and criterion, and any changes to existing entries. The common contract and checks in `DD-S-1-A-1#SEC-1` and `DD-S-1-A-1#SEC-5` apply to all ten pairs through `SEC-8`.

| Approved change | Result | New requirement | New criterion | Existing entries revised |
| --- | --- | --- | --- | --- |
| `DD-S-1-A-1#Recovery-Chg-1` | Optional independent storage | `Recovery-Req-4` | `Recovery-Crit-4` | `SCP-Bnd-4` |
| `DD-S-1-A-1#Recovery-Chg-2` | Capture and verify one accepted state | `Recovery-Req-5` | `Recovery-Crit-5` | None |
| `DD-S-1-A-1#Recovery-Chg-3` | Show coverage, gaps and loss | `Recovery-Req-6` | `Recovery-Crit-6` | None |
| `DD-S-1-A-1#Recovery-Chg-4` | Reconcile before publication | `Recovery-Req-7` | `Recovery-Crit-7` | None |
| `DD-S-1-A-1#Registry-Chg-1` | Ask for and confirm preparation | `Registry-Req-3` | `Registry-Crit-3` | `SCP-Bnd-3` |
| `DD-S-1-A-1#Registry-Chg-2` | Verify and maintain exclusion | `Registry-Req-4` | `Registry-Crit-4` | None |
| `DD-S-1-A-1#Registry-Chg-3` | Stage, activate, recover and release | `Registry-Req-5` | `Registry-Crit-5` | `Registry-Req-1`, `Registry-Req-2`, `Registry-Crit-1`, `Registry-Crit-2` |
| `DD-S-1-A-1#Local-Chg-1` | Authorize exceptional offline recovery | `Local-Req-3` | `Local-Crit-3` | `SCP-Bnd-2` |
| `DD-S-1-A-1#Local-Chg-2` | Prove freshness and exclude other writers | `Local-Req-4` | `Local-Crit-4` | None |
| `DD-S-1-A-1#Local-Chg-3` | Commit one continuation and reconcile returns | `Local-Req-5` | `Local-Crit-5` | `Local-Req-2` |

**When protection begins.** Where the registration rule applies, authors can correct an eligible, never-generated candidate until the Core accepts its introduction. Acceptance fixes the source even if the author never receives the reply. Existing generated drafts retain their protection. `Policy-Req-1` and `Policy-Req-2` distinguish DreamData’s historical obligations, the owner’s limited development decision and the release needed for product use.

**Other clarifications.** `Generation-Req-3` and `Receive-Req-3` distinguish earlier protection from present acceptance and specify when authority must hold. The acceptance criteria also clarify service restart, resource limits, commit history and review coverage. These clarifications are separate from the ten amendment changes.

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

<!-- dreamdata:begin
code: PUR-Obj-4
-->

### A clear end to authoring

`PUR-Obj-4` · Authors need to correct preliminary work without allocating a new identity for every edit. · They can identify the exact source that became protected and recover the decision after an interruption.

<!-- dreamdata:end
code: PUR-Obj-4
-->

<!-- dreamdata:begin
code: PUR-Obj-5
-->

### One Git endpoint

`PUR-Obj-5` · Contributors need ordinary Git access from workstations and isolated environments. · Authorized clients can fetch and submit history without mounting managed storage or installing Git on the Core host.

<!-- dreamdata:end
code: PUR-Obj-5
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

`SCP-Bnd-2` · included · Governing releases, authority, authoring candidates, shared and Local Only document registration, exceptional recovery of Local Only custody, identity protection and lifecycle operations · Serves `PUR-Obj-1`, `PUR-Obj-2`, `PUR-Obj-4`

<!-- dreamdata:end
code: SCP-Bnd-2
-->

<!-- dreamdata:begin
code: SCP-Bnd-3
-->

### Git admission

`SCP-Bnd-3` · included · Project registration with temporary exclusive source custody, repository isolation, one introduction per eligible version, historical admission, integrity checks, push decisions and publication · Serves `PUR-Obj-2`, `PUR-Obj-4`, `PUR-Obj-5`

<!-- dreamdata:end
code: SCP-Bnd-3
-->

<!-- dreamdata:begin
code: SCP-Bnd-8
-->

### Native Git service

`SCP-Bnd-8` · included · Core-managed Git hosting, standard client transport, private storage, service access, concurrency, resource limits and maintenance · Serves `PUR-Obj-2`, `PUR-Obj-5`

<!-- dreamdata:end
code: SCP-Bnd-8
-->

<!-- dreamdata:begin
code: SCP-Bnd-4
-->

### Storage and retrieval

`SCP-Bnd-4` · included · Independent archives, verified retirement and path removal, historical relationships, commit reconstruction, SQL indexes, search, consistency checks, mandatory recovery and configurable additional recovery custody · Serves `PUR-Obj-1`, `PUR-Obj-2`, `PUR-Obj-3`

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

`SCP-Bnd-7` · excluded · SSH transport, issue tracking, pull request hosting, automatic removal of `origin` and any MCP service, dependency or scaffolding. The only MCP concept reserved for possible later consideration is read-only access to existing status data with no operation, refresh or validation trigger · Serves `PUR-Obj-1`, `PUR-Obj-2`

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

Separate service transport, project identity, authentication, authorization, candidate preparation, graph validation, document checks, admission, publication, diagnostics and recovery under `DD-G-1-R-2#ADM-Rule-1`. Separate authoritative archive operations from SQL indexes and rendered views under `DD-G-1-R-2#DB-Rule-3`. Preserve one externally visible publication decision across these components.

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

The Core MUST expose a versioned Rust library, command-line interface (CLI) and native bindings with common semantics for project registration, document registration outcomes, offline local acceptance, service administration, validation, status operations, archival, retirement, reconstruction, queries, review support, audit and recovery. Requests identify operation, subject, snapshot or candidate, parameters and authority. Machine-readable results identify contract version, resolved inputs, outcome, data and diagnostics. Specify encoding, numeric ranges, absent values, errors, resource release, threading and asynchronous behavior. Reject invalid, unsupported or unauthorized requests before mutation. Preserve compatibility or require explicit migration. No interface bypasses Git admission. Only project activation or accepted Git submission can register a shared introduction. Management interfaces cannot register a shared source in isolation. This revision MUST NOT include MCP services, dependencies or scaffolding.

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

`Profile-Req-1` · Within `SCP-Bnd-1` · When universal checks establish the classification

The Core MUST select the applicable Revision profile for each of the twelve defined top classes or the eligible Comments or Amendment profile. Apply the release restrictions of `Release-Req-1` before recognizing a Hypothesis as authoritative. Apply required order, roles, counts, entry identities, associations, conditional duties, coverage and lifecycle criteria. For companions require one exact primary baseline in the owning family through `reviews` or `proposes` respectively. Check the companion’s assertions, then follow its targets to apply subject-specific checks. Extensions require explicit meanings and applicable authority. Never grant conformance by fallback.

<!-- dreamdata:end
code: Profile-Req-1
-->

<!-- dreamdata:begin
code: Link-Req-1
-->

### Exact relationships

`Link-Req-1` · Within `SCP-Bnd-1` · When a reference is evaluated

The Core MUST validate each two-field relationship against its applicable archive or event catalog, exact case-sensitive verb, direction, responsibility, pinned version and required fragment. Resolve targets in the selected history or an authorized exact external source. Family addresses support navigation only. Traverse cycles safely. Report a missing required link, an unsupported responsibility, a wrong direction or a fragment absent from a complete target as a failure. Distinguish a target absent from the selected history from a known source that cannot be retrieved. If an applicable rule requires prior existence and the evidence disproves it, fail that assertion. Where availability or prior existence cannot be established, report the required target, comparison or decision as unresolved. A resolved reference alone establishes neither authority nor conformance of its target.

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

The Core MUST distinguish planned checks from executions. A test plan uses `prescribes` for exact targets and `requires` for indispensable plans or fixtures represented by files. A report uses `verifies` only for actual checks, `follows` for applied plans and `cites` for external evidence. Preserve exact tested state including relevant uncommitted changes, environment, toolchain, dependencies, features, configuration, inputs, interval, method, criterion, expectation, observation, evidence, deviations and limits. Keep each attempt and its evidence separate, including failed attempts before a successful retry. A performed check yields `pass`, `fail` or `inconclusive`. The last requires an observation without a decisive result. An attempt stopped before any observation leaves a coverage gap. It cannot by itself justify `verifies`. Unrun checks remain gaps. Reassess affected results after any material change.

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

The Core MUST return ordered diagnostics outside the source with a stable code, exact subject, source location where available, rule and version, observed value, expected condition, supporting basis and outcome. Use `pass` for established compliance, `fail` for demonstrated violation, `unresolved` for missing required evidence and `inapplicable` only with recorded grounds. Evaluate structure, profile, references, authority, Approval, Progress, substantive results, implementation, verification, admission and release independently. The outcome describes the validation check. Preserve any reported test outcome separately under `Evidence-Req-1`. Judgment requires explicit evidence from the competent authority.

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

The Core MUST apply universal rules first, then the selected profile, then effective governance within its jurisdiction. This specification follows `DD-H-0-R-1` and `DD-H-1-R-1`. For DreamData, it follows `DD-G-0-R-1` and the development policy `DD-G-1-R-2` within their respective terms. The owner approved the development policy for `0.1.0-alpha` development. Check the framework and each applicable policy at the act, including scope, conditions, end dates, revocations and transitions. A draft or pending successor grants no authority. Revocation never reinstates a predecessor.

For DreamData pre-service recognition and bootstrap, this specification follows `DD-G-2-R-1` only where independently established and effective. Its owner approval covers `0.1.0-alpha` development. Under `DD-G-2-R-1#Trust-Rule-1`, verify the independent basis for reliance, including the condition mentioned but left unspecified in Approval sequence 3 of `DD-G-0-R-1`. Withhold dependent action if that basis is unresolved. An activation that first registers the policy cannot rely on it. Apply the policy prospectively and assess the shared project and each Local Only custody separately.

Apply `Generation-Req-3` to earlier work. Under `DD-G-2-R-1#Origin-Rule-2`, preserve the proven effects of an owner designation. Neither a designation nor historical recognition establishes a Core transaction. Where `DD-G-2-R-1#Custody-Rule-2` requires reconciliation of both ends, `Local-Req-3` through `Local-Req-5` cannot waive it. Withhold writing authority until the governing conditions are satisfied.

Preserve the governing context of each historical decision. Report current differences separately and reassess affected work. Withhold a disputed action pending a recorded resolution by the competent authority consistent with superior rules. A new specification cannot transfer an earlier approval, retarget a plan or establish implementation or release eligibility.

<!-- dreamdata:end
code: Policy-Req-1
-->

<!-- dreamdata:begin
code: Policy-Req-2
-->

### Select the generation rule

`Policy-Req-2` · Within `SCP-Bnd-2` · When the Core determines which generation rules govern an operation

The Core MUST protect versions generated under `DD-H-0-R-1#CHG-T-1` from their original generation. That term protects drafts immediately but leaves the boundary between preliminary work and generation open. Treating every save as generation would consume a revision for each correction during self-review.

**DreamData development.** This specification follows `DD-H-0-A-1` solely to the extent of the owner’s decision in its Approval sequence 3, dated `2026-12-30T23:31:03Z`. For DreamData `0.1.0-alpha` development the owner made the amended rules effective without requiring a new universal revision. Assess the decision even when nobody invokes it. Verify its authority, scope, conditions and term independently and apply only its established effects to covered acts. Resolve disputes under `Policy-Req-1`. The decision grants no product release. For historical assessment within its jurisdiction, apply `DD-G-2-R-1#Basis-Rule-3` and `DD-G-2-R-1#Basis-Rule-4` to the development and product claims respectively.

**Product activation.** The Core MUST apply the **registration rule** in the product only to eligible new versions covered by an authorized adopting release. Verify the separate release decision, its exact contents, intended use, qualification evidence, risks and exclusions. Check the effective instant, scope, adopted provisions, their prerequisites and compatible project governance. Verify that the new universal revision selects the same exact profile in its governing link, all six scope delegations and its compatibility statement. The compatible profile MUST select that universal revision in return. Before crediting formal incorporation of an H amendment, verify release authority for that amendment, its eligibility under the applicable profile and the exact adoption links. Neither this specification, the proposal nor approval of either activates the rule for product use. An unresolved selection blocks the affected operation. A known earlier baseline continues to govern acts within its scope.

The following map identifies the proposed product behavior in `DD-H-0-A-1`. Each source entry supplies design context for the listed requirements.

| Proposal entry | Core requirements |
| --- | --- |
| `DD-H-0-A-1#Registration-Chg-1` | `Generation-Req-2`, `Receive-Req-1` |
| `DD-H-0-A-1#Registration-Chg-2` | `Generation-Req-1`, `Generation-Req-4` |
| `DD-H-0-A-1#Registration-Chg-3` | `Generation-Req-3`, `History-Req-1`, `History-Req-4` |
| `DD-H-0-A-1#Local-Chg-1` | `Local-Req-2` |
| `DD-H-0-A-1#Record-Chg-1` | `Event-Req-3` |
| `DD-H-0-A-1#Record-Chg-2` | `Event-Req-1`, `Event-Req-3` |
| `DD-H-0-A-1#Record-Chg-3` | `Event-Req-2`, `Event-Req-4` |
| `DD-H-0-A-1#Protection-Chg-1` | `Version-Req-1`, `History-Req-4` |
| `DD-H-0-A-1#Preservation-Chg-1` | `Archive-Req-2`, `Retire-Req-1` through `Retire-Req-5`, `AsOf-Req-1` |
| `DD-H-0-A-1#Release-Chg-1` | `Policy-Req-1`, `Generation-Req-3` |
| `DD-H-0-A-1#Release-Chg-2` | `Policy-Req-2`, `Release-Req-1` |

<!-- dreamdata:end
code: Policy-Req-2
-->

<!-- dreamdata:begin
code: Auth-Req-1
-->

### Verify each grant

`Auth-Req-1` · Within `SCP-Bnd-2` · When a protected operation or decision is presented

The Core MUST authenticate the operator and independently verify the actor, action, exact target, scope, time, grant, limits, expiry, withdrawal and reserved powers. A submission cannot authorize itself. Check the resulting operation independently of the transport credential. For DreamData, verify the owner’s authority directly. For an assigned participant verify the assignment and require a recorded, direct, bounded, nontransferable grant for any delegated decision. The owner alone approves or revokes governance, settles authority disputes and authorizes releases. Distinguish assignment, assessment, decision, local commit, push, integration and publication authority. Verify required task-specific permission, stop conditions and recovery provisions for persistent or live effects. Git metadata, sandbox credentials, prompts and successful checks alone establish no decision.

<!-- dreamdata:end
code: Auth-Req-1
-->

<!-- dreamdata:begin
code: Auth-Req-2
-->

### Respect current access to historical records

`Auth-Req-2` · Within `SCP-Bnd-2` · When a caller requests an archive record, historical query, diagnostic or comparison

The Core MUST enforce the caller’s current access across original bytes, derived results, evidence, counts, links, search hits and cached responses. Reconstruct the authority at the selected historical point separately. A past grant or a retained copy cannot restore present access. Withhold restricted information even if it appears in an otherwise readable result. Preserve the protected source. Report a coverage limit where disclosable and never present a filtered result as complete beyond its authorized scope.

<!-- dreamdata:end
code: Auth-Req-2
-->

<!-- dreamdata:begin
code: Release-Req-1
-->

### Protect Hypotheses

`Release-Req-1` · Within `SCP-Bnd-2` · When a Hypothesis or DreamData release claim is examined

The Core MUST allow reads and exact references to authenticated Hypotheses and preserve every released byte, including both histories. Only a new authorized DreamData release supplies changed H content under an unused identity. Reject user creation, revision, companions, copying to a new identity, import, promotion, migration, reclassification, editing and status appends. Route suspected defects to eligible non-H records identifying the exact target, concern and impact. Reading an unreleased H proposal as information confers no profile eligibility. Preserve its status as supplied. Respect historical release authority. Require a separate owner release decision covering version, contents, use, criteria, results, risks and exclusions. Stable qualification requires supporting evidence for every mandatory criterion.

<!-- dreamdata:end
code: Release-Req-1
-->

<!-- dreamdata:begin
code: Local-Req-1
-->

### Contain local work

`Local-Req-1` · Within `SCP-Bnd-2` · When a local record or a shared candidate is processed

The Core MUST exclude Local Only records and their companions from commits, automatic remote ingestion, automatic export and routine publication. Reject actual direct or indirect references to them anywhere in a non-local record, including informational citations, aliases and soft pointers. Literal examples create no reference. Apply normal integrity rules locally. Temporary status grants no deletion authority. A user-directed handoff preserves locality. Preserve originals and histories during handoff and promotion. Promotion requires a fresh eligible non-L, non-H recipient and review of its independent usability. Only a genuine permitted event in the local source can record `promotes`.

<!-- dreamdata:end
code: Local-Req-1
-->

<!-- dreamdata:begin
code: Local-Req-2
-->

### Register a local version offline

`Local-Req-2` · Within `SCP-Bnd-2` · When the Core accepts or transfers a Local Only record or its companion

For new versions under the registration rule, the Core MUST provide authorized, durable acceptance in local custody without a commit, network access or publication. Apply `Generation-Req-1` through `Generation-Req-3` and the same source, authority, serialization and recovery checks to the local record. Verify one introduction and a single ordered sequence of whole-file changes across the two independent histories in that custody. Reject competing claims and withhold writes when continuity cannot be established.

A save, preview or directed handoff creates no registration or additional write authority. Preserve the exact source, histories, classification, generation evidence and any original registration evidence. Apply `Generation-Req-3` to earlier work without inventing a registration. The Core MUST reconcile both ends of an ordinary transfer before allowing further writes. If the previous custodian is permanently lost or its unavailability is independently verified, only a distinct exceptional recovery under `Local-Req-3` through `Local-Req-5` can establish a continuation without live reconciliation with that custodian. Require evidence of one authorized continuation from the prior state. If custody or the latest valid predecessor is disputed, preserve both copies and withhold appends. Promotion still requires a separate recipient under `Local-Req-1`.

<!-- dreamdata:end
code: Local-Req-2
-->

<!-- dreamdata:begin
code: Local-Req-3
-->

### Open an exceptional local recovery assessment

`Local-Req-3` · Within `SCP-Bnd-2` · When a previous Local Only custodian cannot participate and a recovery request is made

The Core MUST support distinct offline recovery of Local Only records and companions. It MUST require independent proof of permanent loss or verified unavailability that prevents ordinary reconciliation. Recovery requires separate express authority for the exact custody, affected identities, proposed successor, operation and limits. Possession of a backup, ordinary write permission or an unsupported assertion of loss does not suffice.

The Core MUST verify current governance, jurisdiction, conditions and superior restrictions independently of recovery evidence. Authenticate the operator. Verify both the competent decision maker’s authorization and the operator’s authority to execute it, including applicable grants, scope, times, expiry and withdrawal. If governing authority is absent, uncertain or requires reconciliation that cannot be completed, the Core MUST withhold continuation.

The Core MUST keep evidence and proposed changes within authorized local custody, preserve all available sources and conflicting accounts and withhold affected writes pending a proven continuation. Recovery MUST NOT require Git, publication, network access or a configured additional recovery destination. Insufficient offline proof leaves the affected scope suspended. Authorized, independently verified reads remain available.

<!-- dreamdata:end
code: Local-Req-3
-->

<!-- dreamdata:begin
code: Local-Req-4
-->

### Establish one trustworthy continuation

`Local-Req-4` · Within `SCP-Bnd-2` · When an eligible exceptional recovery would resume writing

The Core MUST verify the latest trustworthy predecessor from evidence independent of the copy being restored. The Core MUST establish the exact identities, original generation and any registration, protected bytes, both histories, order of changes, prior custody decisions and outcomes of outstanding operations. It MUST resolve missing intervals, competing claims and possible later decisions before continuation. A self-consistent backup, timestamps or a choice of preferred copy alone cannot establish freshness.

The Core MUST establish effective, durable exclusion of the former writer and all competing continuations, including restored or duplicated copies, before making a successor writable. Loss of contact, a local record of revocation or an owner assertion alone cannot prove exclusion. If freshness or exclusion cannot be demonstrated, the Core MUST preserve evidence, explain the unresolved conditions within access limits and withhold every dependent write. No authority can waive these tests.

<!-- dreamdata:end
code: Local-Req-4
-->

<!-- dreamdata:begin
code: Local-Req-5
-->

### Decide and reconcile exceptional recovery

`Local-Req-5` · Within `SCP-Bnd-2` · When the Core commits, retries or reconciles an exceptional local recovery or a former custodian returns

The Core MUST serialize competing requests. At commitment it MUST recheck the loss or unavailability, governing rules, recovery decision, operator authority, unchanged predecessor and effective exclusion. If the former custodian can participate again before commitment, the Core MUST stop exceptional recovery and require ordinary authorized reconciliation where possible or hold writes. An uncertain outcome requires proof of whether commitment occurred before choosing either route.

The Core MUST durably bind one operation identity, UTC decision time, decision maker, operator, scope, evidence, prior custody, exact predecessor, invalidation of former authority and exactly one successor outside the documents. Only verified commitment permits that successor to continue. Each later write MUST independently verify current authority and exclusive continuation. No recovery creates a registration, changes classification or generation, alters source bytes or histories, fabricates an event, rolls back or silently merges states.

A refusal grants no writing authority. Interruption or an unknown outcome MUST suspend conflicting writes pending proof. Reconcile a proven result exactly once, with fresh checks for an uncommitted attempt. After commitment a returning custodian or former copy MUST remain excluded from writing under its former authority. Preserve its evidence and compare it with the decided sequence. On any disputed predecessor, competing tail or loss of exclusion the Core MUST suspend affected writes, preserve both accounts and require authorized reconciliation.

<!-- dreamdata:end
code: Local-Req-5
-->

<!-- dreamdata:begin
code: Generation-Req-1
-->

### Keep unfinished work out of submissions

`Generation-Req-1` · Within `SCP-Bnd-2` · When an author prepares a new non-H candidate under the registration rule

The Core MUST distinguish work toward a never-generated identity from any generated version or copy. Allow repeated saves, preliminary validation, self-review, correction and discard under the same proposed unused code. These acts consume no number. A complete document, its filename, initial labels, a local commit and a push to another remote establish neither registration nor a reservation. Absence from a branch, workspace or particular registry cannot prove availability.

For shared work, apply `Generation-Req-4`. With separate workspace authority, an author MAY amend, reset or consolidate unpublished history to prepare the single introduction in `History-Req-4`.

Local Only work follows `Local-Req-2` and stays out of Git. For DreamData, `DD-G-1-R-2#GIT-Rule-3` reserves pushes on actual repositories to authorized operators outside the coding-agent role and requires explicit owner scope for the listed local rewrites. If a required rewrite lacks authority, keep the affected work unpublished. No authoring permission extends to accepted history.

The Core enforces the submitted history and recorded authority. It cannot certify private preparation from the final tree or a commit message alone.

<!-- dreamdata:end
code: Generation-Req-1
-->

<!-- dreamdata:begin
code: Generation-Req-2
-->

### Register and protect in one decision

`Generation-Req-2` · Within `SCP-Bnd-2` · When the Core decides a submission containing a new version under the registration rule

The Core MUST make generation, registration and immutable protection effective together at first durable acceptance. For a shared version this is acceptance of the introduction by the registered Git service or activation of the initial project history. For a local version it is the operation in `Local-Req-2`. Repository setup alone, receipt, object transfer, successful checks, preparation of review and acknowledgement establish no such boundary.

Record the project or local custody, archive identity, exact introductory source and both initial histories, applicable authority, operation, UTC acceptance time and, for Git, the repository, introducing commit, path and blob. Bind these facts to the durable decision outside the file. Preserve this first state even when later operations in the submission append events or remove the path. Acceptance fixes it before any success reply. A shared version needs no registration request beyond the qualifying Git submission or initial project activation.

Rejecting a submission MUST leave all accepted identities and histories unchanged. A lost reply cannot undo registration. While the outcome is uncertain, withhold conflicting operations and claims of availability until the authoritative decision has been recovered.

<!-- dreamdata:end
code: Generation-Req-2
-->

<!-- dreamdata:begin
code: Generation-Req-3
-->

### Admit earlier generations without restarting protection

`Generation-Req-3` · Within `SCP-Bnd-2` · When a repository or local custody presents earlier work

The Core MUST distinguish original generation, first observation, any recognition decision and subsequent admission. Determine the authority for each act from verified evidence. A version generated before a registration service existed retains its original protection. Preserve its source states, identities, times, histories, references, decisions and prior violations. Record present admission and its UTC time separately. Apply the introduction rules that actually governed that version, including to identities absent at the tip.

Never create initial events, assign a generation instant from a first sighting, or demand a new introduction solely to satisfy a later rule. Missing evidence required to classify or admit an act makes that determination unresolved and blocks dependent acceptance. Report the exact gap. An earlier generation cannot be converted into preliminary work by import, retirement, renaming or moving to another project.

Where `DD-G-2-R-1` governs under `Policy-Req-1`, apply `DD-G-2-R-1#Scope-Rule-2` separately to the project and each Local Only custody. Only acts proven to precede the first availability of authorized, durable Core registration in that scope qualify as pre-service. An act at the boundary is outside that class. Uncertain ordering leaves the classification unresolved.

Under `DD-G-2-R-1#Origin-Rule-1`, `DD-G-2-R-1#Finding-Rule-1` and `DD-G-2-R-1#Finding-Rule-2`, verify the recorded basis for origin and the authorized findings on occurrence, compliance and effect separately. Preserve those records, their times or bounds, unknowns and subsequent determinations outside the assessed documents. Recognition alone changes no accepted state.

At commitment recheck the evidence, scope, authority and findings under `DD-G-2-R-1#Admission-Rule-1`. The sole permitted provisional condition is that this activation first makes registration available, with prior service independently ruled out. Confirm and record that boundary with the durable decision or withhold acceptance. A refusal cannot finalize the finding. Under `DD-G-2-R-1#Continuity-Rule-1`, first successful activation closes bootstrap. Admit later discoveries only through ordinary authorized submission in the same scope, preserving the original boundary.

<!-- dreamdata:end
code: Generation-Req-3
-->

<!-- dreamdata:begin
code: Generation-Req-4
-->

### Complete self-review before submission

`Generation-Req-4` · Within `SCP-Bnd-2` · When an author prepares a new shared introduction under the registration rule

Under the no-push policy the author MUST complete self-review and correct known defects before submitting the exact candidate for permanent preservation. This includes history offered for initial project registration. Check the final introductory bytes and submitted ancestry after corrections. Keep intermediate drafts out of that ancestry.

Assess preparation from the author’s review evidence. A successful push cannot prove self-review. Require no extra client operation or document field. Server admission checks the transmitted history and any evidence required by the applicable authority.

<!-- dreamdata:end
code: Generation-Req-4
-->

<!-- dreamdata:begin
code: Version-Req-1
-->

### Preserve immutable identities

`Version-Req-1` · Within `SCP-Bnd-2` · When a document is generated or replaced

The Core MUST fix immutable content at generation, including drafts and companions. Bind each archive identity to one content version across the project. After generation, any alteration to the archive, relationships, declarations, optional catalog, markers or body, including a typo, requires a fresh unused identity and independently initialized histories. Only the authorized non-H event insertions in `Event-Req-2` can change an eligible source in place. An authorized change of tree membership does not change its contents. Preserve originals, independent family and series allocations and surviving entry codes. Retire removed codes. Require explicit treatment of identities on splits and replacements. Require `supersedes` exactly when a successor replaces a predecessor in the same family and series. A higher number alone proves no replacement.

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

The Core MUST evaluate the proposed insertion against the complete preceding source. Expose the same evaluation as a read-only preview without requiring a separate client request before submission. Serialize writes across both histories of an identity and recheck authority and prior bytes. Permit one complete genuine event immediately before the chosen history’s end marker. Reject stale, competing, concurrent, multi-event, corrective or misplaced append requests, including a race between the two histories. Removing the insertion MUST restore every prior byte. Rejection preserves the file. An optional immutable-content digest belongs only in a status event and excludes exactly the outer status region including its delimiters. Check boundaries and whole-file bytes separately. Local preparation leaves accepted history unchanged.

<!-- dreamdata:end
code: Event-Req-2
-->

<!-- dreamdata:begin
code: Event-Req-3
-->

### Preserve source times and initial events

`Event-Req-3` · Within `SCP-Bnd-2` · When a version is introduced under the registration rule

The Core MUST accept only an introductory snapshot with exactly one Approval event, sequence 1 `unreviewed`, and exactly one Progress event, sequence 1 `drafted`. They take effect at registration. Preserve `created_at` as the actual UTC creation time of the introductory source and `changed_at` as the actual UTC initialization or later action time. Check each against its evidence. Keep the separate acceptance time in `Generation-Req-2`. Never restamp source bytes, infer event times from commit dates or add an archive field, directive, relationship or status for registration.

<!-- dreamdata:end
code: Event-Req-3
-->

<!-- dreamdata:begin
code: Event-Req-4
-->

### Evaluate each operation in order

`Event-Req-4` · Within `SCP-Bnd-2` · When a submission carries one or more append operations on a version

For historical acts the Core MUST apply `Generation-Req-3`. For a new sequence, first evaluate the introduction or start with the exact accepted predecessor. The Core MUST check each later append separately, in order, against the immediately preceding whole file and both histories. Require a separate request for each insertion with evidence identifying the actor, action, actual time, scope, authority and exact target. The same actor can perform successive authorized acts. For shared work under the registration rule, require a separate linear commit per append. This applies even when a single push carries several commits.

For versions first generated under the registration rule, permit an introduction followed by a formal review request in the same submission only where the effective profile expressly allows it to take effect after the introduction in logical order and the evidence identifies that exact immutable source and review scope. Otherwise require separate prior acceptance of that new version. This condition does not invalidate a genuine review request made on an already protected version before the service existed. A revised candidate invalidates evidence for earlier bytes. A prepared event grants no advance authority. A dependent act needs effective approval at the time of the act. Neither ordering commits nor accepting them later can supply missing authority.

Accept every qualifying operation together within its custody or reject the whole submission. Preserve separate intermediate snapshots on acceptance. Applying more than one event in a single append request remains prohibited.

<!-- dreamdata:end
code: Event-Req-4
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-9
-->

## Native Git service

<!-- dreamdata:begin
code: Service-Req-1
-->

### Host Git inside the Core service boundary

`Service-Req-1` · Within `SCP-Bnd-8` · When the production Core provisions or serves a managed repository

The Rust Core MUST own the service lifecycle, repository creation, private storage, transport, authentication, authorization, admission, publication, maintenance and recovery. It MUST operate without relying on a separately installed Git executable, Git daemon, user Git configuration or external repository host. This includes initial cloning from an authorized local source, history checks and repair.

Maintained libraries or controlled components distributed with the Core MAY implement Git protocols and object processing. Identify their versions, package them under the dependency controls and keep their privileges within the owning operation. No component receives independent authority to publish. The standard Git client runs on the contributor’s side.

<!-- dreamdata:end
code: Service-Req-1
-->

<!-- dreamdata:begin
code: Service-Req-2
-->

### Start, drain and recover the service

`Service-Req-2` · Within `SCP-Bnd-8` · When the service starts, changes configuration, stops or restarts

The Core MUST expose authorized start, status, configuration and orderly shutdown operations. Report listener and project readiness with the governing configuration version. Check bindings, storage, credentials and interrupted transactions before serving affected projects. On shutdown refuse new work, finish or isolate in-flight operations, preserve durable decisions and release listeners. A restart reconciles each incomplete operation before resuming dependent access. A failed configuration change leaves the last valid configuration intact or the affected service closed.

<!-- dreamdata:end
code: Service-Req-2
-->

<!-- dreamdata:begin
code: Service-Req-3
-->

### Maintain retained objects safely

`Service-Req-3` · Within `SCP-Bnd-8` · When the Core verifies, repacks, prunes or restores managed storage

The Core MUST coordinate maintenance with readers, admission and recovery. Pin the inputs of every active snapshot, pending decision and retained history. Prove that a proposed reclamation excludes every required object, source and record before reclaiming anything. Verify connectivity, content and historical mappings afterward. Record the maintenance operation and its results. Stop on uncertain retention or divergence and apply `Audit-Req-2`. Maintenance cannot establish new history, move an accepted tip or release an archive identity.

<!-- dreamdata:end
code: Service-Req-3
-->

<!-- dreamdata:begin
code: Transport-Req-1
-->

### Use standard Git over HTTPS

`Transport-Req-1` · Within `SCP-Bnd-8` · When an authorized client discovers, reads or submits a repository

The Core MUST support Git Smart HTTP over HTTPS for reference discovery, clone, fetch and push. Serve the corresponding `git-upload-pack` and `git-receive-pack` exchanges with truthful capability negotiation, object validation, status and failure reporting. An ordinary client can use the project URL as a remote without a DreamData plugin, a helper specific to DreamData, a shared directory or an out-of-band transfer. No client option is required for all-or-nothing admission. Reject unsupported requests without falling back to direct object files, an alternate receiver or plaintext.

The [Git HTTP protocol](https://git-scm.com/docs/gitprotocol-http) describes service discovery and transfer. The [Git pack protocol](https://git-scm.com/docs/gitprotocol-pack) defines the reference commands and status exchange.

<!-- dreamdata:end
code: Transport-Req-1
-->

<!-- dreamdata:begin
code: Transport-Req-2
-->

### Control network exposure

`Transport-Req-2` · Within `SCP-Bnd-8` · When a listener or project endpoint is configured

The Core MUST default to loopback-only access. Require explicit authorization of the listen addresses, port, served projects and advertised endpoint before any wider exposure. Require authenticated HTTPS even on loopback, with a verifiable server identity for the advertised address. Keep credentials out of remote URLs, responses, logs and diagnostics. Refuse ambiguous routing, unauthorized forwarding, invalid trust settings and transport downgrades. A bind failure MUST NOT widen access or silently change the endpoint.

<!-- dreamdata:end
code: Transport-Req-2
-->

<!-- dreamdata:begin
code: Access-Req-1
-->

### Authorize the Git operation

`Access-Req-1` · Within `SCP-Bnd-8` · When a request reaches the Git service

The Core MUST authenticate the caller before disclosing protected repository information. Resolve the actual project and repository from the verified endpoint. Independently authorize discovery, clone or fetch, submission, each proposed ref effect and administration at the applicable scope. Deny missing, mismatched, expired or withdrawn grants. Recheck at each new request and before publication. Limit attribution and audit data to authorized readers.

The authenticated submitter, Git author, committer, document actor, reviewer and decision maker can differ. Verify the evidence for each role under `Auth-Req-1`. A successful authentication supplies no document decision or permission to act in another project.

<!-- dreamdata:end
code: Access-Req-1
-->

<!-- dreamdata:begin
code: Access-Req-2
-->

### Serve one authorized snapshot

`Access-Req-2` · Within `SCP-Bnd-8` · When a Git client requests refs or objects

The Core MUST pin each read to one published snapshot. Advertise only permitted refs. Serve only objects authorized for that caller and reachable from permitted accepted history. Apply the same tests to direct object requests, negotiation, deltas and cached results. A ref filter alone cannot authorize restricted ancestors. Refuse a transfer if its required object closure exceeds the grant. An object’s presence in a candidate, rejected submission, private store, other project or recovery set gives no right to fetch it. If a request can no longer be satisfied consistently, fail it and allow fresh discovery.

<!-- dreamdata:end
code: Access-Req-2
-->

<!-- dreamdata:begin
code: Limit-Req-1
-->

### Bound concurrent work

`Limit-Req-1` · Within `SCP-Bnd-8` · When the service accepts work or processes incoming data

The Core MUST enforce documented positive integer limits. Count concurrent operations per project and across the service. For each submission count incoming pack bytes, the sum of reconstructed object sizes in bytes, the number of submitted objects, the number of ref commands and peak staging bytes. Each maximum is inclusive. Reserve capacity before use. Reject a configuration containing a missing, invalid or zero limit. Block the affected service if no valid configuration remains in force. Record the effective configuration and measured use.

Limit processing time in milliseconds from the start of request handling through the final check immediately before issuing the durable decision. Use a monotonic clock without rounding elapsed time down. Reject excess use detected before issuing the decision, including during staging. If a timeout occurs once the decision may have been issued, reconcile under `Receive-Req-3`. Never presume refusal from elapsed time.

Isolate concurrent submissions. Release worker capacity when work stops, including on refusal, cancellation, timeout or restart. Keep recovery storage reserved and accounted for until safe to release under `Service-Req-3`. Preserve required evidence. Report the binding limit without disclosing private inputs. No limit permits reduced validation or partial acceptance.

<!-- dreamdata:end
code: Limit-Req-1
-->

<!-- dreamdata:end
code: SEC-9
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Registration and Git admission

Project registration binds a repository to the service. Document registration fixes an eligible new version. One project activation can admit many introductions or none. A later push can advance the same project without registering a new document.

<!-- dreamdata:begin
code: Registry-Req-1
-->

### Stage a project

`Registry-Req-1` · Within `SCP-Bnd-3` · When registration is requested from an original local repository

The Core MUST verify the operator’s authority, source root, project identity, applicable rules, effective destination and permission to configure the source. The Core MUST complete operator preparation and establish verified exclusive custody under `Registry-Req-3` and `Registry-Req-4` before staging, then retain or release that custody under `Registry-Req-5`. Stage an isolated, independent bare clone from a stable local snapshot of HEAD, all source refs and their reachable objects. Read only authorized source inputs. Never rely on the source remaining available, shared writable objects, external remotes, uncommitted files, the index or reflogs to supply accepted history.

Apply the same complete historical, integrity, authority and preservation checks as for a push. Include branches, tags and documents removed before the snapshot. Report incomplete coverage and reject shallow history, missing ancestry, unsupported refs and unavailable required objects. Staging establishes no active binding or document registration. Refusal leaves the source and registry unchanged except for independent changes made by others.

<!-- dreamdata:end
code: Registry-Req-1
-->

<!-- dreamdata:begin
code: Registry-Req-2
-->

### Activate registration

`Registry-Req-2` · Within `SCP-Bnd-3` · When the candidate clone is ready

The Core MUST serialize competing activations for the same project or source. Recheck the source snapshot, project identity, authority and destination before deciding. Establish one persistent project identity, listable with its managed repository, governing baseline, endpoint and accepted refs. Activate the private clone, registry binding, verified archive, document registrations, historical admissions, initial index and automatic `dreamdata` remote in the original repository as one recoverable operation under `Receive-Req-3`.

After URL rewrites and overrides, require exactly one effective fetch destination and one effective push destination, both the authorized HTTPS endpoint for this project. Reject an extra destination, conflicting binding or stale setup. Protect any provisional configuration from use for accepted operations. Preserve unrelated settings and workspace changes.

On a proven refusal, restore only provisional changes still owned by this attempt. On a proven commitment, finish the original binding without reimporting work. If a subsequent edit prevents safe completion, preserve that edit and the durable decision, report the conflict and suspend dependent access until authorized reconciliation. An uncertain outcome permits neither rollback nor a second activation. Repeating a completed registration returns the existing identity without importing later local work. Exclusive custody and its recovery MUST follow `Registry-Req-5` and MUST NOT turn a completed registration lookup into a new activation.

<!-- dreamdata:end
code: Registry-Req-2
-->

<!-- dreamdata:begin
code: Registry-Req-3
-->

### Ask the operator to close competing applications

`Registry-Req-3` · Within `SCP-Bnd-3` · When an authorized operator starts initial registration of an original local repository or its recovery requires fresh custody

The Core MUST explicitly ask the operator to close competing applications and stop background access to the identified source. Explain the temporary restriction, required action and conditions for release. The Rust library, CLI and native bindings MUST expose the request in a structured result. The CLI MUST present the request to the operator. Every interface MUST require an explicit response bound to the actor, source, project, destination and current preparation attempt. An unattended default, preview or prior consent to another attempt cannot satisfy this condition.

Returning the prompt MUST end the request without holding a worker for human input, starting new custody, staging a clone or changing the repository. Waiting on an interrupted operation MUST preserve any restrictions still needed for safety. The operator supplies confirmation in a subsequent request. The Core MUST recheck authority, identity and inputs, consume a confirmation at most once and prevent advancement on missing, declined, cancelled, replayed, mismatched or closed-attempt responses. Expiry or withdrawal of the operator’s authority blocks further reliance on that response. Apply `Limit-Req-1` from the start of each service request. A retry MUST NOT reset a running decision’s budget or create a competing attempt.

<!-- dreamdata:end
code: Registry-Req-3
-->

<!-- dreamdata:begin
code: Registry-Req-4
-->

### Exclude competing access throughout registration

`Registry-Req-4` · Within `SCP-Bnd-3` · When preparation has been confirmed and registration would inspect or change the source

The Core MUST independently verify the absence of competing access and acquire temporary exclusive custody of the original repository. Within authorized scope it MUST control every access path that could disturb the snapshot, change the effective destination or expose provisional settings for use, including aliases and previously open handles. If an uncontrolled dependency could invalidate custody, the Core MUST stop without extending authority over other resources.

The Core MUST prevent or detect races between verification and acquisition. It MUST revalidate the source, configuration, absence of conflict and effective destination under custody before taking the snapshot. A confirmation, process list, advisory lock or point-in-time snapshot alone cannot prove exclusion.

If competition exists, access during acquisition is uncertain or exclusion cannot be enforced, the Core MUST stop before staging or changing the source. Return the permitted cause and specific corrective action. The Core MUST NOT terminate applications on the operator’s behalf or discard local work. It MUST maintain exclusion through validation, provisional configuration, final checks and the decision until verified completion or safe refusal. Loss of proof blocks further dependent effects pending reconciliation under `Registry-Req-5`.

<!-- dreamdata:end
code: Registry-Req-4
-->

<!-- dreamdata:begin
code: Registry-Req-5
-->

### Reconcile and release registration custody

`Registry-Req-5` · Within `SCP-Bnd-3` · When registration requires custody or recovery, reaches a decision, stops, times out or is interrupted

The Core MUST durably identify the operation and prior state before any persistent effect, including a lasting restriction on source access. It MUST record the configuration, ownership, intended changes and recovery basis before modifying the source or registry. On verified completion it MUST automatically release temporary custody. On proven noncommit it MUST undo only changes still owned by the attempt, verify safe restoration and release custody automatically. On cancellation or failure with no source effect it MUST release any acquired custody once that outcome is proven.

The Core MUST preserve necessary restrictions across interruption and restart and resolve the existing operation before competing work. Timeout or a lost reply does not establish refusal. Before further source changes the Core MUST re-establish verified exclusion. Fresh acquisition requires renewed preparation and independent checks for the same operation. Until resolved, preserve all independent edits, report conflicts and block disputed access. The Core MUST complete a proven commitment exactly once and release custody automatically when safe, including after an interruption of release itself.

Custody applies only to initial registration and its unfinished recovery. After safe completion the Core MUST NOT require original custody for lookup, push or fetch. Ordinary operations remain independent of the original repository.

<!-- dreamdata:end
code: Registry-Req-5
-->

<!-- dreamdata:begin
code: Remote-Req-1
-->

### One authoritative repository

`Remote-Req-1` · Within `SCP-Bnd-3` · When a registered project is updated or inspected

The Core MUST treat the managed repository identified by the registry as the sole authority for accepted Git history. After activation an authorized standard Git push to the verified `dreamdata` endpoint suffices for submission. Evidence for the requested effects MUST be in the submission or already available to the Core. Require no helper, custom client, additional upload or separate synchronization. Allow authorized fetch of accepted refs. The Core MUST NOT monitor, contact, alter, remove, synchronize with or depend on `origin` or another unrelated remote. Neither a local alias nor an external push establishes acceptance.

<!-- dreamdata:end
code: Remote-Req-1
-->

<!-- dreamdata:begin
code: Remote-Req-2
-->

### Close alternative write paths

`Remote-Req-2` · Within `SCP-Bnd-3` · When an operation could change accepted Git history

The Core MUST allow only authorized project activation and the managed receiver to introduce accepted history. Keep accepted storage private, including refs, objects, transaction state and service credentials. Prohibit direct filesystem remotes, shared mounts for contributors, external receive processes acting independently, background imports, administrative ref edits, and library, CLI or native binding calls that bypass admission. Neither a hook after a ref update nor a ref-only transaction can establish acceptance. Authorized recovery can restore a proven decision under `Audit-Req-2` but cannot introduce a new one.

<!-- dreamdata:end
code: Remote-Req-2
-->

<!-- dreamdata:begin
code: Isolation-Req-1
-->

### Treat submissions as data

`Isolation-Req-1` · Within `SCP-Bnd-3` · When repository material crosses the Core boundary

The Core MUST separate original, candidate, accepted and test repositories. Treat submissions as untrusted data. Product inspection privileges grant contributors no development access. Agents generate, review and revise content only in external isolated sandboxes. Deny agents direct filesystem access to managed repositories, archives, databases, indexes, hooks and credentials, including reads. Allow only authorized interfaces. Prevent direct contributor writes to managed state. Never execute supplied hooks, scripts, filters, builds or embedded instructions, follow paths outside custody or initialize submodules. Isolate service configuration from repository and host defaults. Reject an external object dependency or an ancestry override that would change the graph under review. Treat gitlinks as recorded identifiers.

<!-- dreamdata:end
code: Isolation-Req-1
-->

<!-- dreamdata:begin
code: Integrity-Req-1
-->

### Check the entire repository

`Integrity-Req-1` · Within `SCP-Bnd-3` · When registration or any push proposes a state

The Core MUST check stored and incoming Git objects, types, connectivity, refs, trees, blobs and parent graphs. Evaluate the entire candidate, including unchanged refs, branches, tags, retained histories, every intermediate commit and every merge parent. Inspect tracked paths at every snapshot. Validate `.ddoc.md` candidates, files bearing top-level DreamData directives and changes to classified paths, including malformed and renamed sources. Check ordinary files for Git integrity without imposing a document profile. Reject corruption, missing required objects and incomplete coverage. Integrity checks on transferred objects do not grant them membership in accepted history. A newly supplied object unreachable from the proposed accepted refs and covered HEAD cannot establish a registration, enter the accepted archive or index, or become fetchable merely by transfer. Keep previously retained history protected independently.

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

The Core MUST compare each commit with all parents and the project-wide identity history, using an empty predecessor for a root. Traverse parents before children and evaluate every path and intermediate state. Identify inherited records by their actual introduction and operation ancestry. Count shared operations once even across multiple refs. Reject divergent appends, event rollback, conflicting allocations and implicit retargeting.

Determine a prefix by the ordered operations on the whole file across both histories, including their proven origins. Matching bytes or sequence numbers alone do not establish inheritance. A branch can retain an earlier snapshot and accept unrelated changes. Before appending to that document, inherit every intervening accepted operation. A merge can inherit the complete advanced state from one parent if all other present states are compatible prefixes of that lineage. Reject a merge that discards an event, splices independent tails or introduces a second origin. Under the registration rule a merge cannot originate an append. Check tree membership under `Retire-Req-3` through `Retire-Req-5`. Apply the commit rules in force for each act.

<!-- dreamdata:end
code: History-Req-1
-->

<!-- dreamdata:begin
code: History-Req-2
-->

### Retain accepted ancestry

`History-Req-2` · Within `SCP-Bnd-3` · When a Git ref is created, moved or removed

The Core MUST compare the requested ref name, expected old object, proposed object, ancestry and retained ref history. Reject a stale expectation. Reject every non-fast-forward rewrite of accepted branch ancestry, including a code-only rewrite. Reject any forced update affecting DreamData history on any ref, including tag replacement or deletion followed by recreation that would hide, substitute or roll back a governed operation. Evaluate both removed and introduced history even when the final document trees match.

Judge the effects visible in the [Git reference update request](https://git-scm.com/docs/gitprotocol-pack). Neither `--force` nor `--force-with-lease` grants an exception. A client flag need not be observable for enforcement. Reject the whole submission if any ref fails.

Keep prior mappings and last accepted tips after ref deletion. A recreated branch MUST point at the last accepted tip or a descendant of it. Compare the restored tree with the last accepted tree for that branch. Validate all introduced history for new refs. Allow an otherwise authorized ref removal or replacement only if it satisfies these protections and all accepted commits, tag objects and records remain recoverable through retained refs or permanent archive protection. Ref deletion never retires a document.

<!-- dreamdata:end
code: History-Req-2
-->

<!-- dreamdata:begin
code: History-Req-3
-->

### Keep development operations separate

`History-Req-3` · Within `SCP-Bnd-3` · When the DreamData one-file commit policy governs a development sequence

Under `DD-G-1-R-2#GIT-Rule-2` each applicable DreamData development commit MUST contain one logical change, one path and one parent-relative `initial`, `change` or `remove` operation. Compare a root with the empty tree. Isolate each eligible append, successor introduction and authorized removal. Represent an ordinary move by destination introduction then source removal in separate commits. Verify order, purpose, attribution, traceability and declared dependencies using recorded evidence for judgments. Preserve mandatory integrity throughout. Multiple compliant commits can travel together with their original identities and boundaries under `DD-G-1-R-2#GIT-Rule-4`. This development policy grants no authority to move or remove a classified record. It sets no general commit format for unrelated projects. The product rules for eligible document introductions and appends apply independently.

<!-- dreamdata:end
code: History-Req-3
-->

<!-- dreamdata:begin
code: History-Req-4
-->

### Require one linear add per identity

`History-Req-4` · Within `SCP-Bnd-3` · When a shared version subject to the registration rule is introduced, inherited, moved, restored or updated

The Core MUST find exactly one introducing Git commit for each eligible archive identity across the complete project, including retained history and all refs proposed together. The add is a single `initial` path operation at the canonical filename in a commit of its own. That commit has one parent, except for a repository root, which has none. Compare a root with the empty tree. The verified source in this commit, including only the two initial events, is the version protected on acceptance. Check a successor as a new introduction under a fresh identity.

Reject an introduction first synthesized in a merge, independent adds even with identical bytes, a replay as a new commit on another branch, an add followed by an in-place content correction or a concealed edit later reverted. A single introducing commit reachable from multiple branches or tags counts once. Later appends form one chain under `Event-Req-4`. Each requires its own single-parent commit containing only that insertion. The rest of the repository can branch and merge under the applicable policy.

An `initial` path operation for a separately authorized relocation or return MUST prove continuity with the existing record. It cannot establish a new identity or bypass the history checks. Without proof, refuse it. Apply the same tests at initial project admission and subsequent pushes, even for identities absent from every proposed tip.

<!-- dreamdata:end
code: History-Req-4
-->

<!-- dreamdata:begin
code: History-Req-5
-->

### Distinguish relocation from a second introduction

`History-Req-5` · Within `SCP-Bnd-3` · When a shared document changes its containing directory

The Core MUST require independent relocation authority, the prior and destination paths, the same canonical filename, byte-identical source and both histories, and an unbroken link to the existing identity. A rename heuristic cannot supply this evidence. Preserve each historical path. A relocation alone creates no registration, retirement or return.

Under a policy requiring separate path operations, validate the destination addition and source removal together as an ordered move. Accept a temporary overlap only where the applicable rules expressly allow that intermediate state, the pair is complete in the submission and both paths represent one unchanged record. Preserve both path observations. Reject an unpaired copy, an intervening edit or any move that cannot preserve every mandatory intermediate condition. Never relax a development commit rule to admit a move.

<!-- dreamdata:end
code: History-Req-5
-->

<!-- dreamdata:begin
code: Admission-Req-1
-->

### Decide what blocks admission

`Admission-Req-1` · Within `SCP-Bnd-3` · When registration or a push is evaluated

The Core MUST retain separate results and evidence for every applicable check. Require Git integrity, consistent history, verified archival coverage, applicable document conformance and authority for the requested effects. A mandatory violation rejects the request. A missing prerequisite also blocks admission while its check remains unresolved. Record required links and decision evidence as of the operation that depended on them. A later target cannot retroactively supply a prerequisite. Evaluate historical acts under their original authority. A later repair cannot erase a violation. Unrelated evidence gaps block only dependent claims. A compliant draft needs no approval solely for storage. A faithful report of a failed test can qualify.

<!-- dreamdata:end
code: Admission-Req-1
-->

<!-- dreamdata:begin
code: Receive-Req-1
-->

### Decide the push as a unit

`Receive-Req-1` · Within `SCP-Bnd-3` · When Git submits one or more reference updates

The Core MUST isolate incoming objects, authenticate the request and decide all ref commands actually received in one push together against one accepted project snapshot. Client intentions and locally withheld commands lie outside that decision. Serialize publication per project. Recheck expected old IDs, membership, the complete baseline, identity allocations, both history tails, current grants and required evidence before committing. Reject the entire push on any inadmissible update, stale baseline or inability to publish atomically.

Publish refs, retained mappings, document registrations, exact source states, accepted operations, retirement and return records, evidence, SQL query state and the durable outcome as one recoverable result under `Receive-Req-3`. Rejection changes none of the accepted project data. Separate attempt records and diagnostics confer no acceptance. The service MUST uphold this boundary even when the client has not requested Git ref atomicity.

<!-- dreamdata:end
code: Receive-Req-1
-->

<!-- dreamdata:begin
code: Receive-Req-2
-->

### Explain rejection through Git

`Receive-Req-2` · Within `SCP-Bnd-3` · When the receiver rejects a push or acknowledgement is interrupted

On refusal with a live channel the Core MUST signal Git failure for the submission and report an actionable reason. Identify all rejected commands where the protocol permits, including those rejected because the submission failed as a unit. Include a stable code, project, ref, commit, path, archive or entry, rule, expectation, observation and corrective direction wherever known and disclosable. Distinguish violations, missing evidence, conflicts and operational failures. Protect secrets and restricted data.

If the connection closes, preserve the outcome for authorized lookup under `Receive-Req-4`. A lost reply proves neither acceptance nor refusal. Never report a committed operation as rejected. Resolve uncertain effects before a retry can duplicate them.

<!-- dreamdata:end
code: Receive-Req-2
-->

<!-- dreamdata:begin
code: Receive-Req-3
-->

### Publish one recoverable snapshot

`Receive-Req-3` · Within `SCP-Bnd-3` · When activation or receive would publish a new project state

The Core MUST coordinate publication across managed Git, archival storage, SQL and any affected registry binding. A single durable decision determines the visible project snapshot. The following outcomes apply independently of the physical stores used.

1. **Prepare.** Assign an operation identity. Record the prior snapshot, authenticated submitter, expected and proposed ref mappings, affected registrations and required effects. Stage the candidate privately. Verify the entire graph and read back the independent records. Make the proposed state and recovery information durable before committing.
2. **Decide.** Revalidate the baseline, authority and limits. Persist a single decision with its UTC time. Authority MUST cover the instant of commitment. Earlier expiry or withdrawal bars commitment. Uncertain ordering blocks reliance. Only a durable commit establishes the effects of this submission. It begins protection for eligible new registrations under `Generation-Req-2` and preserves earlier protection under `Generation-Req-3`. A proven failure before commit leaves the prior state authoritative. If the decision store fails, expose no candidate state. Preserve available evidence and distinguish a proven refusal from an unconfirmed outcome. A missing reply or lookup alone cannot prove that a commit failed.
3. **Expose.** Serve only a complete decided snapshot through Git discovery, fetch, archive, search, query and management interfaces. A reader already using an older snapshot can finish on it. Withhold dependent reads if consistency cannot be proved. Report success only after the complete new state is recoverable and available.
4. **Recover.** After interruption resolve the decision from authoritative evidence before admitting a competing writer. Keep conflicting operations suspended if the outcome cannot be proved. Later expiry or withdrawal cannot undo a commitment. Complete a committed publication exactly once under current recovery authority. Where `DD-G-2-R-1` governs, apply `DD-G-2-R-1#Admission-Rule-3`. Discard no accepted evidence. An uncommitted candidate stays invisible and requires fresh validation before any new attempt. Never report rejection merely because a committed operation lost its reply.

<!-- dreamdata:end
code: Receive-Req-3
-->

<!-- dreamdata:begin
code: Receive-Req-4
-->

### Identify an interrupted submission

`Receive-Req-4` · Within `SCP-Bnd-3` · When an authorized caller needs to determine a prior outcome

The Core MUST make an operation identifier available through authorized diagnostics. Support lookup by that identifier and, when the caller received none, by project, authorized submitter and exact proposed ref transitions with the known baseline evidence. Retain the affected archive identities, introducing commits, decision time, accepted snapshot or refusal grounds and any safe diagnostic reference. Distinguish a proven commitment, proven refusal, an outstanding decision, no matching evidence and multiple possible matches.

Return a proven earlier outcome on reconciliation without replaying any effect, even after later pushes. Recheck current authorization before disclosing it. A repeated Git command can send no updates or present a new request. Evaluate any new request against the current baseline. Never infer success or permission to reuse an identity from a missing reply, unchanged tip or absent lookup result. Uncertainty blocks reliance until resolved. A normal successful push needs no follow-up operation.

<!-- dreamdata:end
code: Receive-Req-4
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

The Core MUST preserve accepted Git objects, ref snapshots, registrations, prior generation evidence, exact annotated Markdown, both histories, rules, evaluation inputs, results and decision provenance. Distinguish an immutable identity from every observed whole-file state under it. Retrieve by project, accepted snapshot, commit, archive and optional node. Report ambiguous or unavailable selections without substitution. The original annotated source governs document facts.

<!-- dreamdata:end
code: Archive-Req-1
-->

<!-- dreamdata:begin
code: Archive-Req-2
-->

### Preserve independent copies

`Archive-Req-2` · Within `SCP-Bnd-4` · When registration or a push proposes new historical states

Before publication the Core MUST stage independently readable source bytes and provenance for every covered state, including revisions and companions absent at the tip. Keep these records independent of the object stores, working trees, reflogs, credentials and continued availability of both the original and managed repositories. When an exact external source is indispensable to a covered answer, retain the authorized source state, fragment, provenance and authority needed to reproduce that answer offline. If required material cannot be lawfully retained or verified, withhold the dependent determination. A mandatory preservation gap blocks admission. Verify by independent read-back, byte comparison and an independently computed whole-file digest with its algorithm. On acceptance permanently retain these records, commit and ref mappings, generation and admission evidence, histories, links, rules, decisions, retirements and returns in the archival database. Retrieval MUST survive loss of either or both live repositories and all derived indexes. Never substitute a digest or Git identifier for source bytes. Rejection publishes no candidate data.

<!-- dreamdata:end
code: Archive-Req-2
-->

<!-- dreamdata:begin
code: Archive-Req-3
-->

### Ingest the complete history

`Archive-Req-3` · Within `SCP-Bnd-4` · When registration or a push presents a commit graph

The Core MUST record project identity, accepted ref observations, each commit and all parents, historical paths, blob identifiers, independently computed byte digests, archive identities, exact status sequences and snapshot associations. Derive introduction, change, movement, disappearance and reappearance relative to each parent. Preserve unchanged membership and all earlier whole-file snapshots without duplicating inherited events. Track origin and admission separately even when both occur in one transaction. Preserve the evidence for any movement and expose ambiguity. Record ref-specific changes in effective membership independently of shared commit ancestry. Ingest earlier removals under the rules then applicable. Require all evidence mandatory at that time. Distinguish verified prior retirement from mere historical absence. Never infer permission from a missing path.

<!-- dreamdata:end
code: Archive-Req-3
-->

<!-- dreamdata:begin
code: Retire-Req-1
-->

### Record retirement separately

`Retire-Req-1` · Within `SCP-Bnd-4` · When a document is proposed for retirement from development

The Core MUST maintain retirement outside the document for eligible shared non-H, non-L records and their eligible companions. Record the project, affected line of development, archive, path, exact prior state, actor, authority, reason, time and outcome. Track tree presence, archival preservation, retirement, Approval, Progress, applicability and supersession separately.

An authorized project MAY remove a file it no longer needs from a particular development tree after satisfying `Retire-Req-2` and `Retire-Req-3`. This requires no successor. It changes no source byte, lifecycle event, relationship, historical decision or other branch. The identity stays reserved and protected. A request, checkout, absence, status change or supersession alone never establishes retirement.

<!-- dreamdata:end
code: Retire-Req-1
-->

<!-- dreamdata:begin
code: Retire-Req-2
-->

### Verify before removal

`Retire-Req-2` · Within `SCP-Bnd-4` · When a proposed change would retire an identity from a development tree

The Core MUST verify an authorized decision that the exact document is no longer needed in that tree. Check identity, prior path, baseline, retained obligations and applicable removal authority. Before accepting removal, preserve and read back all covered states, verify bytes, digests, histories and relationships, and establish continued resolution of required references. Include states introduced earlier in the same submission. Demonstrate retrieval from the independent archive, including each referenced fragment and prior status snapshot required for reconstruction. Bind eligibility to the exact removal, parent state and verified preservation evidence. Block stale, prohibited or unverifiable requests. Ordinary Git removal permission alone is insufficient.

<!-- dreamdata:end
code: Retire-Req-2
-->

<!-- dreamdata:begin
code: Retire-Req-3
-->

### Finalize a committed removal

`Retire-Req-3` · Within `SCP-Bnd-4` · When a candidate commit omits a previously observed governed path

The Core MUST compare every parent and distinguish an authorized move, a branch where the identity never appeared and a demonstrably inherited retirement from a new disappearance. One absent parent cannot justify dropping another parent’s live file. A relocation MUST satisfy `History-Req-5`. An unexplained copy cannot establish continuity. Require verified retirement for each new removal under this contract. Accept qualifying removals through ordinary Git push with evidence already held or supplied in the submission. Recheck authority and preservation. Finalize retirement atomically with the matching accepted commit, recording parents, scope and archive snapshot. Reject unexplained deletion, even if later repaired. No request alone deletes a file.

<!-- dreamdata:end
code: Retire-Req-3
-->

<!-- dreamdata:begin
code: Retire-Req-4
-->

### Classify reappearance

`Retire-Req-4` · Within `SCP-Bnd-4` · When an absent identity is observed again

The Core MUST distinguish reading an earlier snapshot from returning a retired document to a tree. A checkout changes no decision. Require express authority for that tree and the exact preserved version with its complete applicable accepted history. Compare identity, bytes, both histories, ancestry and path. Reject unauthorized reintroduction, identity collisions, stale tails and conflicting merges.

If another branch advanced the history, verify the provenance of those operations before accepting their inclusion. Retain the original appends exactly once. Bind the return to its project, affected line of development, prior retirement, path, exact restored snapshot, commit, actor, authority, UTC time and outcome. Publish it with the matching accepted tree transition. Preserve all earlier retirements and the original registration.

<!-- dreamdata:end
code: Retire-Req-4
-->

<!-- dreamdata:begin
code: Retire-Req-5
-->

### Check the effect on each development tree

`Retire-Req-5` · Within `SCP-Bnd-4` · When a development ref is created, advanced or recreated, even without new Git objects

In addition to checking commit parents, the Core MUST compare each affected development ref’s prior accepted tree and proposed tree. Use the retained baseline for a recreated ref. Inspect intervening changes even if all commits are already stored or the two tips contain identical files. A new ref with no prior membership inherits the history it selects. Deleting a ref alone is governed by `History-Req-2`.

For each affected tree, verify that a retirement, return or relocation already covers the transition in that scope or require separate authority and evidence under the applicable removal, return or relocation rules. A fast-forward or merge alone grants no such authority. Record a newly authorized effect once at the accepting ref transition, preserving the commit and earlier scopes. An inherited decision adds no event. A new scope cannot change what a previously observed snapshot meant. Apply the original rules to historical removals under `Archive-Req-3`.

Reject the whole submission if any required tree transition lacks authority, continuity or verified preservation.

<!-- dreamdata:end
code: Retire-Req-5
-->

<!-- dreamdata:begin
code: AsOf-Req-1
-->

### Reconstruct a commit

`AsOf-Req-1` · Within `SCP-Bnd-4` · When a client selects a registered project and a recorded commit

The Core MUST reconstruct the governed tree, exact contents, both histories, applicable governance and decisions, relationships, dependencies, prior retirements, returns and applicable historical references at that commit. Use verified ancestry, all merge parents and scoped decision evidence. Identify the repository, commit, all relevant parent edges, ref context where needed, sources, coverage and gaps. Distinguish the state represented by the commit from the acceptance time and any later ref-specific decisions. For a ref-specific answer, use the selected accepted observation of that ref. A shared commit alone never assigns a retirement or return to every branch. Separate tree membership from archival availability. Exclude later and sibling-only events. An authorized return includes the preserved events it demonstrably restores, starting at that return and without changing earlier answers. Report ambiguous or incomplete evidence without asserting a complete answer. Support the same reconstruction from verified archival records alone, including status changes under one archive code. If several ref observations cannot be distinguished by commit alone, request the missing selection or return an explicit ambiguity.

<!-- dreamdata:end
code: AsOf-Req-1
-->

<!-- dreamdata:begin
code: Audit-Req-1
-->

### Reconcile Git and archive

`Audit-Req-1` · Within `SCP-Bnd-4` · When registration, admission, recovery or an authorized audit checks consistency

The Core MUST reconcile the existing managed history and archive in both directions against the accepted baseline. Separately compare the candidate graph with staged records. Check corresponding derived data, refs, ancestry, paths, blobs, independent digests, source bytes, registration and admission records, lifecycle snapshots, typed edges, retirements and returns. Identify the last verified coverage for an unavailable or incomplete source. Offline retrieval alone cannot establish current Git consistency. Distinguish authorized removal, absence before introduction, branch differences, unexplained loss, incomplete history and unavailability. A local checkout cannot change accepted history.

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

The Core MUST maintain rebuildable SQL indexes over documents, nodes, spans, versions, registrations, project admissions, commit and parent mappings, historical paths, typed outgoing and derived incoming links, lifecycle events, retirements, returns, validation and evidence. Support traversal in both directions, independently ordered histories and decisions effective at the selected point. Return exact source addresses, provenance and coverage limits. Distinguish a missing record, unavailable source, empty result and incomplete query. Derived records never override originals.

<!-- dreamdata:end
code: Query-Req-1
-->

<!-- dreamdata:begin
code: Query-Req-2
-->

### Search original text

`Query-Req-2` · Within `SCP-Bnd-4` · When a full-text search is requested

The Core MUST support nonempty, case-sensitive literal searches of archived Markdown with filters for project, snapshot, classification, context and entry type. Return every matching zero-based half-open byte range within the original source, including overlaps. Identify the exact project, snapshot, commit where applicable, archive and path with each result. Within a project, order by archive, path and starting byte, breaking ties by snapshot identity and commit identity in bytewise order. Keep distinct snapshot matches separate. Reject empty queries. Respect access and locality restrictions.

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

The Core MUST protect the prior state, prevent mixed snapshots and expose the durable outcome after restart. Reconcile project bindings, managed Git, document registrations, archived originals, retirements, returns, outcomes and derived views before serving dependent results. Require the equivalent reconciliation within offline local custody. Keep independently verified historical reads available. For every persistent operation keep a durable identity and prior state sufficient for reconciliation. Return a proven result by that identity or, for Git submissions, a unique match under `Receive-Req-4`. Never duplicate a committed effect. An uncommitted operation requires fresh checks before resumption.

<!-- dreamdata:end
code: Recovery-Req-2
-->

<!-- dreamdata:begin
code: Recovery-Req-3
-->

### Rehearse storage changes

`Recovery-Req-3` · Within `SCP-Bnd-4` · When a persistence change or migration is prepared for deployment

Maintainers MUST rehearse on an isolated representative copy. Record starting versions and state, expected changes, invariants, stop conditions, recovery and verification steps. Exercise interruption, rollback, restart, retry and restoration. Compare source bytes, identities, generation and registration records, ancestry, refs, histories, retirements, returns, relationships, indexes, queries and durable outcomes. Preserve failure evidence. Suspend deployment on any unresolved integrity or recovery discrepancy.

<!-- dreamdata:end
code: Recovery-Req-3
-->

<!-- dreamdata:begin
code: Recovery-Req-4
-->

### Configure an additional recovery destination

`Recovery-Req-4` · Within `SCP-Bnd-4` · When the Core is installed or a recovery destination is configured

The Core MUST natively support authorized configuration, inspection, replacement and disabling of a recovery destination outside the failure boundary of primary physical storage. Additional custody MUST be disabled until explicitly configured. The Core MUST retain the last authorized setting across restart, rechecking the effective destination before use. With no such destination, installation and ordinary operations MUST remain supported, including registration, admission, retrieval, audit and mandatory recovery. No additional device, external backup product or remote storage service is a prerequisite.

The Core MUST verify the destination’s identity, access restrictions, retention authority and independence from loss of the primary device before claiming independent coverage. A different path or logical partition on that device is insufficient. It MUST reject an unauthorized or unverified change without replacing the last valid configuration. A disabled or superseded destination MUST receive no new captures under that configuration. Disabling or replacing a destination grants no deletion authority. Every configuration MUST preserve `Archive-Req-2`, `Audit-Req-2` and `Recovery-Req-2`.

<!-- dreamdata:end
code: Recovery-Req-4
-->

<!-- dreamdata:begin
code: Recovery-Req-5
-->

### Create and verify a recovery point

`Recovery-Req-5` · Within `SCP-Bnd-4` · When additional custody is configured and an authorized backup or verification is requested

The Core MUST natively capture and independently verify a consistent accepted project state. It MUST pin one snapshot and its durable decision throughout capture. Bind the project, destination, scope and decision to the exact managed Git objects and refs, project binding, archival sources, histories, prior decisions and inputs needed to rebuild derived views. Distinguish included, excluded and unavailable material. A missing required part precludes credit for that scope.

Before writing any protected data, the Core MUST verify the effective destination, active configuration, physical independence, retention rights and current authority over every included source and partition. It MUST maintain these guarantees through transfer and recheck them before crediting the point. Stop on substitution, loss of proof or withdrawal. Keep incomplete data private. An unfinished or failed attempt MUST NOT replace an earlier verified point. Exclude Local Only material from shared backups and credentials from manifests. A backup grants no access to accepted data.

The Core MUST independently read back the destination, compare exact bytes, digests and provenance with the pinned originals, and verify reconstruction of the claimed scope. Before reporting success, durably record the verified point and its evidence so that origin, coverage and integrity can be authenticated after loss of the primary device, independently of claims in the selected copy. Resolve interrupted outcomes under `Recovery-Req-2`.

<!-- dreamdata:end
code: Recovery-Req-5
-->

<!-- dreamdata:begin
code: Recovery-Req-6
-->

### Report protection and handle loss of the destination

`Recovery-Req-6` · Within `SCP-Bnd-4` · When recovery status is requested or protection changes

The Core MUST report to authorized operators whether additional custody is disabled, configured but unverified, verified for a stated scope, or degraded. Distinguish present reachability from past verification. Identify the destination, physical loss exposure, latest verified point for each covered scope, snapshot and decision, UTC verification time, exclusions, failures, pending work and any later accepted interval outside verified coverage. Show an absent point explicitly. Unknown limits MUST be explicit. A past success cannot establish current availability or protection of later decisions.

For an enabled destination, loss, substitution, capacity exhaustion, interruption or failed verification MUST result in degraded status and withholding of affected recovery claims. The Core MUST retain prior verification records, surviving verified copies and failure evidence. It MUST identify unavailable or lost copies explicitly. A verification record cannot stand in for lost bytes. The Core MUST require renewed verification before restoring credit. Loss of optional storage alone MUST NOT block ordinary operations. Any failure of mandatory integrity, preservation or decision evidence still blocks dependent use. The Core MUST NOT report unverified work as recoverable.

<!-- dreamdata:end
code: Recovery-Req-6
-->

<!-- dreamdata:begin
code: Recovery-Req-7
-->

### Restore from additional custody

`Recovery-Req-7` · Within `SCP-Bnd-4` · When an authorized operator selects a recovery point for restoration

The Core MUST provide native restoration under verified recovery authority. It MUST authenticate the selected point, its identity, scope and provenance against trusted evidence that survives loss of primary storage. Compare the supplied bytes and independently computed digests against that evidence. An internally consistent copy alone is insufficient. Preserve conflicting evidence, reconstruct in isolation and compare the project binding, refs, objects, archive, decisions and rebuilt views. Resolve interrupted operations under `Recovery-Req-2`. Restoration alone cannot reactivate credentials, permissions or endpoints.

The Core MUST NOT introduce history, rewind accepted work or infer absence of later decisions from a backup. Before publishing, it MUST serialize with conflicting changes and revalidate authority, source integrity, current project identity and the latest proven decision through commitment. If later acceptance is proven, include the entire verified continuation or withhold publication. If freshness, completeness or continuity cannot be proven, preserve uncertainty, permit only independently verified authorized reads and withhold affected writes and disputed answers.

The Core MUST publish only the fully reconciled result, once. A failed attempt MUST preserve the prior state and all surviving evidence. A retry MUST resolve the earlier outcome before acting.

<!-- dreamdata:end
code: Recovery-Req-7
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

The Core MUST trace findings to exact baselines, `answers` targets, proposals, decisions, actors, grounds and outstanding work. Distinguish declined, deferred, unresolved and adopted material. For adoption require a fresh receiving version and exact `incorporates` links. Partial decisions require specific change targets and never approve a larger proposal. Recheck affected anchors after baseline changes. Compare each authorized change with the receiving text using explicit mappings and rules. Require omissions, divergences, failed checks and remaining work to appear in a separate eligible record with their dispositions. Withhold an affected adoption claim while a material difference remains unresolved. Flag unrelated edits lacking a separate basis. Ordinary revisions need no proposal. Leave substantive equivalence to authorized review. Adoption establishes no product verification.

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

The Core MUST persist separate checkpoints by reviewer, project, version, entry and exact reviewed snapshot. For the selected snapshot, partition its entries into reviewed and unread using that reviewer’s marks for that snapshot. A prior mark remains visible with its original anchor and grants no review credit on another snapshot.

Compare the selected snapshot with the named baseline by logical identity. Return added and removed sets. For surviving entries, report movement separately from changed or unchanged content. Count an identity once per category. Flag changes in content, status, governing context or dependencies for reassessment. Movement alone does not trigger that flag. A checkpoint changes no source, lifecycle event or binding decision.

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

Evaluate each requirement in full using all its named criteria. `AsOf-Crit-2` adds a concrete reconstruction case to `AsOf-Crit-1`. Criteria describe expected observations. They report no product execution.

For product use of the registration rule, use a fixture with an explicitly authorized, compatible release and profile. Test the limited DreamData development decision and earlier authority separately. A fixture cannot activate a real policy. Record the exact inputs, applicable authority, expected state, actual observations, retained evidence and any limits for each performed check.

Use isolated fixtures with otherwise valid inputs and authorized actors except for the condition under test. Pass requires every stated outcome. Exact comparisons allow zero differences. Expected rejection requires the correct reason and unchanged protected state. Account separately for required refusal evidence, independent edits and any continuing safety restrictions. An unknown outcome cannot count as a proven refusal. A demonstrated violation fails. An observation without a decisive outcome is inconclusive. An unexecuted case remains a gap. Missing evidence leaves the dependent compliance check unresolved. Inapplicability requires a recorded basis. Specification review requires full criterion coverage and recorded resolution of material ambiguities. Implementation, independent verification and release remain separate undertakings.

**Shared checks for the ten new pairs.** For each of `Recovery-Crit-4` through `Recovery-Crit-7`, `Registry-Crit-3` through `Registry-Crit-5` and `Local-Crit-3` through `Local-Crit-5`, also apply `API-Crit-1` and `API-Crit-2` with their full decision standards. Exercise each applicable operation through the Rust library, CLI and native bindings under `API-Req-1`. Compare versioned results, authority and effects. Apply `Auth-Req-1` and `Auth-Req-2` at every affected step. No operation supplies its own permission.

Exercise each applicable preview under `API-Req-2` without acquiring control, changing custody or committing work. Change an input or grant before execution. Require fresh checks and safe refusal on a stale basis. Retain exact before and after states, permitted diagnostics and interruption traces under current access restrictions. Demonstrate a working positive case for each capability under permitting authority. For exceptional offline recovery, also demonstrate that a binding requirement to reconcile both ends blocks continuation when it cannot be met.

**Registration trials.** Run the conditions in `Registry-Crit-4` separately. First keep a competing client active before acquisition. Then introduce competition during acquisition. Require a stop before staging whenever competition persists or exclusion cannot be verified. In a separate successful acquisition, attempt access through aliases and previously open handles while provisional settings exist. Verify that competing attempts can neither change the protected input nor use the provisional settings. For `Registry-Crit-5`, distinguish a durable decision awaiting reconciliation from safe completion. Verify automatic release after completion without a second operator request.

**Recovery trials.** For `Recovery-Crit-4`, repeat mandatory interruption recovery under `Recovery-Crit-2` without an additional destination. For `Recovery-Crit-5` inspect the shared inventory and manifest for excluded Local Only material and credentials. Require that no Local Only data enters the shared backup and that no credentials appear in the manifest. For `Recovery-Crit-5` and `Recovery-Crit-6`, select an earlier verified point after later work has been accepted. Disconnect and reconnect its destination. Verify that exact point against independent evidence in separate runs with intact and damaged bytes. A fresh capture cannot validate the earlier point. Only the intact point can regain credit after successful verification, and only for its proven scope and decision. Later work remains outside that point’s coverage.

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

`Design-Crit-2` · Checks `Design-Req-2` · Inspect all dependencies and shared state, tracing one push through each component to the archive and derived views. Inject a cycle, private storage access, a duplicated validity rule, an unowned writer and a dependency on temporary software. · Pass only if all five defects fail, each responsibility has a separate contract, publication remains atomic, shared state has explicit synchronization and no client or storage engine controls document semantics.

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

`API-Crit-2` · Checks `API-Req-2` · Preview project setup, a document introduction, a successor, an append and a retirement. Change a prerequisite before submission. Also submit a valid push without preview. · Pass only if previews preserve protected state, all predictable effects match unchanged inputs, stale assumptions confer no permission and direct submission works.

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

`Link-Crit-1` · Checks `Link-Req-1` · Exercise reciprocal references, an omitted mandatory link, reversed direction, `promotes` in a local archive, a floating target, a missing fragment and a historical spelling used as a current alias. Compare a disproved prerequisite, a target missing from the selected record and a known but inaccessible target. · Pass only if valid cycles terminate, historical verbs retain their original meanings, invalid assertions fail and each missing or inaccessible source has its own diagnostic. Uncertainty withholds the dependent claim.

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

`Evidence-Crit-1` · Checks `Evidence-Req-1` · Compare a plan, an unrun target marked `verifies`, interruptions before and after an indecisive observation, a failure followed by a pass and changes in configuration, criterion and target. · Pass only if links identify the correct subjects, the unrun claim fails, the unobserved attempt remains a gap, the indecisive observation is inconclusive, both retry results survive and changed conditions require reassessment.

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

`Policy-Crit-1` · Checks `Policy-Req-1` · Replay an earlier valid act, a revoked policy, a pending successor with active Progress, valid issuance, a disputed grant and another project. Compare independently established bootstrap authority with an unexplained condition and an activation relying on its own first registration of the policy. Test an owner designation without a Core transaction and an offline recovery subject to mandatory reconciliation of both ends. · Pass only if prior meanings survive, pending or revoked authority confers no permission, issuance operates prospectively and project rules stay within jurisdiction. Only independently established authority permits reliance. Proven historical effects survive without fabricated registration. An unmet reconciliation requirement blocks writes.

<!-- dreamdata:end
code: Policy-Crit-1
-->

<!-- dreamdata:begin
code: Policy-Crit-2
-->

### Check the release transition

`Policy-Crit-2` · Checks `Policy-Req-2` · Compare a covered alpha development act without a new universal revision, an act beyond the owner’s grant and a product claim based on that decision alone. For product activation compare a proposal alone, specification approval alone, an authorized pair immediately before and at its effective instant, a stale scope delegation, a stale reverse selection and an omitted prerequisite. Compare a valid formal incorporation under a permitting release with claims missing release authority, profile eligibility for an H companion or exact adoption links. Include a previously generated draft. · Pass only if the verified development decision applies exactly within its scope. Product activation requires the complete authorized release and compatible pair at the declared instant. Premature or inconsistent selections fail. Only the authorized and eligible incorporation with exact links receives credit. The earlier draft stays protected.

<!-- dreamdata:end
code: Policy-Crit-2
-->

<!-- dreamdata:begin
code: Auth-Crit-1
-->

### Challenge attribution

`Auth-Crit-1` · Checks `Auth-Req-1` · Compare an authenticated owner acting within reserved powers, an owner name in metadata alone and an attempt to delegate a reserved decision. Challenge a valid direct grant with expired, withdrawn, onward, self-granted and out-of-scope claims. Try a push under local commit authority and live access under a development assignment. · Pass only if the verified owner and the authorized delegate succeed within their respective powers and all unsupported actions fail.

<!-- dreamdata:end
code: Auth-Crit-1
-->

<!-- dreamdata:begin
code: Auth-Crit-2
-->

### Revoke access after archival

`Auth-Crit-2` · Checks `Auth-Req-2` · Allow a historical read, withdraw the grant and repeat through a direct lookup, reverse link, cached comparison, search, count and diagnostic. Query the same point through a second authorized account. · Pass only if the withdrawn grant reveals no restricted material, the authorized account can still reconstruct the earlier decision and neither the original nor its historical permissions change.

<!-- dreamdata:end
code: Auth-Crit-2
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
code: Local-Crit-2
-->

### Transfer a registered local record

`Local-Crit-2` · Checks `Local-Req-2` · Offline, transfer an editable candidate, register it and register a companion against it. Interrupt and retry acceptance. Hand off both protected records and a valid pre-service record. Try a conflicting destination, competing history tails, an in-place content correction and an authorized single append with proven continuity. · Pass only if each new registration occurs once, handoff preserves local classification and prior protection without creating registrations, uncertainty blocks competing writes, the correction fails and the valid append survives without Git or network access.

<!-- dreamdata:end
code: Local-Crit-2
-->

<!-- dreamdata:begin
code: Local-Crit-3
-->

### Separate recovery from ordinary handoff

`Local-Crit-3` · Checks `Local-Req-3` · Request offline recovery after proven device loss and, separately, verified unavailability. Repeat with the former custodian able to participate, an unsupported loss claim, ordinary write permission only, an expired operator grant, a mandatory live reconciliation rule, a missing recovery decision and an unauthorized recipient. Compare an ordinary directed handoff. · Pass only if eligible and separately authorized requests reach continuation assessment, all others are refused or held, opening a case cannot enable writes, ordinary handoff still reconciles both ends and no local evidence leaves authorized custody.

<!-- dreamdata:end
code: Local-Crit-3
-->

<!-- dreamdata:begin
code: Local-Crit-4
-->

### Challenge continuity with a copied writer

`Local-Crit-4` · Checks `Local-Req-4` · Present a proven latest predecessor with independent exclusion evidence. Repeat with a stale but internally valid backup, an unseen later append revealed by a separate record, an unresolved operation, competing successors, identical restored copies and a former writer that can still exercise its authority. · Pass only if the proven latest state with enforceable exclusion qualifies, ambiguous copies cannot become writable, and every unsupported case remains suspended without changing source bytes or histories.

<!-- dreamdata:end
code: Local-Crit-4
-->

<!-- dreamdata:begin
code: Local-Crit-5
-->

### Recover once and test a returning custodian

`Local-Crit-5` · Checks `Local-Req-5` · With independent proof recover offline without additional custody and try a new authorized append. Race valid requests, revoke authority, or restore contact with the former custodian before commitment. Interrupt each persistent boundary and retry after a lost reply. Return an unchanged former copy and then a divergent one after commitment. Try an append after loss of exclusion. · Pass only if a valid recovery enables exactly one successor and one separately authorized append, pre-decision return stops exceptional recovery, withdrawal and uncertainty confer no authority, replay changes nothing and no recovery changes the documents. Former authority stays invalid after commitment. Divergence or lost exclusion suspends affected writes and preserves all evidence.

<!-- dreamdata:end
code: Local-Crit-5
-->

<!-- dreamdata:begin
code: Generation-Crit-1
-->

### Correct one candidate repeatedly

`Generation-Crit-1` · Checks `Generation-Req-1` · Save, preview and correct a candidate, reconstruct authorized unpublished commits, submit to an unrelated remote in a fixture and then try a rejected and a successful DreamData push. Repeat from a second workspace under the accepted code and examine a coding-agent push and an ungranted reset under DreamData policy. · Pass only if the first acceptance alone consumes the code, the rejected candidate remains editable if still unused, a generated copy never reopens and neither prohibited action qualifies.

<!-- dreamdata:end
code: Generation-Crit-1
-->

<!-- dreamdata:begin
code: Generation-Crit-2
-->

### Locate the first durable acceptance

`Generation-Crit-2` · Checks `Generation-Req-2` · Observe the identity before transfer, after validation, after an aborted transaction and after a durable commit with its reply suppressed. Reconnect, retry, fetch and attempt a whitespace correction on the unreviewed draft. · Pass only if the first three observations show no new registration, the last shows one protected introduction with all required evidence, retry preserves its original time and the correction requires a fresh code.

<!-- dreamdata:end
code: Generation-Crit-2
-->

<!-- dreamdata:begin
code: Generation-Crit-3
-->

### Replay historical admission

`Generation-Crit-3` · Checks `Generation-Req-3` · Admit a valid older version generated before service availability, a version already retired at import and a new candidate. Repeat with missing origin evidence, a concealed prior violation and an attempt to treat a legacy draft as preliminary. Under applicable DreamData governance, use distinct project and local service boundaries. Test an act before, at and after each boundary and one of uncertain order. Compare a confirmed provisional finding with stale proof and refusal. Discover older work after activation and try repeat setup and ordinary admission. · Pass only if earlier valid acts keep their original authority and times, the new candidate follows the selected rule, the gap is unresolved, both violations fail and admission fabricates nothing. Only proven earlier acts qualify as pre-service. Unknown order blocks dependent acceptance. The records distinguish occurrence, compliance and effect and separately identify generation, observation, recognition and admission. Only confirmation at commitment finalizes the provisional finding. Stale proof blocks dependent admission. Late discovery follows ordinary admission without reopening bootstrap or moving either boundary.

<!-- dreamdata:end
code: Generation-Crit-3
-->

<!-- dreamdata:begin
code: Generation-Crit-4
-->

### Compare the reviewed and submitted sources

`Generation-Crit-4` · Checks `Generation-Req-4` · Inspect the author’s findings, corrections, final comparison and introductory commit for a push and an initial import. Compare a reviewed source, an unexamined change after review, an intermediate draft in ancestry and a successful push with no review evidence. · Pass only if the matching reviewed source qualifies, the later edit needs another check, the committed draft followed by a correction fails admission and missing review evidence leaves the authoring claim unresolved.

<!-- dreamdata:end
code: Generation-Crit-4
-->

<!-- dreamdata:begin
code: Version-Crit-1
-->

### Compare successors

`Version-Crit-1` · Checks `Version-Req-1` · Try a generated draft typo in place, a moved entry in a successor, a split, a retired code and an unrelated higher number. · Pass only if the typo and reuse fail, surviving codes remain stable, the split accounts for every identity and only explicit valid replacement changes lineage.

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

`Event-Crit-2` · Checks `Event-Req-2` · Preview both histories, race an Approval request against a Progress request, revoke permission after preview, change whitespace and submit stale, batched, corrective, misplaced and malformed requests. Apply one authorized insertion and remove it only from a comparison copy. · Pass only if preview preserves the source, the uncontested append succeeds, at most one competitor succeeds, invalid requests change nothing, the copy reproduces every prior byte including all six boundaries and the accepted event remains in place. Any immutable-content digest stays unchanged.

<!-- dreamdata:end
code: Event-Crit-2
-->

<!-- dreamdata:begin
code: Event-Crit-3
-->

### Delay acceptance

`Event-Crit-3` · Checks `Event-Req-3` · Prepare both initial events, delay admission and compare the submitted and archived bytes and the external acceptance record. Try a missing initial event, an introduction already pending, a substituted commit time and an extra registration field. · Pass only if the valid snapshot retains both original times and histories byte for byte, its separate acceptance time matches the durable decision and every invalid variant fails.

<!-- dreamdata:end
code: Event-Crit-3
-->

<!-- dreamdata:begin
code: Event-Crit-4
-->

### Bind a review request to exact bytes

`Event-Crit-4` · Checks `Event-Req-4` · Under a permitting profile submit an introduction and a separate evidenced `pending` commit together. Test separate acceptance followed by two valid requests from the same actor. Import a pre-service generation and later review request valid under the earlier rules. Try changed candidate bytes, a profile requiring prior acceptance, reliance on a future approval and two events in one request. · Pass only if the three valid sequences retain distinct snapshots and the original basis for each action, each invalid submission has no effect and each accepted event traces to its immediate predecessor.

<!-- dreamdata:end
code: Event-Crit-4
-->

<!-- dreamdata:begin
code: Service-Crit-1
-->

### Run on a host without Git

`Service-Crit-1` · Checks `Service-Req-1` · On a clean server without a Git installation, user Git configuration or separate daemon, start the service, register a complete repository, fetch and push from a separate standard client, verify, maintain, recover and restart. Inspect executable and dependency resolution. · Pass only if the complete sequence works with the distributed runtime alone, all components are accounted for and only the Core controls accepted state.

<!-- dreamdata:end
code: Service-Crit-1
-->

<!-- dreamdata:begin
code: Service-Crit-2
-->

### Exercise service transitions

`Service-Crit-2` · Checks `Service-Req-2` · Inspect readiness, change a binding, supply invalid configuration, stop during a fetch and during publication, and restart after an interrupted decision. Withhold outcome evidence at restart, then restore it. Test an unauthorized management request. · Pass only if readiness reflects actual recoverability, invalid configuration leaves the last valid configuration intact or the affected service closed, no new work starts while draining, connections terminate or finish consistently and unauthorized changes fail. Unavailable proof keeps dependent access suspended. Once proof is restored, restart recovery presents one verified outcome per transaction.

<!-- dreamdata:end
code: Service-Crit-2
-->

<!-- dreamdata:begin
code: Service-Crit-3
-->

### Maintain a repository during use

`Service-Crit-3` · Checks `Service-Req-3` · Run maintenance during a pinned fetch and an interrupted push, including an old retained tag, a retired file and an object with uncertain retention. Compare all retained objects, refs and archive mappings before and after recovery. · Pass only if no live or retained input is lost, uncertainty prevents reclamation, active reads remain consistent and maintenance alone changes no accepted fact.

<!-- dreamdata:end
code: Service-Crit-3
-->

<!-- dreamdata:begin
code: Transport-Crit-1
-->

### Round-trip with ordinary clients

`Transport-Crit-1` · Checks `Transport-Req-1` · Use a standard Git client to discover and clone over HTTPS, push multiple refs without requesting atomic mode, fetch from a second client and inspect capabilities and status. Repeat with an unsupported request, a malformed pack and two valid ref commands of which the second violates server policy. · Pass only if authorized round-trips preserve exact refs and objects, the invalid requests never publish, the client can identify failure and no helper or alternate transport is needed.

<!-- dreamdata:end
code: Transport-Crit-1
-->

<!-- dreamdata:begin
code: Transport-Crit-2
-->

### Inspect every listener

`Transport-Crit-2` · Checks `Transport-Req-2` · Check default IPv4 and IPv6 bindings where available, attempt access from a second host, authorize one wider address and project, then exercise an invalid certificate, conflicting port, wrong project, plaintext request and unauthorized reconfiguration. · Pass only if defaults expose only loopback, only the approved expansion works with a verified endpoint, invalid cases cannot exchange repository data, a failed bind does not widen access and credentials remain private.

<!-- dreamdata:end
code: Transport-Crit-2
-->

<!-- dreamdata:begin
code: Access-Crit-1
-->

### Separate access from decision authority

`Access-Crit-1` · Checks `Access-Req-1` · Exercise anonymous, read-only, wrong-project, restricted-ref, expired and withdrawn grants. Use different submitter and event actors with and without evidence. Withdraw write authority between discovery and publication. · Pass only if each granted operation succeeds within scope, unauthorized requests fail, reads grant no write or decision rights, every required actor is independently established and no denied result discloses protected data.

<!-- dreamdata:end
code: Access-Crit-1
-->

<!-- dreamdata:begin
code: Access-Crit-2
-->

### Read during publication

`Access-Crit-2` · Checks `Access-Req-2` · Pause publication while one client fetches and another requests an unpublished object by identifier. Repeat with concealed refs, a restricted ancestor, a cached response under a different grant and a fresh fetch after publication. · Pass only if every successful response comes from one permitted snapshot, all forbidden content stays inaccessible, incompatible reads fail cleanly and the new snapshot is available after publication.

<!-- dreamdata:end
code: Access-Crit-2
-->

<!-- dreamdata:begin
code: Limit-Crit-1
-->

### Exercise each configured maximum

`Limit-Crit-1` · Checks `Limit-Req-1` · For each configured maximum N above one, try usage of N − 1, N and N + 1 units. Exercise the smallest valid maximum of one separately. Mix initial registrations and pushes across projects at the service limit. Exercise concurrent requests for one project at its own limit. For time, measure from request entry and set the final check exactly at N milliseconds and then a fraction of a millisecond beyond N. Separately delay the result of a timely decision request past N. Try a missing or zero limit, excessive expansion, cancellation, exhausted storage and an interrupted worker. · Pass only if within-limit controls proceed, invalid settings never take effect, service stays closed without valid settings and no entry path exceeds either concurrency maximum. Any excess detected before dispatch, including a fractional time excess, prevents acceptance. Late outcomes are reconciled, accounting remains isolated and worker capacity is recovered without freeing required recovery data.

<!-- dreamdata:end
code: Limit-Crit-1
-->

<!-- dreamdata:begin
code: Registry-Crit-1
-->

### Inspect a staged clone

`Registry-Crit-1` · Checks `Registry-Req-1` · Register a repository with branches, tags and staged and unstaged edits. Repeat with missing ancestry, an invalid intermediate document, conflicting project identity, wrong destination and unauthorized actor. Provide valid operator confirmation for each otherwise eligible attempt. Preserve staged and unstaged edits without requiring access by another writer during staging. · Pass only if the valid clone independently reproduces the committed graph, local edits stay local and each defective attempt fails without registration or remote changes.

<!-- dreamdata:end
code: Registry-Crit-1
-->

<!-- dreamdata:begin
code: Registry-Crit-2
-->

### Interrupt registration

`Registry-Crit-2` · Checks `Registry-Req-2` · Race two activations. Retry after a new local commit. Try a conflicting destination, an additional push URL, a conflicting rewrite and an attempted source ref change during protected staging. Interrupt before and after the decision with and without a subsequent edit to the remote. Separately simulate loss of exclusion and a changed source ref before the decision. Exercise subsequent independent edits after an interruption without assuming concurrent changes can succeed under verified custody. · Pass only if one identity and one binding result, no retry imports later work and every usable binding has exactly the authorized destinations. Refusals undo only owned provisional changes. Recovery preserves independent edits and any committed decision and blocks access while a conflict prevents completion. Verified custody prevents competing edits. A detected source change or loss of exclusion before the decision prevents commitment on that basis. Uncertain outcomes remain protected until resolved.

<!-- dreamdata:end
code: Registry-Crit-2
-->

<!-- dreamdata:begin
code: Registry-Crit-3
-->

### Observe operator preparation

`Registry-Crit-3` · Checks `Registry-Req-3` · Use each interface with and without a response. Confirm once, repeat after closure, decline or cancel a fresh attempt, let the grant expire, replay a confirmation, and separately change the source, operator or destination. Delay the human response. In another run exceed the processing limit on an active request. · Pass only if every route requires explicit preparation, only a matching live response reaches independent checks, waiting holds no worker or newly acquired custody and each active request retains its applicable limits.

<!-- dreamdata:end
code: Registry-Crit-3
-->

<!-- dreamdata:begin
code: Registry-Crit-4
-->

### Race acquisition and activation

`Registry-Crit-4` · Checks `Registry-Req-4` · Keep a competing client open, start one during acquisition, use an alias, retain a prior handle and attempt concurrent reads of provisional settings and writes to the source during activation. Repeat with an uncontrolled configuration dependency and a quiescent repository with staged and unstaged work. · Pass only if a valid case succeeds, competing access or unverifiable acquisition prevents staging with actionable diagnostics, no rival can affect the snapshot or use provisional settings, and applications, unrelated configuration and local work survive.

<!-- dreamdata:end
code: Registry-Crit-4
-->

<!-- dreamdata:begin
code: Registry-Crit-5
-->

### Observe release and crash recovery

`Registry-Crit-5` · Checks `Registry-Req-5` · Inspect access after success, cancellation and refusal. Interrupt on both sides of custody acquisition, provisional configuration, commitment, completion and release. Repeat with an unavailable outcome, a later independent edit and a lost reply. Force reacquisition, withhold confirmation and then resume the same operation with fresh authorization. After completion remove access to the original and use the managed endpoint. · Pass only if safe outcomes release automatically, uncertainty and delayed confirmation preserve necessary protection, edits survive, recovery never duplicates activation and the endpoint remains usable independently of the original.

<!-- dreamdata:end
code: Registry-Crit-5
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
code: Remote-Crit-2
-->

### Attempt alternate publication

`Remote-Crit-2` · Checks `Remote-Req-2` · Attempt a filesystem push, a direct ref update, a management import and a client write through each non-Git interface. Compare an authorized push, recovery of its exact result and an attempted new tip during recovery. · Pass only if the authorized push alone adds history after activation, recovery restores only the proven result and every bypass preserves accepted state.

<!-- dreamdata:end
code: Remote-Crit-2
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

`Integrity-Crit-1` · Checks `Integrity-Req-1` · At both registration and push, try a clean code-only change, corruption on an untouched branch, an illegal edit repaired at the tip, a classified file renamed to hide its suffix and a bad second parent. Separately offer a valid transfer containing an extra unreferenced object. · Pass only if the clean control succeeds, all defective histories are refused and the extra object alone produces no accessible history, registration or accepted index entry.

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

`History-Crit-1` · Checks `History-Req-1` · Advance one parent. On an older branch try an unrelated code change, a stale append and a merge inheriting the advanced state. After synchronization submit a separate authorized append against the inherited state. Compare two branches inheriting the same append with two independently committed byte-identical appends. Race Approval against Progress and test conflicting identities, rollback and combined appends. · Pass only if unrelated work and genuine inheritance pass without duplication, a separate append after synchronization qualifies and all conflicts, stale writes, rollbacks and prohibited combinations fail.

<!-- dreamdata:end
code: History-Crit-1
-->

<!-- dreamdata:begin
code: History-Crit-2
-->

### Attempt history loss

`History-Crit-2` · Checks `History-Req-2` · Compare a fast-forward, a new ref with bad ancestry, a forced rewrite with an unchanged final tree, a leased rewind, a code-only rewind, a tag substitution affecting governed history and loss of the last retained copy. Test safe deletion and recreation at the retained tip, a valid descendant and an unrelated tip. · Pass only if the fast-forward, safe deletion and both continuous recreations qualify, all invalid changes reject the entire submission and earlier mappings and objects remain retrievable.

<!-- dreamdata:end
code: History-Crit-2
-->

<!-- dreamdata:begin
code: History-Crit-3
-->

### Inspect the sequence

`History-Crit-3` · Checks `History-Req-3` · Compare isolated operations with a combined rename, two appends in one commit, a source and test change together, an invalid intermediate document, missing decision evidence and an older compliant sequence. Under the applicable DreamData policy, omit the purpose of an otherwise valid commit. Compare AI-assisted commits with verified attribution, a truthful fallback naming the assistant and explaining the unavailable address, and neither. · Pass only if compliant sequences retain their commits, prohibited combinations and missing purposes fail, both authorized attribution routes qualify under their respective conditions, absent required attribution fails, missing mandatory evidence blocks reliance and prior history is preserved.

<!-- dreamdata:end
code: History-Crit-3
-->

<!-- dreamdata:begin
code: History-Crit-4
-->

### Count introductions across all refs

`History-Crit-4` · Checks `History-Req-4` · At activation and at push, compare a root add, a one-parent add, an authorized relocation, a shared origin inherited through a merge and a verified return. Try a merge-created add, two identical independent adds, a cherry-picked introduction, an add that changes another path in the same commit, an add followed by a committed content correction, a reverted edit and a competing append on a second parent. · Pass only if each valid origin registers once, inheritance, relocation and return add no registration, every conflict fails even if absent at the tip and one failing ref prevents all publication.

<!-- dreamdata:end
code: History-Crit-4
-->

<!-- dreamdata:begin
code: History-Crit-5
-->

### Compare a move with an independent copy

`History-Crit-5` · Checks `History-Req-5` · Try an authorized relocation under a policy permitting a single move, then a two-commit move with and without permission for temporary overlap. Try an unpaired copy, intervening edit, changed filename and unproven rename. · Pass only if the two fully authorized controls preserve all paths, snapshots and the original identity without registering or retiring it. Each unsupported variant fails as a unit.

<!-- dreamdata:end
code: History-Crit-5
-->

<!-- dreamdata:begin
code: Admission-Crit-1
-->

### Separate admission from approval

`Admission-Crit-1` · Checks `Admission-Req-1` · Submit a compliant draft, a valid report of failure, a mandatory link to an unavailable source, a historical event requiring a successor first seen later with no evidence of its availability at the act, a prerequisite proven absent at the act, an unrelated open review and a forbidden historical edit later reverted. · Pass only if the draft, report and independent work qualify, both unavailable prerequisites block their dependent admissions as unresolved and the disproved prerequisite and historical violation fail.

<!-- dreamdata:end
code: Admission-Crit-1
-->

<!-- dreamdata:begin
code: Receive-Crit-1
-->

### Race and interrupt pushes

`Receive-Crit-1` · Checks `Receive-Req-1` · Submit two valid refs including a retirement. Repeat with both commands received but the second disallowed. In separate fault-free races, send two pushes with independent introductions of the same identity, then two refs sharing one introducing commit. Retry stale requests against a fresh baseline. Interrupt publication separately. · Pass only if the valid pair commits together, refusal preserves all accepted components, exactly one independent origin wins, shared ancestry yields one registration and compatible refs can converge. Interruption never duplicates an effect or exposes partial publication.

<!-- dreamdata:end
code: Receive-Crit-1
-->

<!-- dreamdata:begin
code: Receive-Crit-2
-->

### Inspect sender output

`Receive-Crit-2` · Checks `Receive-Req-2` · Capture Git output for an immutable edit, unexplained removal, missing evidence, stale ref, storage refusal and a multi-ref refusal with one compliant command. Disconnect separately after durable acceptance and after durable refusal. Reconcile both and repeat the ordinary push with no further changes. · Pass only if each connected refusal identifies the safe reason and signals no command as accepted, disclosable document violations identify commit and path, both lost outcomes remain distinguishable and retry duplicates nothing.

<!-- dreamdata:end
code: Receive-Crit-2
-->

<!-- dreamdata:begin
code: Receive-Crit-3
-->

### Interrupt every publication boundary

`Receive-Crit-3` · Checks `Receive-Req-3` · For activation and multi-ref pushes, inject failures at candidate staging, archive read-back, Git preparation, SQL persistence, decision recording, exposure and reply. Before first activation, check for an existing binding and visible history of the new project. Before a push commits, pin a reader to the prior snapshot. In both cases start a fresh read after commitment. Compare all interfaces after restart. In separate runs withdraw or expire a required grant between the last check and the proposed commitment or just after actual commitment. Include a case where their order is unknown. Withhold and restore recovery authority. Include an earlier protected version and an eligible new introduction. · Pass only if no usable new binding or history appears before activation, the pinned read stays on its prior snapshot, no interface mixes snapshots and a fresh read returns the complete decided snapshot once available and is withheld while consistency is unproved. Failure or loss of authority before commitment adds no accepted effect. An unavailable decision store or uncertain ordering yields no unsupported success or refusal and blocks conflicting work pending proof. Later loss of authority preserves the decision. Recovery completes it exactly once under current authority, retaining every accepted state, earlier protection and the original acceptance time for each new registration.

<!-- dreamdata:end
code: Receive-Crit-3
-->

<!-- dreamdata:begin
code: Receive-Crit-4
-->

### Find a lost result after later work

`Receive-Crit-4` · Checks `Receive-Req-4` · Drop the reply, advance the branch again and look up the original transitions without a receipt. Try a known refusal, missing and ambiguous matches, an outstanding decision and an unauthorized lookup. Repeat the original submission. · Pass only if the correct decision is independently recoverable after further changes, other states remain distinct, no protected data leaks and no retry duplicates a registration, event or retirement.

<!-- dreamdata:end
code: Receive-Crit-4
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

`Archive-Crit-2` · Checks `Archive-Req-2` · Register a history containing an already removed revision with a required reference resolved from an authorized external source. Disconnect that source, both Git repositories and the derived indexes in an isolated fixture. Retrieve every state. Separately deny permission to preserve an indispensable target and inject a staging read-back failure. · Pass only if all originals, exact fragments, links and decisions remain independently retrievable after disconnection, and neither a mandatory retention gap nor failed read-back permits publication or damages earlier records.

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

`Retire-Crit-1` · Checks `Retire-Req-1` · Retire an eligible approved document without a successor from one of two branches. Compare both histories and links. Separately supersede a present document, request a retirement without completing it and attempt removal of a released H through this workflow. · Pass only if the eligible removal records one retirement on its own branch, the other cases create none, the identity stays protected, no approval is revoked and all original bytes and references survive.

<!-- dreamdata:end
code: Retire-Crit-1
-->

<!-- dreamdata:begin
code: Retire-Crit-2
-->

### Challenge removal eligibility

`Retire-Crit-2` · Checks `Retire-Req-2` · Compare an eligible removal with a stale baseline, a file still needed in the tree, an unauthorized actor, a missing intermediate snapshot, a digest mismatch and a broken required fragment. Under a permitting profile, introduce, append to and remove a document in separate commits in one push. Fail the independent read-back and repeat. · Pass only if both fully evidenced controls qualify, including the entire ordered push, and every defective case identifies the unmet prerequisite without registering, retiring or changing any record.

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

`Retire-Crit-4` · Checks `Retire-Req-4` · Read a branch predating retirement. Advance the document on a surviving branch. Compare an authorized exact return with an unauthorized copy, the stale former tail, changed content and a merge restoring the live parent without authority. Interrupt and retry the authorized return. · Pass only if reading changes nothing, the authorized case creates one scoped return with complete provenance and history, every invalid case fails and no introduction, append or retirement is duplicated.

<!-- dreamdata:end
code: Retire-Crit-4
-->

<!-- dreamdata:begin
code: Retire-Crit-5
-->

### Advance a ref without new objects

`Retire-Crit-5` · Checks `Retire-Req-5` · Fast-forward a second live branch to a removal commit already accepted on the first branch. Try a first-branch-only grant, an existing decision covering both and a separate grant for the second. Repeat for a return, a merge joining live and retired branches and an intervening removal and return with equal endpoint bytes. · Pass only if each new affected scope needs evidence, all unauthorized effects block publication even with no new objects, inherited decisions are counted once and earlier observations retain their original scope.

<!-- dreamdata:end
code: Retire-Crit-5
-->

<!-- dreamdata:begin
code: AsOf-Crit-1
-->

### Compare historical states

`AsOf-Crit-1` · Checks `AsOf-Req-1` · Reconstruct a branch before and after an append, a governance change, retirement, an append on a surviving sibling and an authorized return carrying that append. Compare a merge and two ref observations of the same commit. Repeat from the archive alone, with ambiguous context and beyond verified coverage. · Pass only if each covered result reproduces its tree, source, decisions, links and governance, the restored event becomes visible on the affected branch only at return, scoped decisions stay distinct and gaps or ambiguity prevent an unsupported answer.

<!-- dreamdata:end
code: AsOf-Crit-1
-->

<!-- dreamdata:begin
code: AsOf-Crit-2
-->

### Reconstruct a file absent at the first visible tip

`AsOf-Crit-2` · Checks `AsOf-Req-1` · Start at a covered parent with neither identity present. Under a permitting profile submit four commits together. In `C1` add a new eligible revision containing a declared entry. In `C2` append an authorized `pending` event. In `C3` introduce a second record that refers to the exact entry. In `C4` retire the first record with verified evidence. Run once at initial project admission and once as a later push in a separate fixture. Simulate the loss of both repositories and all derived indexes in the isolated fixture while preserving the original evidence. · Pass only if the archive alone yields every observation below.

| Selected point | Path in tree | Exact version available through the archive | Approval | Progress | Retirement |
| --- | --- | --- | --- | --- | --- |
| Parent of `C1` | Absent | No introduction yet in this history | None | None | None |
| `C1` | Present | Introductory bytes | `unreviewed` | `drafted` | None |
| `C2` | Present | Introductory bytes plus the one insertion | `pending` | `drafted` | None |
| `C3` | Present | Same bytes as at `C2`, now referenced | `pending` | `drafted` | None |
| `C4` | Absent | Same bytes as at `C2` through the preserved reference | `pending` | `drafted` | Recorded for this tree |

The surviving reference resolves to the same declared entry and source text. For the first record the audit trail shows one introduction, one append and one retirement. The second record retains its own introduction. All four commits share a single acceptance decision. A failed preservation check in a separate run leaves the prior snapshot intact and publishes none of the four commits.

<!-- dreamdata:end
code: AsOf-Crit-2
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

`Query-Crit-2` · Checks `Query-Req-2` · Find `aa` in a selected text range containing only `aaa` at byte offset `p`. Repeat across two snapshots with the same match before the status region and a later match whose offset changes after an append. Compare case variants, excluded and restricted documents and an empty query. · Pass only if the sample yields exactly `[p, p + 2)` and `[p + 1, p + 3)`, each snapshot has its exact locations in reproducible order, filters and access are honored and the empty query fails.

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

`Recovery-Crit-2` · Checks `Recovery-Req-2` · Interrupt each persistence boundary during project activation, local acceptance, a push, retirement, return and index replacement. Restart, look up the operation by identity and retry. Repeat with the outcome store temporarily unavailable. · Pass only if every visible result is wholly old or wholly new, unresolved decisions block conflicting work until proven, independently verified reads remain available and recovery duplicates no record, event or effect.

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
code: Recovery-Crit-4
-->

### Run with and without a second device

`Recovery-Crit-4` · Checks `Recovery-Req-4` · Start with one device and no destination. Register, push and retrieve accepted work. In an isolated copy remove both Git repositories and all derived indexes, retain the mandatory archive and retrieve the same work. Then enable and replace independent storage under authority, try an alias on the primary device, withdraw permission and attempt replacement. Restart after enablement and after replacement. Disable under valid authority, restart and request another backup. · Pass only if ordinary work and archival retrieval succeed without extra storage, valid independent storage can be enabled and replaced under authority, only the last valid configuration survives restart, no capture uses a disabled or replaced target and disabling causes no archival loss or unsupported protection claim.

<!-- dreamdata:end
code: Recovery-Crit-4
-->

<!-- dreamdata:begin
code: Recovery-Crit-5
-->

### Verify a backup during publication

`Recovery-Crit-5` · Checks `Recovery-Req-5` · Capture during publication and verify the destination independently. Repeat with a missing retired source, mixed decisions, altered evidence, a restricted partition and interruption before and after recording verification. Before the first write, during transfer and before credit, separately substitute the destination, change configuration and withdraw authority. · Pass only if a valid capture reconstructs exactly one committed snapshot, substitutions receive no protected writes, lost authority stops affected work, only complete verified scopes receive credit, incomplete sets remain private and recovery preserves prior proof without duplicate effects.

<!-- dreamdata:end
code: Recovery-Crit-5
-->

<!-- dreamdata:begin
code: Recovery-Crit-6
-->

### Expose an uncovered interval

`Recovery-Crit-6` · Checks `Recovery-Req-6` · Observe disabled and configured states before a first backup. Verify a point, accept later work, disconnect the destination and attempt another backup. Repeat with exhausted capacity, a substituted device and an interrupted write. Reconnect and verify again. On separate runs lose the sole optional copy and damage a required primary record. · Pass only if reports identify exactly the proven scope and any uncovered interval or uncertainty, optional failure alone leaves ordinary operations available, a lost copy has no usable credit, renewed credit requires fresh proof and damaged mandatory evidence blocks dependent use.

<!-- dreamdata:end
code: Recovery-Crit-6
-->

<!-- dreamdata:begin
code: Recovery-Crit-7
-->

### Recover without rewinding history

`Recovery-Crit-7` · Checks `Recovery-Req-7` · Lose primary storage in an isolated fixture and restore using surviving independent proof of the point and latest decision. Repeat with a later acceptance, unknown later history, conflicting evidence, corrupt bytes and a self-consistent untrusted copy. Between validation and publication, separately advance the baseline and withdraw authority. Interrupt each persistent boundary, restart and retry. · Pass only if a fully proven current state reopens once, no stale, untrusted or unauthorized state is published, gaps prevent dependent use, verified authorized reads remain possible and no attempt registers work, rewrites history or revives a grant.

<!-- dreamdata:end
code: Recovery-Crit-7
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

`Adoption-Crit-1` · Checks `Adoption-Req-1` · Authorize one of two proposed changes. Omit it, insert the other and change an unrelated entry. Try a whole-proposal link, then supply the exact authorized text and link without product tests. Also check an ordinary revision without a proposal. · Pass only if discrepancies are separately recorded, unresolved differences block credit, broad partial adoption fails, corrected adoption establishes no product verdict and an ordinary revision needs no invented proposal.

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

`Review-Crit-1` · Checks `Review-Req-1` · Use a valid baseline of four entries in two sections that permit the same entry kind. One reviewer marks all four and another marks one. In a successor move one unchanged entry to the other section. Edit another in place, remove a third, retain the fourth and add one. Keep the relative order of all survivors that stay in their original sections. Inspect before new marks, then change a dependency and a status and reopen the baseline. · Pass only if the successor initially has four unread entries per reviewer, one addition, one removal, one move, one content change and two unchanged survivors. Only the change of parent counts as movement in this fixture. Offset shifts alone do not count. Movement alone requires no reassessment, dependency and status changes do, and the original marks remain four and one. Checkpoint operations alter no source or history.

<!-- dreamdata:end
code: Review-Crit-1
-->

<!-- dreamdata:end
code: SEC-8
-->

<!-- dreamdata:end
code: DOC
-->
