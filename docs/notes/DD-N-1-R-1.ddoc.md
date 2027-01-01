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
title: "Recovery decisions for 0.1.0-alpha"
purpose: "Record Albus Xiao's decisions on which store may publish a restored project, which journals recovery covers and which coordination option remains open."
owner: "Albus Xiao"
created_at: "2027-01-01T01:56:48Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-0-A-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: follows
    archive: DD-G-0-R-1
  - relation: follows
    archive: DD-G-1-R-2
  - relation: cites
    archive: "DD-S-1-R-3#Recovery-Req-2"
  - relation: cites
    archive: "DD-S-1-R-3#Recovery-Req-4"
  - relation: cites
    archive: "DD-S-1-R-3#Recovery-Req-5"
  - relation: cites
    archive: "DD-S-1-R-3#Recovery-Req-7"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2027-01-01T01:56:48Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cef5-f39e-7391-8d59-d981162edf02"
ground: "The owner chose recovery options. No one had requested formal approval review of this note when Codex drafted it."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2027-01-01T02:21:57Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cef5-f39e-7391-8d59-d981162edf02"
ground: "At Albus Xiao’s direction, Codex submits DD-N-1-R-1 from commit af4259fbee687c1545ab245f1956255600128e09 for his approval review. The review covers the accuracy and attribution of the H05 and H06 decisions, the limits of recovery in 0.1.0-alpha and the status of distributed authority coordination as a future option."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2027-01-01T05:34:17.705Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved for `0.1.0-alpha` development and future reference."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2027-01-01T01:56:48Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cef5-f39e-7391-8d59-d981162edf02"
ground: "Codex drafted the decision record for the owner."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2027-01-01T05:39:36.271Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is under development."
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  Recovery: "Authority and operational evidence for restoring the Core"
entries:
  Decision: {meaning: "Owner choice for alpha development", role: decision}
  Option: {meaning: "Possibility retained for future consideration", role: possibility}
nodes:
  - {code: DOC, type: document, parent: null, title: "Recovery decisions for 0.1.0-alpha"}
  - {code: SEC-1, type: section, parent: DOC, role: topic, title: "Recovery authority and coverage"}
  - {code: Recovery-Decision-1, type: entry, parent: SEC-1, context: Recovery, entry: Decision, number: 1, title: "H05 · Independent recovery authority journal"}
  - {code: Recovery-Decision-2, type: entry, parent: SEC-1, context: Recovery, entry: Decision, number: 2, title: "H06 · Coverage of necessary operational journals"}
  - {code: Recovery-Option-1, type: entry, parent: SEC-1, context: Recovery, entry: Option, number: 1, title: "H05 · Distributed authority coordination"}
-->

<!-- dreamdata:begin
code: DOC
-->

# Recovery decisions for 0.1.0-alpha

On 2027-01-01 UTC, DreamData owner Albus Xiao selected two recovery options for `0.1.0-alpha` and kept a third open for a future release. These decisions do not approve the implementation plan.

**Source.** Task `01a2ce0f-d7dc-7892-a53f-5c070da15274` records the decisions. H05 and H06 identify findings from the audit of the unregistered working copy of `DD-I-1-R-3.ddoc.md`. Its SHA-256 was `f63b525f2688147785cbc00588e00f9fb9bec8e6ca8cd87897faa6fef0d90549`. The file was untracked in a workspace based on commit `13645990567eb800ba94dc0b2e57b14f80db9355` on `main`.

Each entry opens with the owner's decision. Codex summarizes the audit findings and interprets the design implications below. Implementation and verification remain outstanding.

<!-- dreamdata:begin
code: SEC-1
-->

## Recovery authority and coverage

<!-- dreamdata:begin
code: Recovery-Decision-1
-->

### H05 · Independent recovery authority journal

`Recovery-Decision-1` · Albus Xiao accepted Option A, “Independent recovery authority journal”, for `0.1.0-alpha` development.

**Audit finding.** In `SEC-24`, `Publication-Work-12` relies on a control store to publish a restored project. If that store is lost, what gives a replacement the exclusive right to publish?

