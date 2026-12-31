<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-A-1
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Amendment
  SecondClassVersion: 1
title: "Recovery custody and exclusive project registration in DreamData Rust Core"
purpose: "Propose native optional recovery storage, temporary exclusive control of a registration source and exceptional recovery of offline Local Only writing authority."
owner: "Albus Xiao"
created_at: "2026-12-31T17:31:30Z"
related_files:
  - relation: proposes
    archive: DD-S-1-R-2
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: follows
    archive: DD-G-0-R-1
  - relation: follows
    archive: DD-G-1-R-2
  - relation: cites
    archive: "DD-S-1-R-2#Archive-Req-2"
  - relation: cites
    archive: "DD-S-1-R-2#Audit-Crit-2"
  - relation: cites
    archive: "DD-S-1-R-2#Registry-Req-1"
  - relation: cites
    archive: "DD-S-1-R-2#Registry-Req-2"
  - relation: cites
    archive: "DD-S-1-R-2#Local-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#API-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#API-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#API-Crit-1"
  - relation: references
    archive: "DD-S-1-R-2#API-Crit-2"
  - relation: references
    archive: "DD-S-1-R-2#Auth-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#Auth-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Recovery-Req-3"
  - relation: references
    archive: "DD-S-1-R-2#Recovery-Crit-3"
  - relation: references
    archive: "DD-S-1-R-2#SCP-Bnd-4"
  - relation: references
    archive: "DD-S-1-R-2#Receive-Req-3"
  - relation: references
    archive: "DD-S-1-R-2#Access-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Service-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Audit-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Remote-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Recovery-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Registry-Crit-2"
  - relation: references
    archive: "DD-S-1-R-2#SCP-Bnd-3"
  - relation: references
    archive: "DD-S-1-R-2#Limit-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#Isolation-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#Registry-Crit-1"
  - relation: references
    archive: "DD-S-1-R-2#Local-Crit-2"
  - relation: references
    archive: "DD-S-1-R-2#SCP-Bnd-2"
  - relation: references
    archive: "DD-S-1-R-2#Generation-Req-3"
  - relation: references
    archive: "DD-S-1-R-2#Event-Req-2"
  - relation: references
    archive: "DD-S-1-R-2#Version-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#SEC-8"
  - relation: references
    archive: "DD-S-1-R-2#Remote-Req-1"
  - relation: references
    archive: "DD-S-1-R-2#Local-Req-1"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-31T17:31:30Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cd22-ea6c-78b1-99d0-83337852a806"
ground: "The owner requested an amendment proposal. This exact text has not entered formal Approval review."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-31T18:24:26.767Z"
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
changed_at: "2026-12-31T18:26:04.117Z"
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
changed_at: "2026-12-31T17:31:30Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cd22-ea6c-78b1-99d0-83337852a806"
ground: "The proposed changes and checks are drafted. Review, disposition and adoption remain open."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-31T18:28:04.568Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved and waiting to be incorporated. "
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: finished
changed_at: "2026-12-31T21:17:33Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "Incorporated by `DD-S-1-R-3`. "
related_files:
  - relation: "requires"
    archive: "DD-S-1-R-3"
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  Recovery: "Optional recovery custody outside primary storage"
  Registry: "Cooperative preparation and temporary source custody"
  Local: "Exceptional recovery of Local Only writing authority"
entries:
  Chg: {meaning: Change, role: change}
  Check: {meaning: Verification, role: verification}
nodes:
  - {code: DOC, type: document, parent: null, title: "Recovery custody and exclusive project registration in DreamData Rust Core"}
  - {code: SEC-1, type: section, parent: DOC, role: amendment_basis, title: "Baseline and grounds"}
  - {code: SEC-2, type: section, parent: DOC, role: change_group, title: "Optional independent recovery custody"}
  - {code: Recovery-Chg-1, type: entry, parent: SEC-2, context: Recovery, entry: Chg, number: 1, title: "Keep additional storage optional"}
  - {code: Recovery-Chg-2, type: entry, parent: SEC-2, context: Recovery, entry: Chg, number: 2, title: "Verify a recoverable project state"}
  - {code: Recovery-Chg-3, type: entry, parent: SEC-2, context: Recovery, entry: Chg, number: 3, title: "Show limits and loss of recovery coverage"}
  - {code: Recovery-Chg-4, type: entry, parent: SEC-2, context: Recovery, entry: Chg, number: 4, title: "Restore only proven decisions"}
  - {code: SEC-3, type: section, parent: DOC, role: change_group, title: "Temporary exclusive custody during project registration"}
  - {code: Registry-Chg-1, type: entry, parent: SEC-3, context: Registry, entry: Chg, number: 1, title: "Require an explicit preparation step"}
  - {code: Registry-Chg-2, type: entry, parent: SEC-3, context: Registry, entry: Chg, number: 2, title: "Verify and maintain exclusive control"}
  - {code: Registry-Chg-3, type: entry, parent: SEC-3, context: Registry, entry: Chg, number: 3, title: "Release custody automatically after a safe result"}
  - {code: SEC-4, type: section, parent: DOC, role: change_group, title: "Exceptional recovery of Local Only writing authority"}
  - {code: Local-Chg-1, type: entry, parent: SEC-4, context: Local, entry: Chg, number: 1, title: "Define a narrow recovery operation"}
  - {code: Local-Chg-2, type: entry, parent: SEC-4, context: Local, entry: Chg, number: 2, title: "Prove the predecessor and exclude former writers"}
  - {code: Local-Chg-3, type: entry, parent: SEC-4, context: Local, entry: Chg, number: 3, title: "Commit one successor and contain a returning writer"}
  - {code: SEC-5, type: section, parent: DOC, role: impact, title: "Impact and verification"}
  - {code: Recovery-Check-1, type: entry, parent: SEC-5, context: Recovery, entry: Check, number: 1, title: "Verify independence and the ordinary installation"}
  - {code: Recovery-Check-2, type: entry, parent: SEC-5, context: Recovery, entry: Check, number: 2, title: "Compare the captured state with its decision"}
  - {code: Recovery-Check-3, type: entry, parent: SEC-5, context: Recovery, entry: Check, number: 3, title: "Trace the reported recovery boundary"}
  - {code: Recovery-Check-4, type: entry, parent: SEC-5, context: Recovery, entry: Check, number: 4, title: "Challenge a stale recovery point"}
  - {code: Registry-Check-1, type: entry, parent: SEC-5, context: Registry, entry: Check, number: 1, title: "Compare operator and machine interactions"}
  - {code: Registry-Check-2, type: entry, parent: SEC-5, context: Registry, entry: Check, number: 2, title: "Prove continuous exclusion"}
  - {code: Registry-Check-3, type: entry, parent: SEC-5, context: Registry, entry: Check, number: 3, title: "Follow interrupted custody through release"}
  - {code: Local-Check-1, type: entry, parent: SEC-5, context: Local, entry: Check, number: 1, title: "Verify recovery eligibility and authority"}
  - {code: Local-Check-2, type: entry, parent: SEC-5, context: Local, entry: Check, number: 2, title: "Distinguish a valid copy from a valid successor"}
  - {code: Local-Check-3, type: entry, parent: SEC-5, context: Local, entry: Check, number: 3, title: "Replay a lost decision and a former writer’s return"}
