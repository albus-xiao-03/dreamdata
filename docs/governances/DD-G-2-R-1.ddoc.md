<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-G-2-R-1
meanings:
  Project: DreamData
  TopClass: Governance document
  TopClassVersion: 2
  SecondClass: Revision
  SecondClassVersion: 1
title: "DreamData pre-service historical recognition and bootstrap governance"
purpose: "Govern how DreamData establishes pre-service generation, protection and owner decisions, and how it admits verified history without changing the original acts."
owner: "Albus Xiao"
created_at: "2026-12-31T14:47:23Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: follows
    archive: DD-G-0-R-1
  - relation: references
    archive: DD-G-1-R-2
  - relation: references
    archive: "DD-H-0-R-1#CHG-T-1"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-1"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-2"
  - relation: references
    archive: "DD-H-0-A-1#Registration-Chg-3"
  - relation: references
    archive: "DD-H-0-A-1#Release-Chg-2"
  - relation: references
    archive: "DD-H-0-A-1#Release-Chg-1"
  - relation: cites
    archive: DD-H-0-A-1
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-31T14:47:23Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2c9ee-f529-76b2-b5a1-76bd5c6519cd"
ground: "The project owner requested this draft. No Approval review has been requested for this exact text."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-31T17:12:41.984Z"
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
changed_at: "2026-12-31T18:20:51.850Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved for `0.1.0-alpha` development."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-31T14:47:23Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2c9ee-f529-76b2-b5a1-76bd5c6519cd"
ground: "The proposed rules and compliance checks are drafted. Governance review and issuance remain open."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-31T17:15:31.219Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is under development during `0.1.0-alpha` development. "
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  Role: "Project authority and assigned responsibilities"
  Trust: "Authority to rely on this policy"
  Scope: "Authorized operation and service boundary"
  Custody: "Source coverage and custody restrictions"
  Basis: "Evidence and authority at the time of an act"
  Origin: "Generation and owner designations"
  History: "Continuity of protected sources and decisions"
  Finding: "Historical determinations and their record"
  Admission: "Present acceptance by the Core"
  Continuity: "Closure, later discovery and reassessment"
  Access: "Current authority to inspect and disclose evidence"
  Change: "Replacement and transition of this policy"
entries:
  Auth: {meaning: Authority, role: authority}
  Rule: {meaning: Rule, role: rule}
  Check: {meaning: Compliance, role: compliance}
