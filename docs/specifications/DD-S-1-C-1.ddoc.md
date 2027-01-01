<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-S-1-C-1
meanings:
  Project: DreamData
  TopClass: Specification
  TopClassVersion: 1
  SecondClass: Comments
  SecondClassVersion: 1
title: "DreamData Rust Core limit interpretation for 0.1.0-alpha"
purpose: "Record Albus Xiao’s M04 decision and assess how to verify inclusive limits and operational feasibility together."
owner: "Albus Xiao"
created_at: "2027-01-01T03:31:44Z"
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
  - relation: reviews
    archive: "DD-S-1-R-3"
  - relation: cites
    archive: "DD-S-1-R-3#Limit-Crit-1"
  - relation: cites
    archive: "DD-S-1-R-3#Limit-Req-1"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2027-01-01T03:31:44Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cf4c-a10b-7e62-be43-31910f33041e"
ground: "The owner accepted the interpretation. Review of this comments candidate has not been requested."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2027-01-01T03:41:24Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cf4c-a10b-7e62-be43-31910f33041e"
ground: "At Albus Xiao’s request, Codex submits DD-S-1-C-1 from commit 4419e8b517cae4c51fa77e0682d717b9a7586916 for his approval review. The review covers the accuracy of the M04 interpretation for 0.1.0-alpha and whether the proposed checks distinguish numerical validity from operational feasibility."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2027-01-01T05:25:00.970Z"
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
changed_at: "2027-01-01T03:31:44Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: "01a2cf4c-a10b-7e62-be43-31910f33041e"
ground: "The assessment is drafted. Operational checks remain to be run."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2027-01-01T05:30:07.385Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is under development."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: finished
changed_at: "2027-01-01T05:32:19.641Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved and effective on `DD-S-1` family. "
related_files: null
-->

<!-- dreamdata:progress:end
-->

<!-- dreamdata:status:end
-->

<!-- dreamdata:table
contexts:
  Limit: "Resource limits and operational feasibility"
entries:
  Judg: {meaning: Assessment, role: assessment}
  F: {meaning: Finding, role: finding}
nodes:
  - {code: DOC, type: document, parent: null, title: "DreamData Rust Core limit interpretation for 0.1.0-alpha"}
  - {code: SEC-1, type: section, parent: DOC, role: review_basis, title: "Review basis"}
  - {code: SEC-2, type: section, parent: DOC, role: assessment, title: "Resource limits"}
  - {code: Limit-Judg-1, type: entry, parent: SEC-2, context: Limit, entry: Judg, number: 1, title: "What a maximum of one proves"}
  - {code: Limit-F-1, type: entry, parent: SEC-2, context: Limit, entry: F, number: 1, title: "M04 — A one-byte staging budget"}
  - {code: SEC-3, type: section, parent: DOC, role: conclusion, title: "Conclusion"}
-->

<!-- dreamdata:begin
code: DOC
-->

# DreamData Rust Core limit interpretation for 0.1.0-alpha

**One byte is a valid numerical limit for staging.** Whether the service can operate safely within that limit is a separate question. Albus Xiao accepted this interpretation of M04 for 0.1.0-alpha. One is the smallest valid maximum for each counter. The full service configuration must also support mandatory safety checks, evidence preservation and recovery.

<!-- dreamdata:begin
code: SEC-1
-->

## Review basis

Codex had access to the complete annotated source of `DD-S-1-R-3` (Approval `approved`, Progress `active`) on local `main` at `23900afd70a0f4be2b283b3bfdbbbc5430f9c504`. The review covers only the two passages below. From a test designer’s perspective, Codex compared the acceptance criterion with the requirement to determine which observations distinguish correct enforcement from refusal of every request.

Codex prepared this assessment in a separate session within the same agent system. No independent human reviewer certified it. Confidence is high in the textual comparison. No service execution or runtime measurements informed the assessment.

`DD-S-1-R-3#Limit-Crit-1`

> `Limit-Crit-1` · Checks `Limit-Req-1` · For each configured maximum N above one, try usage of N − 1, N and N + 1 units. Exercise the smallest valid maximum of one separately. Mix initial registrations and pushes across projects at the service limit. Exercise concurrent requests for one project at its own limit. For time, measure from request entry and set the final check exactly at N milliseconds and then a fraction of a millisecond beyond N. Separately delay the result of a timely decision request past N. Try a missing or zero limit, excessive expansion, cancellation, exhausted storage and an interrupted worker. · Pass only if within-limit controls proceed, invalid settings never take effect, service stays closed without valid settings and no entry path exceeds either concurrency maximum. Any excess detected before dispatch, including a fractional time excess, prevents acceptance. Late outcomes are reconciled, accounting remains isolated and worker capacity is recovered without freeing required recovery data.

`DD-S-1-R-3#Limit-Req-1`