-->

<!-- dreamdata:begin
code: DOC
-->

# Recovery custody and exclusive project registration in DreamData Rust Core

This amendment proposes independent recovery storage as an option, exclusive control of the original repository during registration and a way to authorize one safe offline continuation after loss of a custodian.

<!-- dreamdata:begin
code: SEC-1
-->

## Baseline and grounds

`DD-S-1-R-2` · This amendment addresses the project owner’s Decisions 3, 4 and 6 for `dreamdata-core`. The baseline records Approval `approved` for `0.1.0-alpha` development and Progress `active`. Those decisions remain attached to the baseline. The owner selected the outcomes below. The concrete defaults, evidence tests, failure handling and acceptance cases in this amendment are proposed terms for review.

| Decision | Owner’s direction | Gap in the baseline |
| --- | --- | --- |
| 3 | Provide native independent recovery custody as a configurable capability. Ordinary use requires no extra hardware or destination. | `DD-S-1-R-2#Archive-Req-2` secures an independent archive. `DD-S-1-R-2#Audit-Crit-2` tests recovery against a trusted backup. Both could be met with no Core operation to create or check a second physical copy. |
| 4 | Ask the operator to close competing applications, verify the condition, take and maintain temporary exclusive custody and release it automatically on completion. | `DD-S-1-R-2#Registry-Req-1` requires a stable source and `DD-S-1-R-2#Registry-Req-2` requires recoverable activation. Neither expressly requires this interaction or defines when control of the original returns. |
| 6 | Allow separately authorized recovery after loss of the prior Local Only custodian, subject to proof of continuity and exclusion. | `DD-S-1-R-2#Local-Req-2` requires both ends of a transfer to be reconciled. If one end is permanently unavailable, indefinite suspension could satisfy the baseline even where a single safe continuation is independently provable. |

**Reading the changes.** Every change applies to the same immutable baseline. Each proposes one requirement together with its decision criterion and any explicitly identified edits. Block quotes supply proposed wording. For a new entry, use the bold title immediately before its quote. A quoted edit within an existing entry preserves its title. Preserve surviving logical identities, references, associations and unrelated obligations. The receiving revision establishes its own identity, histories and succession statement. Add corresponding declaration rows and matching spans in the same order as the visible text. Use the existing context, symbol, role and parent of each insertion anchor with the stated new number. Each group has two immutable anchors, one for requirements and one for criteria. Build each sequence in ascending order, then insert the entire sequence once at its own anchor. References inside proposed text select entries in the receiving specification.

**Common contract.** Every proposed operation falls under `DD-S-1-R-2#API-Req-1` and applicable previews under `DD-S-1-R-2#API-Req-2`. Each paired criterion below also exercises `DD-S-1-R-2#API-Crit-1` and `DD-S-1-R-2#API-Crit-2` on the new behavior. Retain their decision standards. The existing authority and disclosure rules in `DD-S-1-R-2#Auth-Req-1` and `DD-S-1-R-2#Auth-Req-2` apply at every affected step. No product operation supplies its own permission.

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Optional independent recovery custody

<!-- dreamdata:begin
code: Recovery-Chg-1
-->

### Keep additional storage optional

`Recovery-Chg-1` · Insert `Recovery-Req-4` and `Recovery-Crit-4` to start the two sequences immediately after `DD-S-1-R-2#Recovery-Req-3` and `DD-S-1-R-2#Recovery-Crit-3`, respectively.

Decision 3 · Add native configuration under the existing storage and retrieval boundary. In `DD-S-1-R-2#SCP-Bnd-4` replace “consistency checks and recovery” with “consistency checks, mandatory recovery and configurable additional recovery custody”. Retain the full archive obligation in `DD-S-1-R-2#Archive-Req-2`. A second directory can share the primary device’s fate. No other decision group is a prerequisite.