nodes:
  - {code: DOC, type: document, parent: null, title: "DreamData pre-service historical recognition and bootstrap governance"}
  - {code: SEC-1, type: section, parent: DOC, role: mandate, title: "Mandate"}
  - {code: Role-Auth-1, type: entry, parent: SEC-1, context: Role, entry: Auth, number: 1, title: "Project owner"}
  - {code: Role-Auth-2, type: entry, parent: SEC-1, context: Role, entry: Auth, number: 2, title: "Historical reviewer"}
  - {code: Role-Auth-3, type: entry, parent: SEC-1, context: Role, entry: Auth, number: 3, title: "Custodian"}
  - {code: Role-Auth-4, type: entry, parent: SEC-1, context: Role, entry: Auth, number: 4, title: "Admission service"}
  - {code: SEC-2, type: section, parent: DOC, role: rule_group, title: "Authority and scope"}
  - {code: Trust-Rule-1, type: entry, parent: SEC-2, context: Trust, entry: Rule, number: 1, title: "Establish an independent basis"}
  - {code: Scope-Rule-1, type: entry, parent: SEC-2, context: Scope, entry: Rule, number: 1, title: "Authorize a bounded operation"}
  - {code: Scope-Rule-2, type: entry, parent: SEC-2, context: Scope, entry: Rule, number: 2, title: "Fix the pre-service boundary"}
  - {code: Access-Rule-1, type: entry, parent: SEC-2, context: Access, entry: Rule, number: 1, title: "Check present authority for each use"}
  - {code: Custody-Rule-1, type: entry, parent: SEC-2, context: Custody, entry: Rule, number: 1, title: "Account for the complete source"}
  - {code: Custody-Rule-2, type: entry, parent: SEC-2, context: Custody, entry: Rule, number: 2, title: "Keep local evidence local"}
  - {code: Custody-Rule-3, type: entry, parent: SEC-2, context: Custody, entry: Rule, number: 3, title: "Preserve the release boundary"}
  - {code: Custody-Rule-4, type: entry, parent: SEC-2, context: Custody, entry: Rule, number: 4, title: "Preserve independent evidence"}
  - {code: SEC-3, type: section, parent: DOC, role: rule_group, title: "Historical evidence and decisions"}
  - {code: Basis-Rule-1, type: entry, parent: SEC-3, context: Basis, entry: Rule, number: 1, title: "Authenticate each material fact"}
  - {code: Basis-Rule-2, type: entry, parent: SEC-3, context: Basis, entry: Rule, number: 2, title: "Select authority at the time of each act"}
  - {code: Basis-Rule-3, type: entry, parent: SEC-3, context: Basis, entry: Rule, number: 3, title: "Limit the alpha decision to its actual scope"}
  - {code: Basis-Rule-4, type: entry, parent: SEC-3, context: Basis, entry: Rule, number: 4, title: "Verify product adoption independently"}
  - {code: Origin-Rule-1, type: entry, parent: SEC-3, context: Origin, entry: Rule, number: 1, title: "Establish original generation"}
  - {code: Origin-Rule-2, type: entry, parent: SEC-3, context: Origin, entry: Rule, number: 2, title: "Interpret an owner designation"}
  - {code: History-Rule-1, type: entry, parent: SEC-3, context: History, entry: Rule, number: 1, title: "Reconstruct the protected sequence"}
  - {code: History-Rule-2, type: entry, parent: SEC-3, context: History, entry: Rule, number: 2, title: "Reconstruct each development line"}
  - {code: SEC-4, type: section, parent: DOC, role: rule_group, title: "Recognition, admission and closure"}
  - {code: Finding-Rule-1, type: entry, parent: SEC-4, context: Finding, entry: Rule, number: 1, title: "Decide each claim on its evidence"}
  - {code: Finding-Rule-2, type: entry, parent: SEC-4, context: Finding, entry: Rule, number: 2, title: "Preserve the decision record"}
  - {code: Admission-Rule-1, type: entry, parent: SEC-4, context: Admission, entry: Rule, number: 1, title: "Decide the present submission separately"}
  - {code: Admission-Rule-2, type: entry, parent: SEC-4, context: Admission, entry: Rule, number: 2, title: "Record one durable outcome"}
  - {code: Admission-Rule-3, type: entry, parent: SEC-4, context: Admission, entry: Rule, number: 3, title: "Resolve interrupted operations"}
  - {code: Continuity-Rule-1, type: entry, parent: SEC-4, context: Continuity, entry: Rule, number: 1, title: "Close the initial authority"}
  - {code: Continuity-Rule-2, type: entry, parent: SEC-4, context: Continuity, entry: Rule, number: 2, title: "Hold disputed authority and reassess new evidence"}
  - {code: Change-Rule-1, type: entry, parent: SEC-4, context: Change, entry: Rule, number: 1, title: "Control succession and open cases"}
  - {code: SEC-5, type: section, parent: DOC, role: compliance, title: "Compliance"}
  - {code: Trust-Check-1, type: entry, parent: SEC-5, context: Trust, entry: Check, number: 1, title: "Trace authority to its source"}
  - {code: Scope-Check-1, type: entry, parent: SEC-5, context: Scope, entry: Check, number: 1, title: "Verify the limits of the assignment"}
  - {code: Scope-Check-2, type: entry, parent: SEC-5, context: Scope, entry: Check, number: 2, title: "Test the boundary"}
  - {code: Access-Check-1, type: entry, parent: SEC-5, context: Access, entry: Check, number: 1, title: "Test current access"}
  - {code: Custody-Check-1, type: entry, parent: SEC-5, context: Custody, entry: Check, number: 1, title: "Reconcile the inventory"}
  - {code: Custody-Check-2, type: entry, parent: SEC-5, context: Custody, entry: Check, number: 2, title: "Trace local custody"}
  - {code: Custody-Check-3, type: entry, parent: SEC-5, context: Custody, entry: Check, number: 3, title: "Compare with the release record"}
  - {code: Custody-Check-4, type: entry, parent: SEC-5, context: Custody, entry: Check, number: 4, title: "Recover the evidence independently"}
  - {code: Basis-Check-1, type: entry, parent: SEC-5, context: Basis, entry: Check, number: 1, title: "Reproduce the evidence assessment"}
  - {code: Basis-Check-2, type: entry, parent: SEC-5, context: Basis, entry: Check, number: 2, title: "Reconstruct the applicable rules"}
  - {code: Basis-Check-3, type: entry, parent: SEC-5, context: Basis, entry: Check, number: 3, title: "Distinguish development from release"}
  - {code: Basis-Check-4, type: entry, parent: SEC-5, context: Basis, entry: Check, number: 4, title: "Check the release pair"}
  - {code: Origin-Check-1, type: entry, parent: SEC-5, context: Origin, entry: Check, number: 1, title: "Identify the original act"}
  - {code: Origin-Check-2, type: entry, parent: SEC-5, context: Origin, entry: Check, number: 2, title: "Separate the claims"}
  - {code: History-Check-1, type: entry, parent: SEC-5, context: History, entry: Check, number: 1, title: "Replay each change"}
  - {code: History-Check-2, type: entry, parent: SEC-5, context: History, entry: Check, number: 2, title: "Test changes without new objects"}
  - {code: Finding-Check-1, type: entry, parent: SEC-5, context: Finding, entry: Check, number: 1, title: "Check the consequence of each finding"}
  - {code: Finding-Check-2, type: entry, parent: SEC-5, context: Finding, entry: Check, number: 2, title: "Recover the reasoning"}
  - {code: Admission-Check-1, type: entry, parent: SEC-5, context: Admission, entry: Check, number: 1, title: "Challenge a mixed submission"}
  - {code: Admission-Check-2, type: entry, parent: SEC-5, context: Admission, entry: Check, number: 2, title: "Verify publication"}
  - {code: Admission-Check-3, type: entry, parent: SEC-5, context: Admission, entry: Check, number: 3, title: "Reconcile interruption and retry"}
  - {code: Continuity-Check-1, type: entry, parent: SEC-5, context: Continuity, entry: Check, number: 1, title: "Check closure and later discovery"}
  - {code: Continuity-Check-2, type: entry, parent: SEC-5, context: Continuity, entry: Check, number: 2, title: "Trace a reopened decision"}
  - {code: Change-Check-1, type: entry, parent: SEC-5, context: Change, entry: Check, number: 1, title: "Verify the transition"}
  - {code: SEC-6, type: section, parent: DOC, role: change_control, title: "Exceptions and change"}
-->

<!-- dreamdata:begin
code: DOC
-->

# DreamData pre-service historical recognition and bootstrap governance

DreamData preserves a version’s original protection when it admits earlier work. It records the original act, first observation and present admission separately.

<!-- dreamdata:begin
code: SEC-1
-->

## Mandate

Albus Xiao, owner of DreamData (`DD`), is the issuer. This policy governs the owner, assigned reviewers, custodians, agents and services assessing earlier DreamData work before first activation or on later discovery. It covers the shared project and each distinct Local Only custody separately. It grants no power over another project.

An act is **pre-service** only if it precedes the first availability of authorized Core registration for the relevant scope. **Recognition** establishes which past acts and effects the evidence supports. **Bootstrap** establishes the first accepted history for the project or local custody. **Admission** is the Core’s present durable acceptance of a submission. Recognition alone changes neither the source nor the accepted state.

`DD-H-0-R-1` governs universal obligations, `DD-H-1-R-1` governs profiles and `DD-G-0-R-1` governs project authority. Development procedures such as `DD-G-1-R-2` apply within their own scope and term. This policy neither replaces them nor extends their approval.

This revision takes effect prospectively once the owner has explicitly approved this exact, validly established revision in its Approval history, the framework is effective and both governing Hypotheses permit reliance. All applicable conditions and experimental limits apply. No earlier act acquires authority through issuance.