> `Limit-Req-1` · Within `SCP-Bnd-8` · When the service accepts work or processes incoming data
>
> The Core MUST enforce documented positive integer limits. Count concurrent operations per project and across the service. For each submission count incoming pack bytes, the sum of reconstructed object sizes in bytes, the number of submitted objects, the number of ref commands and peak staging bytes. Each maximum is inclusive. Reserve capacity before use. Reject a configuration containing a missing, invalid or zero limit. Block the affected service if no valid configuration remains in force. Record the effective configuration and measured use.
>
> Limit processing time in milliseconds from the start of request handling through the final check immediately before issuing the durable decision. Use a monotonic clock without rounding elapsed time down. Reject excess use detected before issuing the decision, including during staging. If a timeout occurs once the decision may have been issued, reconcile under `Receive-Req-3`. Never presume refusal from elapsed time.
>
> Isolate concurrent submissions. Release worker capacity when work stops, including on refusal, cancellation, timeout or restart. Keep recovery storage reserved and accounted for until safe to release under `Service-Req-3`. Preserve required evidence. Report the binding limit without disclosing private inputs. No limit permits reduced validation or partial acceptance.

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Resource limits

<!-- dreamdata:begin
code: Limit-Judg-1
-->

### What a maximum of one proves

`Limit-Judg-1` · `DD-S-1-R-3#Limit-Crit-1` tests inclusive limits, concurrency, timing and failure handling. It requires successful controls, so a service that rejects every request fails. To establish coverage of `DD-S-1-R-3#Limit-Req-1`, observations also need to show that the service reserves capacity before use, preserves evidence, reports the binding limit without exposing private inputs and never reduces validation or accepts a submission in part.

**Individual counters.** With the maximum set to one, test total usage of 0, 1 and 2 units in separate trials for each counter. The comparison permits 0 and 1 and rejects 2. A configured maximum of zero is invalid. For each configured maximum N above one, hold N fixed and test totals of N − 1, N and N + 1. For resources reserved in advance, verify that an attempt to reserve more than the limit fails before excess use occurs.

**Elapsed time.** For every N, including 1 ms, measure from request entry with a monotonic clock without rounding down. The final check immediately before issuing the decision permits exactly N milliseconds. Even a fraction of a millisecond over N prevents dispatch. If the decision request went out on time but the result arrives late, reconcile the outcome. Elapsed time alone cannot establish refusal.

**Whole service.** The counter checks establish the numerical boundary. Successful operations under feasible settings establish that the service can do the required work. Both forms of evidence are necessary. `Limit-F-1` applies this distinction to staging.

<!-- dreamdata:end
code: Limit-Judg-1
-->

<!-- dreamdata:begin
code: Limit-F-1
-->

### M04 — A one-byte staging budget

`Limit-F-1` · The minimum in `DD-S-1-R-3#Limit-Crit-1` can be too small for work required by `DD-S-1-R-3#Limit-Req-1`. Suppose a mandatory safety step always needs two staging bytes at once. Completing the operation within one byte would require skipping the step. The specification forbids both skipping validation and exceeding the limit. The two-byte example is hypothetical.

**Owner decision.** On 2027-01-01 UTC, Albus Xiao wrote, “M04: `Option A - Separate numerical validity from operational feasibility`. I accept your recommendation.”

An integrated profile combines service settings, build, storage layout and supported operations. Under Option A, the one-byte setting passes the numerical check. What the service rejects depends on the cause of the shortfall.

- **Infeasible profile.** If no supported way to perform a required operation fits its mandatory steps into one byte, the service rejects the profile before activation. It keeps the previous valid settings in force or blocks the affected service if none remain.
- **Oversized request.** If the profile is feasible but a particular request needs more space, the service refuses that request before exceeding the budget. One oversized request cannot establish a minimum for the profile.

**Evidence for M04.** In Codex’s assessment, reviewers SHOULD use the following checks to distinguish these outcomes. A different method is justified if it provides reproducible evidence for the same cases and safeguards.

1. **Establish the shortfall.** Record the build, layout, operations and effective limits. Trace requested bytes, reserved bytes and actual peak staging use separately. Identify the unavoidable allocation or overlap that requires more than one byte. Exclude optional buffering from the minimum. Verify that the service rejects this one-byte profile, reports the binding limit and retains valid settings or stays closed.
2. **Vary the budget.** For that build, layout and set of operations, let B be the smallest staging budget that supports all mandatory steps. Hold the workload and other settings fixed. Show why B − 1 bytes cannot suffice and verify rejection of that configuration. Demonstrate successful completion at B and B + 1 bytes. A single measured peak cannot prove minimality.
3. **Vary demand.** Hold a feasible maximum N above one fixed. Run otherwise valid requests needing N − 1 and N bytes, then attempt N + 1. Verify success within the limit and refusal before excess consumption, with no partial acceptance. Record any boundary that cannot be exercised end to end as a coverage gap. An isolated comparison cannot close that gap.
4. **Exercise the service.** Include feasible maxima of one in positive controls. Mix initial registrations and pushes across projects at the service limit. Separately exercise concurrent requests at one project’s limit. Check that neither limit can be bypassed, accounting stays separate and successful decisions are durable. Exercise the timing and failure cases quoted above. Verify worker release when work stops, including after interruption and restart. Preserve required evidence and keep recovery storage reserved and accounted for until safe to release.

<!-- dreamdata:end
code: Limit-F-1
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Conclusion

Option A resolves M04 for 0.1.0-alpha without imposing a universal staging floor, waiving a check or changing the specification. The minimum feasible budget for any particular profile and the results of the service controls remain unverified. All other specification areas are outside this review. This comment leaves the specification’s Approval and Progress unchanged.

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:end
code: DOC
-->