**Configure an additional recovery destination**

> `Recovery-Req-4` · Within `SCP-Bnd-4` · When the Core is installed or a recovery destination is configured
>
> The Core MUST natively support authorized configuration, inspection, replacement and disabling of a recovery destination outside the failure boundary of primary physical storage. Additional custody MUST be disabled until explicitly configured. The Core MUST retain the last authorized setting across restart, rechecking the effective destination before use. With no such destination, installation and ordinary operations MUST remain supported, including registration, admission, retrieval, audit and mandatory recovery. No additional device, external backup product or remote storage service is a prerequisite.
>
> The Core MUST verify the destination’s identity, access restrictions, retention authority and independence from loss of the primary device before claiming independent coverage. A different path or logical partition on that device is insufficient. It MUST reject an unauthorized or unverified change without replacing the last valid configuration. A disabled or superseded destination MUST receive no new captures under that configuration. Disabling or replacing a destination grants no deletion authority. Every configuration MUST preserve `Archive-Req-2`, `Audit-Req-2` and `Recovery-Req-2`.

**Run with and without a second device**

> `Recovery-Crit-4` · Checks `Recovery-Req-4` · Start with one device and no destination. Register, push and retrieve accepted work. In an isolated copy remove both Git repositories and all derived indexes, retain the mandatory archive and retrieve the same work. Then enable and replace independent storage under authority, try an alias on the primary device, withdraw permission and attempt replacement. Restart after enablement and after replacement. Disable under valid authority, restart and request another backup. · Pass only if ordinary work and archival retrieval succeed without extra storage, valid independent storage can be enabled and replaced under authority, only the last valid configuration survives restart, no capture uses a disabled or replaced target and disabling causes no archival loss or unsupported protection claim.

<!-- dreamdata:end
code: Recovery-Chg-1
-->

<!-- dreamdata:begin
code: Recovery-Chg-2
-->

### Verify a recoverable project state

`Recovery-Chg-2` · Append `Recovery-Req-5` immediately after the proposed `Recovery-Req-4` and `Recovery-Crit-5` immediately after the proposed `Recovery-Crit-4` in the sequences anchored by `Recovery-Chg-1`.

Decision 3 · Define what a successful backup covers. A collection of individually readable files can mix decisions from different times. Preserve the single visible decision in `DD-S-1-R-2#Receive-Req-3` and the access limits in `DD-S-1-R-2#Access-Req-2`.

**Create and verify a recovery point**

> `Recovery-Req-5` · Within `SCP-Bnd-4` · When additional custody is configured and an authorized backup or verification is requested
>
> The Core MUST natively capture and independently verify a consistent accepted project state. It MUST pin one snapshot and its durable decision throughout capture. Bind the project, destination, scope and decision to the exact managed Git objects and refs, project binding, archival sources, histories, prior decisions and inputs needed to rebuild derived views. Distinguish included, excluded and unavailable material. A missing required part precludes credit for that scope.
>
> Before writing any protected data, the Core MUST verify the effective destination, active configuration, physical independence, retention rights and current authority over every included source and partition. It MUST maintain these guarantees through transfer and recheck them before crediting the point. Stop on substitution, loss of proof or withdrawal. Keep incomplete data private. An unfinished or failed attempt MUST NOT replace an earlier verified point. Exclude Local Only material from shared backups and credentials from manifests. A backup grants no access to accepted data.
>
> The Core MUST independently read back the destination, compare exact bytes, digests and provenance with the pinned originals, and verify reconstruction of the claimed scope. Before reporting success, durably record the verified point and its evidence so that origin, coverage and integrity can be authenticated after loss of the primary device, independently of claims in the selected copy. Resolve interrupted outcomes under `Recovery-Req-2`.

**Verify a backup during publication**

> `Recovery-Crit-5` · Checks `Recovery-Req-5` · Capture during publication and verify the destination independently. Repeat with a missing retired source, mixed decisions, altered evidence, a restricted partition and interruption before and after recording verification. Before the first write, during transfer and before credit, separately substitute the destination, change configuration and withdraw authority. · Pass only if a valid capture reconstructs exactly one committed snapshot, substitutions receive no protected writes, lost authority stops affected work, only complete verified scopes receive credit, incomplete sets remain private and recovery preserves prior proof without duplicate effects.

<!-- dreamdata:end
code: Recovery-Chg-2
-->

<!-- dreamdata:begin
code: Recovery-Chg-3
-->

### Show limits and loss of recovery coverage

`Recovery-Chg-3` · Append `Recovery-Req-6` immediately after the proposed `Recovery-Req-5` and `Recovery-Crit-6` immediately after the proposed `Recovery-Crit-5` in the sequences anchored by `Recovery-Chg-1`.

Decision 3 · Distinguish the last verified point from the latest accepted work. A healthy listener under `DD-S-1-R-2#Service-Req-2` cannot show whether an additional copy is usable. This change proposes continued ordinary operation on loss of optional storage alone.

**Report protection and handle loss of the destination**