<!-- dreamdata:begin
code: Role-Auth-1
-->

### Project owner

`Role-Auth-1` · Albus Xiao, under the project framework · The owner alone issues or revokes this policy, settles disputes over project authority and authorizes the scope of a bootstrap. The owner can attest to past acts within personal knowledge. A present attestation cannot supply a missing past authorization or change universal rules.

<!-- dreamdata:end
code: Role-Auth-1
-->

<!-- dreamdata:begin
code: Role-Auth-2
-->

### Historical reviewer

`Role-Auth-2` · The owner or an assessor acting under a recorded owner assignment · The reviewer MAY inspect authorized records, test evidence and report findings. A binding determination requires the owner or a direct grant covering that decision. The owner retains authority over disputes.

<!-- dreamdata:end
code: Role-Auth-2
-->

<!-- dreamdata:begin
code: Role-Auth-3
-->

### Custodian

`Role-Auth-3` · An operator or agent acting under a recorded owner assignment for the specified source and custody · The custodian MAY preserve, inventory and present evidence within that assignment. Separate authority is required for access, transfer, repository changes and submission. Custody alone grants no decision power.

<!-- dreamdata:end
code: Role-Auth-3
-->

<!-- dreamdata:begin
code: Role-Auth-4
-->

### Admission service

`Role-Auth-4` · `dreamdata-core` acting under a verified, recorded service authorization from the owner · The service MAY decide and record admission only within its grant and the applicable acceptance rules. It cannot grant itself authority, approve governance, adjudicate disputed powers or release a Hypothesis.

<!-- dreamdata:end
code: Role-Auth-4
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Authority and scope

<!-- dreamdata:begin
code: Trust-Rule-1
-->

### Establish an independent basis

`Trust-Rule-1` · `Role-Auth-1` · Before anyone relies on this policy · The owner MUST verify the issuer’s identity and powers, the exact release sources, the framework and this revision’s original bytes, origin, histories and approval using evidence authenticated independently of the proposed admission. The owner MUST record the basis for trusting identity, time and prior custody and establish every relevant condition, including any condition mentioned but unspecified in an approval. An unexplained condition blocks dependent reliance. An independently authenticated prior record can establish the basis without another document.

This revision’s own generation and approval MUST stand under authority already in force. If registration is required, a separately authorized operation MUST establish this revision before it can govern a later decision. The activation that first registers it cannot rely on it. Independent preparation or admission under other valid authority remains outside this policy.

<!-- dreamdata:end
code: Trust-Rule-1
-->

<!-- dreamdata:begin
code: Scope-Rule-1
-->

### Authorize a bounded operation

`Scope-Rule-1` · `Role-Auth-1` · Before bootstrap and before any subsequent assignment or delegation · For bootstrap, the owner MUST record the project or local custody, source and destination identities, permitted history and development lines, requested effects, evidence sources, time basis and ending condition. The decision MUST identify a stable snapshot or a precise way to select it, prior service and custody, continuity evidence and how to stop and reconcile interruption.

For initial and later work the owner MUST identify each assigned actor and scope. A decision grant MUST be direct, recorded, nontransferable and bounded by action, subject, limits and expiry or ending condition. It MUST exclude reserved powers and further delegation. The owner MUST require fresh authority for effects beyond those bounds. Existing applicable grants suffice.

<!-- dreamdata:end
code: Scope-Rule-1
-->

<!-- dreamdata:begin
code: Scope-Rule-2
-->

### Fix the pre-service boundary

`Scope-Rule-2` · `Role-Auth-1`, `Role-Auth-2`, `Role-Auth-4` · When classifying an act as pre-service · The reviewer MUST identify the first point when the authorized service could durably register a version for the project or distinct local custody. Installation, a test instance and repository setup alone do not establish availability. The reviewer MUST record verified deployment, service and custody evidence, the UTC boundary or proven bounds and the order of each material act. Only an act demonstrably earlier qualifies. An act at the boundary is excluded. If ordering is uncertain, the reviewer MUST leave that classification unresolved.

If the proposed activation would first make registration available, the reviewer MUST verify the absence of prior service. The owner or expressly empowered reviewer MAY condition a finding solely on that boundary. The service MUST confirm the condition at commitment and record the actual boundary with the decision. Refusal, stale evidence or an unproved condition cannot finalize a provisional finding.

A later observation, outage, restore, replacement host, clone, rename or handoff MUST NOT move the boundary. A later service boundary does not alter the rules already in force at an earlier act.

<!-- dreamdata:end
code: Scope-Rule-2
-->

<!-- dreamdata:begin
code: Access-Rule-1
-->

### Check present authority for each use

`Access-Rule-1` · `Role-Auth-1`, `Role-Auth-2`, `Role-Auth-3`, `Role-Auth-4` · Before accessing, acting on or disclosing historical material · Each participant MUST verify current identity, assignment, authority, target and limits for the requested operation. Assessment grants no decision, transfer, repository change, integration or publication authority. A past grant, a retained copy and possession of credentials cannot restore access.

The disclosing participant MUST check the recipient’s present rights over originals, evidence, decisions, comparisons, diagnostics, links, counts, search results and cached or derived views. The participant MUST withhold restricted content, disclose limits only where permitted and limit completeness claims to verified coverage. A gap in necessary evidence blocks the dependent decision.

<!-- dreamdata:end
code: Access-Rule-1
-->

<!-- dreamdata:begin
code: Custody-Rule-1
-->

### Account for the complete source

`Custody-Rule-1` · `Role-Auth-3` · Before presenting shared history for bootstrap · The custodian MUST identify the stable source snapshot, `HEAD`, every source ref including branches and tags, and the full reachable history. The inventory MUST account for every relevant path and object, each state against every parent, intermediate and reversed changes, moved and retired records and identities absent from every tip.

The custodian MUST reconcile the inventory with prior custody and accepted evidence and identify exclusions, inaccessible refs, shallow or missing history and conflicts. Evidence outside the snapshot can inform an assessment. It MUST NOT silently expand the submitted history or substitute for missing required objects. No partial view qualifies as complete.