**Choosing a replacement.** After primary storage loss, the Core would authenticate the recovery point using independent evidence that survived outside the selected backup. It would verify recovery authority, confirm that the evidence is current and exclude the former writer and all competing writers. Only then would the Core designate exactly one isolated replacement control store for the project by durably recording its identity in a native recovery-only journal. The journal would remain under trusted, exclusive custody independent of primary storage. Restoring an older backup could never override that choice.

**Publishing once.** Only the designated store's transaction would publish the reconciled state, exactly once. The Core would keep other writers excluded through commit and revalidate recovery authority, project identity, source integrity and the full sequence of decisions through the latest acceptance (`DD-S-1-R-3#Recovery-Req-7`).

**Retrying.** On retry, the Core would look up the same operation ID and honor the recorded designation. If the transaction committed, the Core would return the recorded outcome without repeating the effect. Resuming an interrupted transaction would require proof that it did not commit and fresh authorization and integrity checks. Uncertainty would block both a new designation and publication (`DD-S-1-R-3#Recovery-Req-2`).

**Remaining work.** The plan still needs a protocol for recording and recovering the designation. Tests for competing writers and interruptions before and after commit remain outstanding.

<!-- dreamdata:end
code: Recovery-Decision-1
-->

<!-- dreamdata:begin
code: Recovery-Decision-2
-->

### H06 · Coverage of necessary operational journals

`Recovery-Decision-2` · Albus Xiao accepted Option A, “Include all necessary operational journals in recovery coverage”, for `0.1.0-alpha` development.

**Audit finding.** `SEC-27` describes where to find operation outcomes. `Persistence-Work-40` in `SEC-36` calls for proof of later effects even when the latest accepted project decision is unchanged. For example, an operator could disable a recovery destination after a backup. Restoring the snapshot alone would miss that change. H06 asked which records must survive to prove what happened.

**What a recovery point covers.** For each scope claimed as recoverable, the Core would preserve the necessary journals and outcomes for administrative changes, registration and source custody, recovery operations and separately authorized reviewer activity. This includes actions and restrictions recorded in the source custody journal before a publication intent exists in project control.

For each store, the Core would record the last included journal position. These cutoffs would form a consistent record of one pinned snapshot and its decision. Each source and partition would require its own valid grant throughout capture and verification. The Core could claim coverage only after independent readback and successful reconstruction. A missing or inaccessible required record would rule out that claim. Shared backups would exclude Local Only material, and manifests would exclude credentials (`DD-S-1-R-3#Recovery-Req-5`).

**Reconciliation before publication.** For each store, the Core would require independent proof that the final journal position is current. It would reconcile every change and pending operation from the recorded cutoff through that position. If it could not prove freshness, completeness or continuity, it would withhold recovery and publication for the affected scope while allowing only independently verified, authorized reads. Restrictions would remain in force. Restoration alone could never reactivate credentials, permissions or endpoints (`DD-S-1-R-3#Recovery-Req-2`, `DD-S-1-R-3#Recovery-Req-7`).

**Limits.** A physically independent recovery destination would remain disabled until explicitly configured. Ordinary operations and mandatory interruption recovery would still work without it (`DD-S-1-R-3#Recovery-Req-4`). The decision makes no commitment to continuous replication.

**Remaining work.** The plan still needs to identify each required journal, its access grant and its cutoff. Tests have yet to show that recovery preserves later configuration changes and restrictions imposed during interrupted source custody.

<!-- dreamdata:end
code: Recovery-Decision-2
-->

<!-- dreamdata:begin
code: Recovery-Option-1
-->

### H05 · Distributed authority coordination

`Recovery-Option-1` · Albus Xiao retained Option C, “Distributed authority coordination”, as a possible future feature.

**Future scope.** A later design could let several participants coordinate which replacement store may publish. `0.1.0-alpha` would use no standing distributed coordination service. Whether to add one remains open.

<!-- dreamdata:end
code: Recovery-Option-1
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:end
code: DOC
-->