> `Recovery-Req-6` · Within `SCP-Bnd-4` · When recovery status is requested or protection changes
>
> The Core MUST report to authorized operators whether additional custody is disabled, configured but unverified, verified for a stated scope, or degraded. Distinguish present reachability from past verification. Identify the destination, physical loss exposure, latest verified point for each covered scope, snapshot and decision, UTC verification time, exclusions, failures, pending work and any later accepted interval outside verified coverage. Show an absent point explicitly. Unknown limits MUST be explicit. A past success cannot establish current availability or protection of later decisions.
>
> For an enabled destination, loss, substitution, capacity exhaustion, interruption or failed verification MUST result in degraded status and withholding of affected recovery claims. The Core MUST retain prior verification records, surviving verified copies and failure evidence. It MUST identify unavailable or lost copies explicitly. A verification record cannot stand in for lost bytes. The Core MUST require renewed verification before restoring credit. Loss of optional storage alone MUST NOT block ordinary operations. Any failure of mandatory integrity, preservation or decision evidence still blocks dependent use. The Core MUST NOT report unverified work as recoverable.

**Expose an uncovered interval**

> `Recovery-Crit-6` · Checks `Recovery-Req-6` · Observe disabled and configured states before a first backup. Verify a point, accept later work, disconnect the destination and attempt another backup. Repeat with exhausted capacity, a substituted device and an interrupted write. Reconnect and verify again. On separate runs lose the sole optional copy and damage a required primary record. · Pass only if reports identify exactly the proven scope and any uncovered interval or uncertainty, optional failure alone leaves ordinary operations available, a lost copy has no usable credit, renewed credit requires fresh proof and damaged mandatory evidence blocks dependent use.

<!-- dreamdata:end
code: Recovery-Chg-3
-->

<!-- dreamdata:begin
code: Recovery-Chg-4
-->

### Restore only proven decisions

`Recovery-Chg-4` · Append `Recovery-Req-7` immediately after the proposed `Recovery-Req-6` and `Recovery-Crit-7` immediately after the proposed `Recovery-Crit-6` in the sequences anchored by `Recovery-Chg-1`.

Decision 3 · Specify a native restoration path under `DD-S-1-R-2#Audit-Req-2`. Preserve the prohibition on alternate admission in `DD-S-1-R-2#Remote-Req-2` and the interruption duties of `DD-S-1-R-2#Recovery-Req-2`. A valid older backup cannot by itself prove the latest decision.

**Restore from additional custody**

> `Recovery-Req-7` · Within `SCP-Bnd-4` · When an authorized operator selects a recovery point for restoration
>
> The Core MUST provide native restoration under verified recovery authority. It MUST authenticate the selected point, its identity, scope and provenance against trusted evidence that survives loss of primary storage. Compare the supplied bytes and independently computed digests against that evidence. An internally consistent copy alone is insufficient. Preserve conflicting evidence, reconstruct in isolation and compare the project binding, refs, objects, archive, decisions and rebuilt views. Resolve interrupted operations under `Recovery-Req-2`. Restoration alone cannot reactivate credentials, permissions or endpoints.
>
> The Core MUST NOT introduce history, rewind accepted work or infer absence of later decisions from a backup. Before publishing, it MUST serialize with conflicting changes and revalidate authority, source integrity, current project identity and the latest proven decision through commitment. If later acceptance is proven, include the entire verified continuation or withhold publication. If freshness, completeness or continuity cannot be proven, preserve uncertainty, permit only independently verified authorized reads and withhold affected writes and disputed answers.
>
> The Core MUST publish only the fully reconciled result, once. A failed attempt MUST preserve the prior state and all surviving evidence. A retry MUST resolve the earlier outcome before acting.

**Recover without rewinding history**

> `Recovery-Crit-7` · Checks `Recovery-Req-7` · Lose primary storage in an isolated fixture and restore using surviving independent proof of the point and latest decision. Repeat with a later acceptance, unknown later history, conflicting evidence, corrupt bytes and a self-consistent untrusted copy. Between validation and publication, separately advance the baseline and withdraw authority. Interrupt each persistent boundary, restart and retry. · Pass only if a fully proven current state reopens once, no stale, untrusted or unauthorized state is published, gaps prevent dependent use, verified authorized reads remain possible and no attempt registers work, rewrites history or revives a grant.

<!-- dreamdata:end
code: Recovery-Chg-4
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Temporary exclusive custody during project registration

<!-- dreamdata:begin
code: Registry-Chg-1
-->

### Require an explicit preparation step

`Registry-Chg-1` · Insert `Registry-Req-3` and `Registry-Crit-3` to start the two sequences immediately after `DD-S-1-R-2#Registry-Req-2` and `DD-S-1-R-2#Registry-Crit-2`, respectively.

Decision 4 · In `DD-S-1-R-2#SCP-Bnd-3` replace “Project registration” with “Project registration with temporary exclusive source custody”. Operator preparation precedes staging and grants no authority. No other decision group is a prerequisite.

The operator’s response is proposed as a separate request so human waiting cannot suspend a running operation or evade `DD-S-1-R-2#Limit-Req-1`.

**Ask the operator to close competing applications**

> `Registry-Req-3` · Within `SCP-Bnd-3` · When an authorized operator starts initial registration of an original local repository or its recovery requires fresh custody
>
> The Core MUST explicitly ask the operator to close competing applications and stop background access to the identified source. Explain the temporary restriction, required action and conditions for release. The Rust library, CLI and native bindings MUST expose the request in a structured result. The CLI MUST present the request to the operator. Every interface MUST require an explicit response bound to the actor, source, project, destination and current preparation attempt. An unattended default, preview or prior consent to another attempt cannot satisfy this condition.
>
> Returning the prompt MUST end the request without holding a worker for human input, starting new custody, staging a clone or changing the repository. Waiting on an interrupted operation MUST preserve any restrictions still needed for safety. The operator supplies confirmation in a subsequent request. The Core MUST recheck authority, identity and inputs, consume a confirmation at most once and prevent advancement on missing, declined, cancelled, replayed, mismatched or closed-attempt responses. Expiry or withdrawal of the operator’s authority blocks further reliance on that response. Apply `Limit-Req-1` from the start of each service request. A retry MUST NOT reset a running decision’s budget or create a competing attempt.