<!-- dreamdata:end
code: Custody-Rule-1
-->

<!-- dreamdata:begin
code: Custody-Rule-2
-->

### Keep local evidence local

`Custody-Rule-2` · `Role-Auth-2`, `Role-Auth-3`, `Role-Auth-4` · When evidence concerns Local Only work · The custodian, reviewer and service MUST keep local records, histories, companions, evidence and decisions within authorized local custody. They MUST exclude them from every commit, publication, automatic transfer, automatic remote ingestion and automatic export. They MUST reject direct or indirect references from any non-local record, including aliases and provenance links. No Git operation or network connection is required.

Only a user-directed environment handoff MAY transfer local custody. The custodian and service MUST preserve classification, exact sources, histories, original protection and any registration evidence. Before another write, they MUST reconcile both ends and establish one authorized continuation from the last valid predecessor. If continuity is disputed, they MUST preserve both copies and withhold appends. Handoff alone grants no write authority or permission to delete.

<!-- dreamdata:end
code: Custody-Rule-2
-->

<!-- dreamdata:begin
code: Custody-Rule-3
-->

### Preserve the release boundary

`Custody-Rule-3` · `Role-Auth-2`, `Role-Auth-3`, `Role-Auth-4` · When a Hypothesis appears in the evidence · The reviewer MUST verify the release decision and exact released bytes, including both histories, before crediting any release claim. The custodian and service MUST limit project use of a released Hypothesis to authorized reading, comparison and reference. They MUST reject user creation, revision, companion creation, import, copying into a new identity, promotion, migration, reclassification, editing and status appends, even where an original is unchanged.

Preserving Git evidence grants no right to import a Hypothesis. Proposal material retains its supplied provenance and status. Reading it grants no release or profile eligibility. The reviewer MUST route any suspected defect in a released Hypothesis to an eligible non-H record identifying the exact target, concern and impact for release consideration.

<!-- dreamdata:end
code: Custody-Rule-3
-->

<!-- dreamdata:begin
code: Custody-Rule-4
-->

### Preserve independent evidence

`Custody-Rule-4` · `Role-Auth-2`, `Role-Auth-3`, `Role-Auth-4` · Before relying on an indispensable source and before accepting history · The custodian MUST secure lawful retention of each indispensable source, including exact external states, selected fragments, provenance and authority. The reviewer MUST withhold any determination that cannot be supported from lawfully retained, verified evidence. An identifier, digest or live link alone cannot replace source bytes.

Before commitment, the service MUST independently read back and compare the exact bytes and whole-file digests, recording the algorithm, for every required staged state. On acceptance it MUST preserve the records, mappings, rules, decisions and histories permanently in the applicable custody, retrievable without either live repository, its credentials or derived indexes. A mandatory preservation gap blocks admission. Evidence retention does not admit a source into project history.

<!-- dreamdata:end
code: Custody-Rule-4
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Historical evidence and decisions

<!-- dreamdata:begin
code: Basis-Rule-1
-->

### Authenticate each material fact

`Basis-Rule-1` · `Role-Auth-2` · When assessing a claim · The reviewer MUST identify what the evidence proves, its origin, who controlled it, how its integrity and attribution were checked and the exact act and source it covers. For a document in Git, the reviewer MUST identify the repository, commit, path and blob. For other sources the reviewer MUST identify the equivalent custody record and exact state. The record MUST include contrary evidence, uncertainty and the basis for accepting or discounting each account. Repetition of one unsupported claim is no independent corroboration.

An authenticated owner instruction tied to exact bytes can prove a decision. An independently retained source and dated receipt can establish that those bytes existed by a certain time. Neither fact alone proves all effects claimed for the source. A filename, status label, actor string, commit message, timestamp or matching digest alone cannot establish authority or generation.

<!-- dreamdata:end
code: Basis-Rule-1
-->

<!-- dreamdata:begin
code: Basis-Rule-2
-->

### Select authority at the time of each act

`Basis-Rule-2` · `Role-Auth-2` · For each generation, decision, change or use · The reviewer MUST establish the act’s time or supported interval, order, actor, capacity, project, development line, subject and intended effect. The reviewer MUST reconcile conflicting dates and identify the time source. An interval suffices only if the original rules permit it and the conclusion holds throughout. Preserve the uncertainty.

The reviewer MUST apply universal rules, then the selected profile, then effective project governance. Identify exact versions, entries, grants, conditions, changes, revocations, required targets and prerequisites as of that act. A later discovery may establish what already existed. A later approval, link target or revised rule MUST NOT supply a missing earlier prerequisite. The reviewer MUST report current differences separately and MUST NOT silently reinstate a predecessor or project today’s branch scope backward.

<!-- dreamdata:end
code: Basis-Rule-2
-->

<!-- dreamdata:begin
code: Basis-Rule-3
-->

### Limit the alpha decision to its actual scope

`Basis-Rule-3` · `Role-Auth-2` · When the act may fall within the alpha development decision or a related activation claim · Approval sequence 3 of `DD-H-0-A-1`, dated `2026-12-30T23:31:03Z`, records an owner decision applying the amended rules to DreamData `0.1.0-alpha` development only, without requiring a new universal revision for that purpose.

The reviewer MUST examine applicability even if nobody invokes that decision. Verify the owner’s authority and the decision independently of the proposal’s status as a release instrument. Apply its proven development effects only within their actual scope and term. A dispute about precedence or authority requires the owner’s resolution under `Continuity-Rule-2`.

<!-- dreamdata:end
code: Basis-Rule-3
-->

<!-- dreamdata:begin
code: Basis-Rule-4
-->

### Verify product adoption independently

`Basis-Rule-4` · `Role-Auth-2` · When product activation of the proposed registration rule is claimed · The reviewer MUST verify the owner’s separate release decision, exact release contents, intended use, qualification evidence, risks and exclusions. For the rule described in `DD-H-0-A-1#Release-Chg-1` and `DD-H-0-A-1#Release-Chg-2`, the reviewer MUST establish the effective instant, scope, provisions and prerequisites. The adopting universal revision’s governing link, all six scope delegations and compatibility statement MUST select the same exact profile. That profile MUST select that universal revision in return.