**Observe operator preparation**

> `Registry-Crit-3` · Checks `Registry-Req-3` · Use each interface with and without a response. Confirm once, repeat after closure, decline or cancel a fresh attempt, let the grant expire, replay a confirmation, and separately change the source, operator or destination. Delay the human response. In another run exceed the processing limit on an active request. · Pass only if every route requires explicit preparation, only a matching live response reaches independent checks, waiting holds no worker or newly acquired custody and each active request retains its applicable limits.

<!-- dreamdata:end
code: Registry-Chg-1
-->

<!-- dreamdata:begin
code: Registry-Chg-2
-->

### Verify and maintain exclusive control

`Registry-Chg-2` · Append `Registry-Req-4` immediately after the proposed `Registry-Req-3` and `Registry-Crit-4` immediately after the proposed `Registry-Crit-3` in the sequences anchored by `Registry-Chg-1`.

Decision 4 · A process observed as idle can resume during acquisition. Add an enforceable condition to staging and activation without weakening `DD-S-1-R-2#Isolation-Req-1`. The trigger remains a repository local to the registering service.

**Exclude competing access throughout registration**

> `Registry-Req-4` · Within `SCP-Bnd-3` · When preparation has been confirmed and registration would inspect or change the source
>
> The Core MUST independently verify the absence of competing access and acquire temporary exclusive custody of the original repository. Within authorized scope it MUST control every access path that could disturb the snapshot, change the effective destination or expose provisional settings for use, including aliases and previously open handles. If an uncontrolled dependency could invalidate custody, the Core MUST stop without extending authority over other resources.
>
> The Core MUST prevent or detect races between verification and acquisition. It MUST revalidate the source, configuration, absence of conflict and effective destination under custody before taking the snapshot. A confirmation, process list, advisory lock or point-in-time snapshot alone cannot prove exclusion.
>
> If competition exists, access during acquisition is uncertain or exclusion cannot be enforced, the Core MUST stop before staging or changing the source. Return the permitted cause and specific corrective action. The Core MUST NOT terminate applications on the operator’s behalf or discard local work. It MUST maintain exclusion through validation, provisional configuration, final checks and the decision until verified completion or safe refusal. Loss of proof blocks further dependent effects pending reconciliation under `Registry-Req-5`.

**Race acquisition and activation**

> `Registry-Crit-4` · Checks `Registry-Req-4` · Keep a competing client open, start one during acquisition, use an alias, retain a prior handle and attempt concurrent reads of provisional settings and writes to the source during activation. Repeat with an uncontrolled configuration dependency and a quiescent repository with staged and unstaged work. · Pass only if a valid case succeeds, competing access or unverifiable acquisition prevents staging with actionable diagnostics, no rival can affect the snapshot or use provisional settings, and applications, unrelated configuration and local work survive.

<!-- dreamdata:end
code: Registry-Chg-2
-->

<!-- dreamdata:begin
code: Registry-Chg-3
-->

### Release custody automatically after a safe result

`Registry-Chg-3` · Append `Registry-Req-5` immediately after the proposed `Registry-Req-4` and `Registry-Crit-5` immediately after the proposed `Registry-Crit-4` in the sequences anchored by `Registry-Chg-1`.

Decision 4 · Append the following sentence to `DD-S-1-R-2#Registry-Req-2`. Retain its existing protection for independent edits and the single publication decision in `DD-S-1-R-2#Receive-Req-3`.

> Exclusive custody and its recovery MUST follow `Registry-Req-5` and MUST NOT turn a completed registration lookup into a new activation.

In `DD-S-1-R-2#Registry-Req-1` insert the following sentence immediately before “Stage an isolated, independent bare clone”.

> The Core MUST complete operator preparation and establish verified exclusive custody under `Registry-Req-3` and `Registry-Req-4` before staging, then retain or release that custody under `Registry-Req-5`.

In `DD-S-1-R-2#Registry-Crit-1`, insert “Provide valid operator confirmation for each otherwise eligible attempt. Preserve staged and unstaged edits without requiring access by another writer during staging.” immediately before the pass condition.

In `DD-S-1-R-2#Registry-Crit-2` replace “a source ref change during staging” with “an attempted source ref change during protected staging”. Immediately before its pass condition insert “Separately simulate loss of exclusion and a changed source ref before the decision. Exercise subsequent independent edits after an interruption without assuming concurrent changes can succeed under verified custody.” Append the following condition to its decision standard.

> Verified custody prevents competing edits. A detected source change or loss of exclusion before the decision prevents commitment on that basis. Uncertain outcomes remain protected until resolved.

**Reconcile and release registration custody**