A claim of formal amendment incorporation additionally requires verified release authority for that amendment, eligibility and exact adoption links. The reviewer MUST withhold unproved activation or incorporation, preserve earlier protection and assess prior acts under their proven baseline. This policy activates no product rule.

<!-- dreamdata:end
code: Basis-Rule-4
-->

<!-- dreamdata:begin
code: Origin-Rule-1
-->

### Establish original generation

`Origin-Rule-1` · `Role-Auth-2` · When an identity first comes under review · The reviewer MUST examine prior custody, accepted and proposed histories and competing claims across the project or applicable local custody to determine the exact version’s origin. A positive finding MUST identify the original source and histories, the act that fixed them, its established timing and the resulting protection. Where the rule left the trigger open, the reviewer MUST establish that a competent party actually fixed the exact version under a practice permitted at that time. A preserved issuance decision tied to the original source can establish that fact. `DD-H-0-R-1#CHG-T-1` protects even a draft once generated.

| Evidence established | Treatment |
| --- | --- |
| Earlier generation without Core registration | Retain the original protection and test every later act from that point. |
| Existing Core acceptance | Treat it as a service act. Preserve and reconcile the actual durable decision. Duplicate observation creates no second registration. |
| Never generated and identity demonstrably available | Assess as a new candidate under the applicable introduction rules. |
| Origin or availability uncertain | Preserve the competing evidence and withhold dependent use, including reuse of the identity. |

A later admission cannot replace a proven earlier origin. First observation establishes only when the evidence was seen. Absence from a tree or registry cannot prove that a code is unused. The reviewer MUST NOT infer a generation time from observation, allow reuse under uncertainty, reopen a protected version as preliminary work or require reintroduction solely to satisfy a later rule.

<!-- dreamdata:end
code: Origin-Rule-1
-->

<!-- dreamdata:begin
code: Origin-Rule-2
-->

### Interpret an owner designation

`Origin-Rule-2` · `Role-Auth-2` · When a historical record calls an act registration or uses comparable language · The reviewer MUST preserve the wording and determine separately who made the designation, what it covered and which effect the authority then permitted. The reviewer MUST credit each proven effect, including an owner decision to preserve or use a particular source within the owner’s powers. A project designation cannot create a Core transaction.

Where `DD-H-0-A-1#Registration-Chg-1` and `DD-H-0-A-1#Registration-Chg-2` apply, generation by registration requires successful durable Core acceptance. A local commit described as registered cannot satisfy that condition. The reviewer MUST check independently for an earlier protected origin under `DD-H-0-A-1#Registration-Chg-3`. An unsupported earlier origin grants no exception. Even a proven earlier generation cannot turn a designation into a registration.

For example, suppose a commit message says the owner registered a draft. An independent owner instruction may establish a duty to preserve the draft. Proof that no service existed defeats the claim of a Core transaction. If the service existed but the outcome is uncertain, the transaction remains unresolved.

<!-- dreamdata:end
code: Origin-Rule-2
-->

<!-- dreamdata:begin
code: History-Rule-1
-->

### Reconstruct the protected sequence

`History-Rule-1` · `Role-Auth-2` · For each protected identity · The reviewer MUST compare each whole source state with its actual predecessor and every relevant parent. Preserve original bytes, meanings, times, references, decisions and the two independent histories. The reviewer MUST test each operation against the applicable rules, actor’s authority, exact target, previous state, transition, grounds and evidence at that step. Inheriting one introduction adds no event. Identical bytes cannot reconcile independent introductions.

A genuine request for review of an already protected version can precede service availability. A prepared event cannot confer advance authority. The reviewer MUST retain invalid tails and last valid states, expose competing continuations and report prohibited intermediate edits even when reversed. The reviewer MUST NOT fabricate an event, restamp or silently repair a source or transfer an approval to changed bytes.

<!-- dreamdata:end
code: History-Rule-1
-->

<!-- dreamdata:begin
code: History-Rule-2
-->

### Reconstruct each development line

`History-Rule-2` · `Role-Auth-2`, `Role-Auth-4` · When a shared source or ref establishes or changes tree membership · The reviewer MUST distinguish archival availability from membership in a particular tree. The service MUST compare each affected ref with its prior accepted tree, using the retained baseline on recreation. A genuinely new ref inherits the selected history. Examine all intervening states even if the tips match or every object was previously accepted. Ref deletion alone proves no retirement.

For each affected line the reviewer MUST distinguish absence, loss, relocation, retirement and return under the authority then applicable. Verify exact identity, source, histories, path, ancestry and authority for that scope. A sibling decision or merge alone grants no permission. The service MUST preserve earlier observations and resolvable targets, record each new effect once and withhold ambiguous claims when commit alone cannot identify the observation.

<!-- dreamdata:end
code: History-Rule-2
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Recognition, admission and closure

<!-- dreamdata:begin
code: Finding-Rule-1
-->

### Decide each claim on its evidence

`Finding-Rule-1` · `Role-Auth-1`, `Role-Auth-2` · When a historical assessment is ready · The owner or expressly empowered reviewer MUST decide separately whether an act occurred, whether it complied and which effects it validly produced. The decision maker MUST give a reason, affected decisions and any missing evidence for each proposition.

| Finding | Evidence | Consequence |
| --- | --- | --- |
| Established | Verified evidence proves this proposition. | Credit only the fact or effect proved. |
| Disproved | Verified evidence conclusively refutes this proposition. | Deny the claim and record what disproves it. |
| Unresolved | Required evidence is missing, ambiguous or in unresolved conflict. | Withhold dependent decisions and acceptance. |

An unauthorized edit can have an established occurrence, disproved compliance and no valid effect. The decision maker MUST preserve a demonstrated violation even where another claim is uncertain. A mandatory violation rejects the affected submission. Unrelated gaps block only their dependent claims. A draft may be eligible for storage without approval, and an accurate report may record a failed test.

<!-- dreamdata:end
code: Finding-Rule-1
-->