> `Registry-Req-5` · Within `SCP-Bnd-3` · When registration requires custody or recovery, reaches a decision, stops, times out or is interrupted
>
> The Core MUST durably identify the operation and prior state before any persistent effect, including a lasting restriction on source access. It MUST record the configuration, ownership, intended changes and recovery basis before modifying the source or registry. On verified completion it MUST automatically release temporary custody. On proven noncommit it MUST undo only changes still owned by the attempt, verify safe restoration and release custody automatically. On cancellation or failure with no source effect it MUST release any acquired custody once that outcome is proven.
>
> The Core MUST preserve necessary restrictions across interruption and restart and resolve the existing operation before competing work. Timeout or a lost reply does not establish refusal. Before further source changes the Core MUST re-establish verified exclusion. Fresh acquisition requires renewed preparation and independent checks for the same operation. Until resolved, preserve all independent edits, report conflicts and block disputed access. The Core MUST complete a proven commitment exactly once and release custody automatically when safe, including after an interruption of release itself.
>
> Custody applies only to initial registration and its unfinished recovery. After safe completion the Core MUST NOT require original custody for lookup, push or fetch. Ordinary operations remain independent of the original repository.

**Observe release and crash recovery**

> `Registry-Crit-5` · Checks `Registry-Req-5` · Inspect access after success, cancellation and refusal. Interrupt on both sides of custody acquisition, provisional configuration, commitment, completion and release. Repeat with an unavailable outcome, a later independent edit and a lost reply. Force reacquisition, withhold confirmation and then resume the same operation with fresh authorization. After completion remove access to the original and use the managed endpoint. · Pass only if safe outcomes release automatically, uncertainty and delayed confirmation preserve necessary protection, edits survive, recovery never duplicates activation and the endpoint remains usable independently of the original.

<!-- dreamdata:end
code: Registry-Chg-3
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Exceptional recovery of Local Only writing authority

<!-- dreamdata:begin
code: Local-Chg-1
-->

### Define a narrow recovery operation

`Local-Chg-1` · Insert `Local-Req-3` and `Local-Crit-3` to start the two sequences immediately after `DD-S-1-R-2#Local-Req-2` and `DD-S-1-R-2#Local-Crit-2`, respectively.

Decision 6 · In `DD-S-1-R-2#SCP-Bnd-2` replace “identity protection” with “exceptional recovery of Local Only custody, identity protection”. The new path addresses an unavailable prior custodian. Ordinary transfer and restoration keep their existing safeguards. No other decision group is a prerequisite.

**Open an exceptional local recovery assessment**

> `Local-Req-3` · Within `SCP-Bnd-2` · When a previous Local Only custodian cannot participate and a recovery request is made
>
> The Core MUST support distinct offline recovery of Local Only records and companions. It MUST require independent proof of permanent loss or verified unavailability that prevents ordinary reconciliation. Recovery requires separate express authority for the exact custody, affected identities, proposed successor, operation and limits. Possession of a backup, ordinary write permission or an unsupported assertion of loss does not suffice.
>
> The Core MUST verify current governance, jurisdiction, conditions and superior restrictions independently of recovery evidence. Authenticate the operator. Verify both the competent decision maker’s authorization and the operator’s authority to execute it, including applicable grants, scope, times, expiry and withdrawal. If governing authority is absent, uncertain or requires reconciliation that cannot be completed, the Core MUST withhold continuation.
>
> The Core MUST keep evidence and proposed changes within authorized local custody, preserve all available sources and conflicting accounts and withhold affected writes pending a proven continuation. Recovery MUST NOT require Git, publication, network access or a configured additional recovery destination. Insufficient offline proof leaves the affected scope suspended. Authorized, independently verified reads remain available.

**Separate recovery from ordinary handoff**

> `Local-Crit-3` · Checks `Local-Req-3` · Request offline recovery after proven device loss and, separately, verified unavailability. Repeat with the former custodian able to participate, an unsupported loss claim, ordinary write permission only, an expired operator grant, a mandatory live reconciliation rule, a missing recovery decision and an unauthorized recipient. Compare an ordinary directed handoff. · Pass only if eligible and separately authorized requests reach continuation assessment, all others are refused or held, opening a case cannot enable writes, ordinary handoff still reconciles both ends and no local evidence leaves authorized custody.

<!-- dreamdata:end
code: Local-Chg-1
-->

<!-- dreamdata:begin
code: Local-Chg-2
-->

### Prove the predecessor and exclude former writers

`Local-Chg-2` · Append `Local-Req-4` immediately after the proposed `Local-Req-3` and `Local-Crit-4` immediately after the proposed `Local-Crit-3` in the sequences anchored by `Local-Chg-1`.

Decision 6 · An intact but stale backup can omit an accepted operation or an intervening transfer. The exceptional path needs evidence outside the restorable copy. Retain original protection under `DD-S-1-R-2#Generation-Req-3` and the genuine-event requirements of `DD-S-1-R-2#Event-Req-2`.

**Establish one trustworthy continuation**

> `Local-Req-4` · Within `SCP-Bnd-2` · When an eligible exceptional recovery would resume writing
>
> The Core MUST verify the latest trustworthy predecessor from evidence independent of the copy being restored. The Core MUST establish the exact identities, original generation and any registration, protected bytes, both histories, order of changes, prior custody decisions and outcomes of outstanding operations. It MUST resolve missing intervals, competing claims and possible later decisions before continuation. A self-consistent backup, timestamps or a choice of preferred copy alone cannot establish freshness.
>
> The Core MUST establish effective, durable exclusion of the former writer and all competing continuations, including restored or duplicated copies, before making a successor writable. Loss of contact, a local record of revocation or an owner assertion alone cannot prove exclusion. If freshness or exclusion cannot be demonstrated, the Core MUST preserve evidence, explain the unresolved conditions within access limits and withhold every dependent write. No authority can waive these tests.

**Challenge continuity with a copied writer**

> `Local-Crit-4` · Checks `Local-Req-4` · Present a proven latest predecessor with independent exclusion evidence. Repeat with a stale but internally valid backup, an unseen later append revealed by a separate record, an unresolved operation, competing successors, identical restored copies and a former writer that can still exercise its authority. · Pass only if the proven latest state with enforceable exclusion qualifies, ambiguous copies cannot become writable, and every unsupported case remains suspended without changing source bytes or histories.

<!-- dreamdata:end
code: Local-Chg-2
-->

<!-- dreamdata:begin
code: Local-Chg-3
-->

### Commit one successor and contain a returning writer

`Local-Chg-3` · Append `Local-Req-5` immediately after the proposed `Local-Req-4` and `Local-Crit-5` immediately after the proposed `Local-Crit-4` in the sequences anchored by `Local-Chg-1`.

Decision 6 · Bind the recovery decision to a single continuation without changing a document under `DD-S-1-R-2#Version-Req-1`. Apply the interruption guarantees of `DD-S-1-R-2#Recovery-Req-2` within offline custody.

In `DD-S-1-R-2#Local-Req-2` replace only “Reconcile both ends of a transfer before allowing further writes.” with the following text.

> The Core MUST reconcile both ends of an ordinary transfer before allowing further writes. If the previous custodian is permanently lost or its unavailability is independently verified, only a distinct exceptional recovery under `Local-Req-3` through `Local-Req-5` can establish a continuation without live reconciliation with that custodian.

**Decide and reconcile exceptional recovery**

> `Local-Req-5` · Within `SCP-Bnd-2` · When the Core commits, retries or reconciles an exceptional local recovery or a former custodian returns
>
> The Core MUST serialize competing requests. At commitment it MUST recheck the loss or unavailability, governing rules, recovery decision, operator authority, unchanged predecessor and effective exclusion. If the former custodian can participate again before commitment, the Core MUST stop exceptional recovery and require ordinary authorized reconciliation where possible or hold writes. An uncertain outcome requires proof of whether commitment occurred before choosing either route.
>
> The Core MUST durably bind one operation identity, UTC decision time, decision maker, operator, scope, evidence, prior custody, exact predecessor, invalidation of former authority and exactly one successor outside the documents. Only verified commitment permits that successor to continue. Each later write MUST independently verify current authority and exclusive continuation. No recovery creates a registration, changes classification or generation, alters source bytes or histories, fabricates an event, rolls back or silently merges states.
>
> A refusal grants no writing authority. Interruption or an unknown outcome MUST suspend conflicting writes pending proof. Reconcile a proven result exactly once, with fresh checks for an uncommitted attempt. After commitment a returning custodian or former copy MUST remain excluded from writing under its former authority. Preserve its evidence and compare it with the decided sequence. On any disputed predecessor, competing tail or loss of exclusion the Core MUST suspend affected writes, preserve both accounts and require authorized reconciliation.

**Recover once and test a returning custodian**

> `Local-Crit-5` · Checks `Local-Req-5` · With independent proof recover offline without additional custody and try a new authorized append. Race valid requests, revoke authority, or restore contact with the former custodian before commitment. Interrupt each persistent boundary and retry after a lost reply. Return an unchanged former copy and then a divergent one after commitment. Try an append after loss of exclusion. · Pass only if a valid recovery enables exactly one successor and one separately authorized append, pre-decision return stops exceptional recovery, withdrawal and uncertainty confer no authority, replay changes nothing and no recovery changes the documents. Former authority stays invalid after commitment. Divergence or lost exclusion suspends affected writes and preserves all evidence.

<!-- dreamdata:end
code: Local-Chg-3
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Impact and verification

Each decision group is independent of the other two. Within a group, all changes, scope edits, paired criteria and common client coverage require joint adoption. The order of insertion is separate from this dependency. In particular, the custody hold in `Registry-Chg-2` depends on release and reconciliation in `Registry-Chg-3`. A narrower decision can select complete groups by their exact change entries. A selection that splits a group requires a revised proposal resolving its dependencies and references before adoption. Acceptance of fewer than all three groups cannot approve this unchanged proposal in full. For the full set the existing 76 requirements and 77 criteria retain their identities. Ten new requirements and ten new criteria bring the totals to 86 and 87.

**Compatibility.** Keep the original archive, histories and linked evidence. No existing acceptance, custody or policy decision is enlarged. The baseline remains the target of existing plans and reports. An adopting specification needs its own identity, histories, governing links and review. It records `supersedes` only for actual replacement and `incorporates` for the adopted material, identifying exact change entries for partial adoption. Approval of the proposal alone implements no change. Retain the outcome, basis and review record for every item, including deferred and declined items. Verify any adoption against the receiving text and its outgoing links before claiming completed disposition.

**Risks.** The latest backup can lag accepted work. The proposal promises neither automatic failover nor zero loss after destruction of primary storage. Backup scheduling and media selection remain implementation and operating choices. Source exclusion can be unavailable in a given environment. A disconnected copy can lack independent continuity evidence. Where effective governance still requires live reconciliation, the exceptional path remains unavailable until that requirement is met or validly changed. The proposal grants no exception to governance. Unsupported conditions require a hold or safe refusal under the relevant change. Demonstrating a working positive case remains mandatory.

**Verification.** Compare each authorized change with the receiving text, declarations, placement, local references and exact adoption links. Retain the comparison, deciding authority, outcome and any remaining discrepancy per change. Reassess every plan, test and claim affected by the adopted behavior. No implementation, qualification or product execution is claimed here. For each check below, distinguish verification of the receiving text and test coverage from any later product result. A proposal may be assessed without executing its tests. No unexecuted case counts as a product pass.