<!-- dreamdata:begin
code: Finding-Rule-2
-->

### Preserve the decision record

`Finding-Rule-2` · `Role-Auth-1`, `Role-Auth-2` · When recording or revising a determination · The deciding actor MUST retain a durable record outside the assessed files in authorized custody. It MUST identify the operation, scope, exact subjects and states, evidence, applicable authorities, outcomes, dependencies, decision maker, grant, limits and UTC decision time. Record the original act, first observation, recognition and any later admission separately. Preserve evidenced times or bounds, explicitly identifying unknowns.

The actor MUST link subsequent determinations to the earlier record without overwriting it. Existing authorized records MAY supply this evidence. Recognition MUST NOT add an archive field, directive, relationship or status event to the source. It requires no companion.

<!-- dreamdata:end
code: Finding-Rule-2
-->

<!-- dreamdata:begin
code: Admission-Rule-1
-->

### Decide the present submission separately

`Admission-Rule-1` · `Role-Auth-4` · Before first activation or later admission · The service MUST serialize competing decisions for the same project or source, or the same local custody. Before persistent effects it MUST assign a durable operation identity and retain the prior snapshot, authenticated submitter, proposed changes, affected identities, expected effects and recovery basis. Staging stays private.

At commitment the service MUST recheck the exact source and destination, accepted baseline, grants and their limits, identities, history tails, evidence and findings. Apply current admission requirements to the whole operation. Each required historical finding MUST be authorized and final, subject only to the simultaneous boundary confirmation in `Scope-Rule-2`. A missing, expired or stale basis cannot be used.

The service MUST evaluate new introductions separately from earlier generations and their later changes. Only actual durable acceptance can satisfy a registration requirement for a new version. A mandatory violation rejects the submission. An unresolved prerequisite blocks the submission that depends on it. The service MUST NOT accept a subset of a failed or blocked submission.

<!-- dreamdata:end
code: Admission-Rule-1
-->

<!-- dreamdata:begin
code: Admission-Rule-2
-->

### Record one durable outcome

`Admission-Rule-2` · `Role-Auth-4` · When accepting or refusing a submission · The service MUST make one durable decision control all acceptance effects and their visibility. On acceptance it MUST record the operation, custody, exact accepted states, findings and UTC acceptance time outside the documents, distinguishing project activation, historical admissions and genuine new registrations. The service MUST expose only a complete decided state and report success only when that state is recoverable and available.

A refusal MUST preserve accepted state and keep staged contents private. The service MUST retain the outcome for authorized lookup and give authorized callers the permitted grounds and corrective direction. On a live Git channel it MUST signal failure and identify rejected commands where the protocol permits. Include the diagnostic code, affected targets, rule, expected and observed conditions wherever known and disclosable. The service MUST NOT publish staged state, disclose restricted information or change a prior decision through diagnostics or retries.

<!-- dreamdata:end
code: Admission-Rule-2
-->

<!-- dreamdata:begin
code: Admission-Rule-3
-->

### Resolve interrupted operations

`Admission-Rule-3` · `Role-Auth-3`, `Role-Auth-4` · When completion or acknowledgement is uncertain · The service and custodian MUST establish the outcome from the authoritative decision by operation identity or a unique verified match. Missing replies, absent records and ambiguous matches prove neither acceptance nor refusal. Pending proof, they MUST withhold conflicting changes, rollback, competing activation, identity reuse and reads that depend on a disputed state. Independently verified reads remain subject to current access.

A proven commitment survives withdrawal or expiry. The time of acceptance and established protection remain unchanged. The service MUST reconcile all effects exactly once under valid recovery authority, without reimport or a new decision. A proven uncommitted attempt leaves the prior state authoritative. A further attempt requires current authorization and fresh checks. The same limits apply offline.

<!-- dreamdata:end
code: Admission-Rule-3
-->

<!-- dreamdata:begin
code: Continuity-Rule-1
-->

### Close the initial authority

`Continuity-Rule-1` · `Role-Auth-1`, `Role-Auth-3` · When the initial operation ends or its authority lapses · The custodian MUST record the outcome or remaining uncertainty, covered snapshot, open gaps and surviving authority. First successful activation closes bootstrap for that project or custody. Refusal, withdrawal or expiry ends the attempt without changing a durable decision. The owner MUST withhold any competing authorization while the outcome is uncertain. A new attempt requires proof of no prior commitment and a valid scope.

The custodian MUST present newly discovered history after activation only through ordinary authorized admission, using the managed submission route for shared work and local acceptance for Local Only work. The original service boundary and historical tests still apply. Repeat setup, recovery and background discovery cannot import later work or reopen bootstrap.

<!-- dreamdata:end
code: Continuity-Rule-1
-->

<!-- dreamdata:begin
code: Continuity-Rule-2
-->

### Hold disputed authority and reassess new evidence

`Continuity-Rule-2` · `Role-Auth-1`, `Role-Auth-2`, `Role-Auth-3`, `Role-Auth-4` · When instructions conflict, authority is uncertain or disputed, or material evidence changes · The affected participant MUST preserve the evidence, identify dependent decisions and withhold affected action and reliance. For conflicting instructions or uncertain or disputed authority the participant MUST refer the exact issue to the owner. Resumption requires the owner’s recorded resolution consistent with superior authority and effective governance, any necessary revision in force and a fresh assessment.

For an evidence gap alone, the authorized decision maker MAY resolve it on fresh proof within an existing grant. Independent work within an undisputed grant MAY continue. Later proof can establish an earlier fact. A later decision cannot supply a missing past prerequisite. Reassessment alone grants no rollback, source correction, deletion, status or release authority.

<!-- dreamdata:end
code: Continuity-Rule-2
-->

<!-- dreamdata:begin
code: Change-Rule-1
-->

### Control succession and open cases

`Change-Rule-1` · `Role-Auth-1` · When revising, replacing or revoking this policy · The owner MUST use a fresh eligible revision and independent histories for changed content. A replacement MUST identify its actual predecessor through `supersedes`, retain surviving entry identities and state its effective conditions. The owner MUST record the effect of replacement or revocation on open cases, grants, provisional findings and unresolved operations. Absent authority to continue, the affected action remains on hold. Prior evidence, valid decisions and protection survive.

<!-- dreamdata:end
code: Change-Rule-1
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Compliance

The owner performs the checks reserved below. Other checks use the reviewer under `Role-Auth-2`. An assessor MUST identify the scope, evidence examined and limits on independence, completeness or reliability. Self-checks cannot satisfy a requirement for independent assessment.

For each check the assessor MUST record an ordered result outside the input with the check code, exact subject, source location where available, rule and version, observed value, expected condition, basis and outcome. Distinguish structure, profile, references, authority, Approval, Progress, substantive findings, implementation, verification, admission and release.

Use `pass` only for demonstrated compliance, `fail` for a proven violation, `unresolved` for missing required evidence and `inapplicable` only with recorded grounds. Failure or uncertainty blocks the dependent positive claim. A correct refusal or hold can satisfy a rule about handling a claim. It cannot make the underlying claim pass or excuse failure of a separate prerequisite.

<!-- dreamdata:begin
code: Trust-Check-1
-->

### Trace authority to its source

`Trust-Check-1` · Checks `Trust-Rule-1` · The owner compares the exact sources, grants, approval conditions and prior custody evidence. Pass only if the full authority for each reliance stands without the submission or its proposed effects. An unverified approval condition or circular chain precludes a pass.

<!-- dreamdata:end
code: Trust-Check-1
-->

<!-- dreamdata:begin
code: Scope-Check-1
-->

### Verify the limits of the assignment

`Scope-Check-1` · Checks `Scope-Rule-1` · The reviewer compares the opening instruction, scope, assignments, grants and withdrawals with the actual actors and effects. Pass only if the operation was bounded, every past decision relied on had authority when made and each present effect has current authority. Expiry cannot invalidate a lawful earlier act or authorize a new one.

<!-- dreamdata:end
code: Scope-Check-1
-->

<!-- dreamdata:begin
code: Scope-Check-2
-->

### Test the boundary

`Scope-Check-2` · Checks `Scope-Rule-2` · The reviewer compares the service history, each act’s timing and any provisional finding. Pass only if the first availability controls, equal or uncertain ordering never qualifies, and each provisional finding becomes final only on proof of its sole remaining boundary condition at commitment.

<!-- dreamdata:end
code: Scope-Check-2
-->

<!-- dreamdata:begin
code: Access-Check-1
-->

### Test current access

`Access-Check-1` · Checks `Access-Rule-1` · The reviewer compares each attempted use and output with current permissions, including withdrawals. Pass only if every use and disclosure was authorized, derived results reveal no restricted information and coverage claims reflect the evidence available.

<!-- dreamdata:end
code: Access-Check-1
-->

<!-- dreamdata:begin
code: Custody-Check-1
-->

### Reconcile the inventory

`Custody-Check-1` · Checks `Custody-Rule-1` · The reviewer compares the frozen refs, reachable objects, parent comparisons and previous inventories. Pass only if every required state is accounted for, including transient and merge-only differences, external evidence stays distinct and incomplete history cannot support admission.

<!-- dreamdata:end
code: Custody-Check-1
-->

<!-- dreamdata:begin
code: Custody-Check-2
-->

### Trace local custody

`Custody-Check-2` · Checks `Custody-Rule-2` · The reviewer checks authorized inventories, transfer instructions, both endpoints and actual outputs. Pass only if no local material enters a commit, publication, automatic transfer or non-local reference, and a directed handoff preserves one proven continuation or holds writes while retaining both copies.

<!-- dreamdata:end
code: Custody-Check-2
-->

<!-- dreamdata:begin
code: Custody-Check-3
-->

### Compare with the release record

`Custody-Check-3` · Checks `Custody-Rule-3` · The reviewer checks the release inventory, requested operations, actual outputs and any defect disposition. Pass only if credit is confined to verified releases, unsupported claims are rejected or held as the evidence warrants, all prohibited user effects are prevented and suspected released defects follow the non-H route.

<!-- dreamdata:end
code: Custody-Check-3
-->

<!-- dreamdata:begin
code: Custody-Check-4
-->

### Recover the evidence independently

`Custody-Check-4` · Checks `Custody-Rule-4` · The reviewer compares retention authority, inventory, independent read-back results, original bytes and digests. Pass only if each relied-on decision can be reconstructed offline in its authorized custody and inability to retain required evidence blocks dependent action.

<!-- dreamdata:end
code: Custody-Check-4
-->

<!-- dreamdata:begin
code: Basis-Check-1
-->

### Reproduce the evidence assessment

`Basis-Check-1` · Checks `Basis-Rule-1` · The reviewer traces each material assertion to its original evidence and verification method. Pass only if another authorized reviewer can distinguish the facts established from unsupported claims, including the limits of any later recollection.

<!-- dreamdata:end
code: Basis-Check-1
-->

<!-- dreamdata:begin
code: Basis-Check-2
-->

### Reconstruct the applicable rules

`Basis-Check-2` · Checks `Basis-Rule-2` · The reviewer compares each act with the release, governance, grant and development history. Pass only if each relied-on conclusion holds throughout the proven interval, required instants and targets are established, any material ambiguity blocks reliance and later differences stay separate.

<!-- dreamdata:end
code: Basis-Check-2
-->

<!-- dreamdata:begin
code: Basis-Check-3
-->

### Distinguish development from release

`Basis-Check-3` · Checks `Basis-Rule-3` · The reviewer compares the authenticated Approval event, its effective period and the act’s purpose, time and development line. Pass only if the assessment covers every potentially affected act, credits exactly the authorized development effects and infers no product release.

<!-- dreamdata:end
code: Basis-Check-3
-->

<!-- dreamdata:begin
code: Basis-Check-4
-->

### Check the release pair

`Basis-Check-4` · Checks `Basis-Rule-4` · The reviewer compares the authorized release inventory and decision with the actual selection points, returning profile link and any claimed adoption. Pass only if incomplete, inconsistent, premature or unsupported claims receive no credit and existing protection remains intact.