Apply the acceptance conditions in `DD-S-1-R-2#SEC-8` to every proposed case. Use isolated fixtures. Exercise each applicable operation through the Rust library, CLI and native bindings. Compare versioned results, authority and effects. Test each applicable preview without acquiring control, changing custody or committing work, then change an input or grant before execution. Require fresh checks and safe refusal on a stale basis. Retain exact before and after states, permitted diagnostics and interruption traces. Current authority limits access to all evidence.

<!-- dreamdata:begin
code: Recovery-Check-1
-->

### Verify independence and the ordinary installation

`Recovery-Check-1` · Covers `Recovery-Chg-1` · Compare the receiving scope and configuration contract with the mandatory archive and service lifecycle. Retain configuration histories, physical failure boundaries, a clean installation inventory and the retrieval comparison. Pass only if the feature is built in, use is optional and every baseline preservation guarantee survives both settings.

<!-- dreamdata:end
code: Recovery-Check-1
-->

<!-- dreamdata:begin
code: Recovery-Check-2
-->

### Compare the captured state with its decision

`Recovery-Check-2` · Covers `Recovery-Chg-2` · Inspect the coverage inventory, protected destination and verification decision. Retain the pinned snapshot, authorization checks, destination observations, independent comparisons and restart outcomes. Pass only if all credited points remain verifiable without the primary device, failed transfers retain no usable claim and capture cannot change accepted history.

<!-- dreamdata:end
code: Recovery-Check-2
-->

<!-- dreamdata:begin
code: Recovery-Check-3
-->

### Trace the reported recovery boundary

`Recovery-Check-3` · Covers `Recovery-Chg-3` · Compare authorized status output with acceptance and destination histories before, during and after interruption. Retain each version of the report and the proof behind it. Pass only if a stale backup never implies current coverage and optional degradation cannot hide a mandatory failure.

<!-- dreamdata:end
code: Recovery-Check-3
-->

<!-- dreamdata:begin
code: Recovery-Check-4
-->

### Challenge a stale recovery point

`Recovery-Check-4` · Covers `Recovery-Chg-4` · Review the restoration criteria with current, stale and disputed backups. Retain the restored inventory, evidence of the latest decision, rebuilt-view comparisons and restart outcomes. Pass only if every usable restored state is supported by that evidence and a missing interval cannot silently become a rollback.

<!-- dreamdata:end
code: Recovery-Check-4
-->

<!-- dreamdata:begin
code: Registry-Check-1
-->

### Compare operator and machine interactions

`Registry-Check-1` · Covers `Registry-Chg-1` · Compare the proposed preparation step with ordinary registration, previews and request limits. Retain the human prompt, decoded client exchanges, timestamps, resource observations and source comparisons. Pass only if clients agree on the gate and an unanswered prompt has no registration effect.

<!-- dreamdata:end
code: Registry-Check-1
-->

<!-- dreamdata:begin
code: Registry-Check-2
-->

### Prove continuous exclusion

`Registry-Check-2` · Covers `Registry-Chg-2` · Inspect the acquisition sequence and adversarial cases under the supported source conditions. Retain event order, independent access observations, endpoint checks, repository comparisons and refusal diagnostics. Pass only if no unchecked interval can invalidate the protected input or make a tentative binding usable.

<!-- dreamdata:end
code: Registry-Check-2
-->

<!-- dreamdata:begin
code: Registry-Check-3
-->

### Follow interrupted custody through release

`Registry-Check-3` · Covers `Registry-Chg-3` · Compare the revised lifecycle with `DD-S-1-R-2#Registry-Crit-2` and `DD-S-1-R-2#Remote-Req-1`. Retain custody and operation identities, pre- and post-recovery configurations, independent access attempts and endpoint results. Pass only if provisional effects never escape, each acquired restriction ends safely and no normal Git request depends on the original.

<!-- dreamdata:end
code: Registry-Check-3
-->

<!-- dreamdata:begin
code: Local-Check-1
-->

### Verify recovery eligibility and authority

`Local-Check-1` · Covers `Local-Chg-1` · Inspect the requested recovery scope, original transfer rule and continuing locality under `DD-S-1-R-2#Local-Req-1`. Retain the independent loss evidence, scoped decision, denied cases and local access observations. Pass only if the exceptional path requires both proof of the triggering condition and specific authority, with no dependency on shared infrastructure.

<!-- dreamdata:end
code: Local-Check-1
-->

<!-- dreamdata:begin
code: Local-Check-2
-->

### Distinguish a valid copy from a valid successor

`Local-Check-2` · Covers `Local-Chg-2` · Compare a demonstrably current source with a stale copy that would pass isolated content checks. Retain predecessor evidence, outstanding decisions, independent exclusion observations and failed write results. Pass only if freshness and effective exclusion are separately proven and neither a credential nor the optional destination alone can authorize continuation.

<!-- dreamdata:end
code: Local-Check-2
-->

<!-- dreamdata:begin
code: Local-Check-3
-->

### Replay a lost decision and a former writer’s return

`Local-Check-3` · Covers `Local-Chg-3` · Inspect the custody decision and both histories before and after interruption, refusal and return. Retain source comparisons, the offline decision record and results from every attempted writer. Pass only if return before commitment precludes the exceptional path, a valid recovery permits continuation, and neither replay nor a returning copy can establish a competing writer.

<!-- dreamdata:end
code: Local-Check-3
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:end
code: DOC
-->