<!-- dreamdata:end
code: Basis-Check-4
-->

<!-- dreamdata:begin
code: Origin-Check-1
-->

### Identify the original act

`Origin-Check-1` · Checks `Origin-Rule-1` · The reviewer compares the original source, evidence of issuance or acceptance, identity history and first observation. Pass only if a retired draft stays protected, an inherited occurrence creates no new origin and a claim of availability has affirmative support.

<!-- dreamdata:end
code: Origin-Check-1
-->

<!-- dreamdata:begin
code: Origin-Check-2
-->

### Separate the claims

`Origin-Check-2` · Checks `Origin-Rule-2` · The reviewer compares the owner’s actual instruction, exact target, applicable rule and service records. Pass only if each supported effect stands on its own evidence and neither the owner’s terminology nor a later import creates an earlier registration.

<!-- dreamdata:end
code: Origin-Check-2
-->

<!-- dreamdata:begin
code: History-Check-1
-->

### Replay each change

`History-Check-1` · Checks `History-Rule-1` · The reviewer compares predecessor states, both histories, requests and decision evidence. Pass only if legitimate historical operations keep their original order, competing introductions and concealed changes are detected, invalid tails remain distinguishable and no source, authority or event is invented.

<!-- dreamdata:end
code: History-Check-1
-->

<!-- dreamdata:begin
code: History-Check-2
-->

### Test changes without new objects

`History-Check-2` · Checks `History-Rule-2` · The reviewer compares original observations, intervening trees, prior decisions and ref mappings, including recreated refs. Pass only if every credited transition has authority for that line, later or sibling effects cannot change earlier answers and unexplained absence never counts as retirement.

<!-- dreamdata:end
code: History-Check-2
-->

<!-- dreamdata:begin
code: Finding-Check-1
-->

### Check the consequence of each finding

`Finding-Check-1` · Checks `Finding-Rule-1` · The reviewer compares each proposition, counterevidence, prerequisite and dependent decision. Pass only if disputed evidence without conclusive proof remains unresolved, every proved violation stays visible and no decision conflates occurrence, compliance and effect.

<!-- dreamdata:end
code: Finding-Check-1
-->

<!-- dreamdata:begin
code: Finding-Check-2
-->

### Recover the reasoning

`Finding-Check-2` · Checks `Finding-Rule-2` · The reviewer retrieves the decision record and checks it against the original evidence. Pass only if the actor, basis, times, limits, dependencies and each prior determination can be recovered without changing the files under assessment.

<!-- dreamdata:end
code: Finding-Check-2
-->

<!-- dreamdata:begin
code: Admission-Check-1
-->

### Challenge a mixed submission

`Admission-Check-1` · Checks `Admission-Rule-1` · The reviewer compares the proposed and prior states, operation record, competing attempts, evidence and grants at commitment or refusal. Pass only if every acceptance has valid findings and authority at commitment, old and new origins remain distinct and a stale, failed or blocked submission has no acceptance effect. Recording the refusal remains permissible.

<!-- dreamdata:end
code: Admission-Check-1
-->

<!-- dreamdata:begin
code: Admission-Check-2
-->

### Verify publication

`Admission-Check-2` · Checks `Admission-Rule-2` · The reviewer compares the durable outcome, visible state, permitted diagnostics and lookup results. Pass only if acceptance exposes one complete recoverable state, refusal preserves the prior state while explaining the rejection within current access limits, and neither outcome invents a registration or event.

<!-- dreamdata:end
code: Admission-Check-2
-->

<!-- dreamdata:begin
code: Admission-Check-3
-->

### Reconcile interruption and retry

`Admission-Check-3` · Checks `Admission-Rule-3` · The reviewer compares prior state, operation identity, possible matches, outcome evidence and recovered effects. Pass only if unresolved attempts remain isolated, committed effects survive a lost reply or later expiry exactly once, and an uncommitted attempt cannot resume on stale checks.

<!-- dreamdata:end
code: Admission-Check-3
-->

<!-- dreamdata:begin
code: Continuity-Check-1
-->

### Check closure and later discovery

`Continuity-Check-1` · Checks `Continuity-Rule-1` · The reviewer compares the opening instruction, final operation record and any later request. Pass only if authorization ends as specified, repeat activation is excluded and a late discovery uses the original boundary and an ordinary admission decision.

<!-- dreamdata:end
code: Continuity-Check-1
-->

<!-- dreamdata:begin
code: Continuity-Check-2
-->

### Trace a reopened decision

`Continuity-Check-2` · Checks `Continuity-Rule-2` · The reviewer compares the earlier findings, conflict or new evidence, affected uses, deciding authority and subsequent actions. Pass only if all affected action stopped, authority issues received the owner’s valid resolution before resumption and reassessment preserved prior records and actual chronology.

<!-- dreamdata:end
code: Continuity-Check-2
-->

<!-- dreamdata:begin
code: Change-Check-1
-->

### Verify the transition

`Change-Check-1` · Checks `Change-Rule-1` · The owner compares the decision, any successor, open cases, grants and outstanding effects. Pass only if existing sources and historical decisions remain intact, replacement takes effect through a valid successor and every affected case has a supported disposition or stays on hold.

<!-- dreamdata:end
code: Change-Check-1
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:begin
code: SEC-6
-->

## Exceptions and change

This policy permits no waiver. The owner alone MAY issue, revise or revoke it under `Change-Rule-1`. A proposal, review, higher number or implementation cannot change the rules.

Before approval the owner verifies jurisdiction, compatibility with superior authority, enforceability and delegation limits. Issuance requires explicit owner approval of the exact revision. Progress MAY reach `finished` only after the effective conditions, authorities, compliance checks and change procedure have been verified and review and issuance are complete. Ongoing compliance is separate.

Revocation or effective replacement ends future reliance without reinstating a predecessor. Loss of superior authority suspends affected reliance subject to its transition provisions. The end of a development policy does not itself end this policy. Closure of bootstrap ends the initial authority for that scope. Historical review remains available under effective governance.

<!-- dreamdata:end
code: SEC-6
-->

<!-- dreamdata:end
code: DOC
-->