<!-- dreamdata:archive
format: dreamdata
schema: "1.0.0"
archive: DD-G-0-R-1
meanings:
  Project: DreamData
  TopClass: Governance document
  TopClassVersion: 0
  SecondClass: Revision
  SecondClassVersion: 1
title: "DreamData project-wide governance framework"
purpose: "Define who may make DreamData project decisions, what evidence supports them and how project rules take effect or change."
owner: "Albus Xiao"
created_at: "2026-12-26T23:07:03Z"
related_files:
  - relation: follows
    archive: DD-H-0-R-1
  - relation: follows
    archive: DD-H-1-R-1
  - relation: references
    archive: "DD-H-1-R-1#HYP-T-6"
-->

<!-- dreamdata:status:begin
-->

<!-- dreamdata:approval:begin
-->

<!-- dreamdata:status
sequence: 1
state: unreviewed
changed_at: "2026-12-26T23:07:03Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: null
ground: "The initial framework has been generated. No approval review has been requested for this revision."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: pending
changed_at: "2026-12-27T18:12:06.660Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The draft is ready for and under reviewing of the human owner."
related_files: null
-->

<!-- dreamdata:status
sequence: 3
state: approved
changed_at: "2026-12-27T20:24:49.404Z"
actor:
  type: human
  id: "DD:albus.xiao"
  name: "Albus Xiao"
  session_id: null
ground: "The document is approved under the specific condition which may change in the future. Therefore, the document is NOT closed and remaining active."
related_files: null
-->

<!-- dreamdata:approval:end
-->

<!-- dreamdata:progress:begin
-->

<!-- dreamdata:status
sequence: 1
state: drafted
changed_at: "2026-12-26T23:07:03Z"
actor:
  type: agent
  id: "DD:Codex:governance"
  name: Codex
  session_id: null
ground: "The draft is ready for governance review. Review and issuance remain outstanding."
related_files: null
-->

<!-- dreamdata:status
sequence: 2
state: active
changed_at: "2026-12-27T19:16:19.629Z"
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
  AUT: "Project authority and delegation"
  GOV: "Scope and precedence of project rules"
  ARC: "Project records and their histories"
  LOC: "Custody of local material"
  WRK: "Authorization of project work"
  REV: "Review findings and adoption"
  VER: "Verification claims"
  HYP: "Stewardship of released Hypotheses"
  REL: "Product release decisions"
  CHG: "Succession of the framework"
entries:
  Auth: {meaning: Authority, role: authority}
  Rule: {meaning: Rule, role: rule}
  Check: {meaning: Compliance, role: compliance}
nodes:
  - {code: DOC, type: document, parent: null, title: "DreamData project-wide governance framework"}
  - {code: SEC-1, type: section, parent: DOC, role: mandate, title: "Mandate"}
  - {code: AUT-Auth-1, type: entry, parent: SEC-1, context: AUT, entry: Auth, number: 1, title: "Project owner"}
  - {code: AUT-Auth-2, type: entry, parent: SEC-1, context: AUT, entry: Auth, number: 2, title: "Assigned participants"}
  - {code: SEC-2, type: section, parent: DOC, role: rule_group, title: "Authority and project policies"}
  - {code: AUT-Rule-1, type: entry, parent: SEC-2, context: AUT, entry: Rule, number: 1, title: "Delegate a decision"}
  - {code: GOV-Rule-1, type: entry, parent: SEC-2, context: GOV, entry: Rule, number: 1, title: "Issue a narrower policy"}
  - {code: GOV-Rule-2, type: entry, parent: SEC-2, context: GOV, entry: Rule, number: 2, title: "Resolve disputed authority"}
  - {code: SEC-3, type: section, parent: DOC, role: rule_group, title: "Project records"}
  - {code: ARC-Rule-1, type: entry, parent: SEC-3, context: ARC, entry: Rule, number: 1, title: "Establish a binding baseline"}
  - {code: ARC-Rule-2, type: entry, parent: SEC-3, context: ARC, entry: Rule, number: 2, title: "Preserve the decision history"}
  - {code: ARC-Rule-3, type: entry, parent: SEC-3, context: ARC, entry: Rule, number: 3, title: "Reconcile a disputed view"}
  - {code: LOC-Rule-1, type: entry, parent: SEC-3, context: LOC, entry: Rule, number: 1, title: "Keep shared records independent"}
  - {code: SEC-4, type: section, parent: DOC, role: rule_group, title: "Development and review"}
  - {code: WRK-Rule-1, type: entry, parent: SEC-4, context: WRK, entry: Rule, number: 1, title: "Act within the assignment"}
  - {code: REV-Rule-1, type: entry, parent: SEC-4, context: REV, entry: Rule, number: 1, title: "Account for each finding"}
  - {code: VER-Rule-1, type: entry, parent: SEC-4, context: VER, entry: Rule, number: 1, title: "Support a verification claim"}
  - {code: SEC-5, type: section, parent: DOC, role: rule_group, title: "Releases and framework succession"}
  - {code: HYP-Rule-1, type: entry, parent: SEC-5, context: HYP, entry: Rule, number: 1, title: "Handle a Hypothesis finding"}
  - {code: REL-Rule-1, type: entry, parent: SEC-5, context: REL, entry: Rule, number: 1, title: "Authorize a release"}
  - {code: CHG-Rule-1, type: entry, parent: SEC-5, context: CHG, entry: Rule, number: 1, title: "Replace the framework"}
  - {code: SEC-6, type: section, parent: DOC, role: compliance, title: "Compliance"}
  - {code: AUT-Check-1, type: entry, parent: SEC-6, context: AUT, entry: Check, number: 1, title: "Verify the grant"}
  - {code: GOV-Check-1, type: entry, parent: SEC-6, context: GOV, entry: Check, number: 1, title: "Check policy jurisdiction"}
  - {code: GOV-Check-2, type: entry, parent: SEC-6, context: GOV, entry: Check, number: 2, title: "Check the resolution"}
  - {code: ARC-Check-1, type: entry, parent: SEC-6, context: ARC, entry: Check, number: 1, title: "Reconstruct the baseline"}
  - {code: ARC-Check-2, type: entry, parent: SEC-6, context: ARC, entry: Check, number: 2, title: "Compare saved versions"}
  - {code: ARC-Check-3, type: entry, parent: SEC-6, context: ARC, entry: Check, number: 3, title: "Compare the source and view"}
  - {code: LOC-Check-1, type: entry, parent: SEC-6, context: LOC, entry: Check, number: 1, title: "Test independence"}
  - {code: WRK-Check-1, type: entry, parent: SEC-6, context: WRK, entry: Check, number: 1, title: "Check the operation"}
  - {code: REV-Check-1, type: entry, parent: SEC-6, context: REV, entry: Check, number: 1, title: "Trace the outcome"}
  - {code: VER-Check-1, type: entry, parent: SEC-6, context: VER, entry: Check, number: 1, title: "Reproduce the verdict"}
  - {code: HYP-Check-1, type: entry, parent: SEC-6, context: HYP, entry: Check, number: 1, title: "Verify the release boundary"}
  - {code: REL-Check-1, type: entry, parent: SEC-6, context: REL, entry: Check, number: 1, title: "Verify release eligibility"}
  - {code: CHG-Check-1, type: entry, parent: SEC-6, context: CHG, entry: Check, number: 1, title: "Verify succession"}
  - {code: SEC-7, type: section, parent: DOC, role: change_control, title: "Exceptions and change"}
-->

<!-- dreamdata:begin
code: DOC
-->

# DreamData project-wide governance framework

Every binding DreamData decision has an accountable actor, a defined scope and evidence that another reviewer can inspect.

<!-- dreamdata:begin
code: SEC-1
-->

## Mandate

The issuing authority is Albus Xiao, owner of DreamData (`DD`). This framework governs project decisions by maintainers, contributors, reviewers, agents and automated services across documentation, development, verification, operations and releases. Other projects decide their own governance.

`DD-H-0-R-1` governs universal structure, identity and preservation. `DD-H-1-R-1` governs profiles, relationships, lifecycle decisions and content checks. Both apply in full within their respective scopes. This framework assigns project responsibilities under those authorities.

`DD-G-0` is the project-wide governance family. Its rules govern narrower policies, work assignments and prompts. This revision takes effect when the owner explicitly approves this exact text in its Approval history. It applies prospectively while that approval stands and until a replacement takes effect under `CHG-Rule-1`. Revocation ends reliance without reinstating a predecessor.

For `0.1.0-alpha`, both Hypotheses record Approval `approved`. Progress is `finished` for `DD-H-0-R-1` and `active` for `DD-H-1-R-1`. The experimental decision described in `DD-H-1-R-1#HYP-T-6` leaves detailed verification open. It establishes no qualification for `1.0.0`.

<!-- dreamdata:begin
code: AUT-Auth-1
-->

### Project owner

`AUT-Auth-1` · Albus Xiao, by project ownership · The owner alone approves or revokes project governance, resolves disputes over authority and authorizes product releases. The owner MAY delegate other decisions within the limits of both Hypotheses. Project ownership grants no user rights to create or change a Hypothesis.

<!-- dreamdata:end
code: AUT-Auth-1
-->

<!-- dreamdata:begin
code: AUT-Auth-2
-->

### Assigned participants

`AUT-Auth-2` · Contributors, reviewers, agents and services acting under a recorded assignment from the owner · Each MAY perform the assigned work and report its outcome. A decision requires an express grant covering that decision. Access, authorship and tool capability confer no further authority.

<!-- dreamdata:end
code: AUT-Auth-2
-->

<!-- dreamdata:end
code: SEC-1
-->

<!-- dreamdata:begin
code: SEC-2
-->

## Authority and project policies

<!-- dreamdata:begin
code: AUT-Rule-1
-->

### Delegate a decision

`AUT-Rule-1` · `AUT-Auth-1` · Before delegating a project decision · The owner MUST record the delegate, permitted decisions, affected subjects, limits and expiry or ending condition. The grant MUST exclude reserved powers and onward delegation. Withdrawal ends future use of the grant.

<!-- dreamdata:end
code: AUT-Rule-1
-->

<!-- dreamdata:begin
code: GOV-Rule-1
-->

### Issue a narrower policy

`GOV-Rule-1` · `AUT-Auth-1` · When a subject needs continuing rules of its own · The owner MUST use a separate nonzero `G` family, define its jurisdiction and effective conditions, and require `follows` links to the exact framework revision and other governing authorities. A policy MAY add controls within its scope. It MUST preserve every applicable superior obligation.

<!-- dreamdata:end
code: GOV-Rule-1
-->

<!-- dreamdata:begin
code: GOV-Rule-2
-->

### Resolve disputed authority

`GOV-Rule-2` · `AUT-Auth-1`, `AUT-Auth-2` · When instructions conflict or authority is uncertain · The responsible participant MUST withhold the affected action and refer the exact conflict to the owner. Resumption requires the owner's recorded resolution consistent with both Hypotheses and effective project governance. Independent work within an undisputed grant MAY continue.

<!-- dreamdata:end
code: GOV-Rule-2
-->

<!-- dreamdata:end
code: SEC-2
-->

<!-- dreamdata:begin
code: SEC-3
-->

## Project records

<!-- dreamdata:begin
code: ARC-Rule-1
-->

### Establish a binding baseline

`ARC-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · Before treating a project document as binding · The decision maker MUST identify the exact revision and applicable entries, check universal rules before applying the selected profile, and confirm current approval, jurisdiction and effective conditions. Drafts MAY inform exploration. A later number alone cannot displace a baseline.

<!-- dreamdata:end
code: ARC-Rule-1
-->

<!-- dreamdata:begin
code: ARC-Rule-2
-->

### Preserve the decision history

`ARC-Rule-2` · `AUT-Auth-1`, `AUT-Auth-2` · When updating an eligible non-H record · The writer MUST preserve the original and use a fresh identity with new histories for changed content, including draft corrections. The only permitted in-place update is one genuine, authorized direct transition at one history tail in a serialized operation. Approval and Progress remain independent.

<!-- dreamdata:end
code: ARC-Rule-2
-->

<!-- dreamdata:begin
code: ARC-Rule-3
-->

### Reconcile a disputed view

`ARC-Rule-3` · `AUT-Auth-1`, `AUT-Auth-2` · When an index, rendered view or export disagrees with the archived source · The maintainer MUST verify the original annotated Markdown for the exact version and history snapshot before relying on the disputed value. A derived view MUST NOT replace source data or supply a missing identity.

<!-- dreamdata:end
code: ARC-Rule-3
-->

<!-- dreamdata:begin
code: LOC-Rule-1
-->

### Keep shared records independent

`LOC-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · Before sharing material from local work · The contributor MUST keep Local Only files and companions out of commits, publication and automatic transfer. A user-directed environment handoff preserves locality. Promotion MUST preserve the local source and create a self-contained eligible non-L, non-H recipient without direct or indirect local references.

<!-- dreamdata:end
code: LOC-Rule-1
-->

<!-- dreamdata:end
code: SEC-3
-->

<!-- dreamdata:begin
code: SEC-4
-->

## Development and review

<!-- dreamdata:begin
code: WRK-Rule-1
-->

### Act within the assignment

`WRK-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · Before changing shared project state · The operator MUST establish permission for the action, target and intended effects. For persistent changes, interruptions or irreversible effects, the operator MUST identify when to stop and how to restore or mitigate the result. A document approval, prompt or successful check alone grants no operational permission.

<!-- dreamdata:end
code: WRK-Rule-1
-->

<!-- dreamdata:begin
code: REV-Rule-1
-->

### Account for each finding

`REV-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · When deciding how to address a finding · The responsible maintainer MUST connect the exact finding to its decision, grounds and remaining work. For an adopted amendment, the maintainer MUST compare the authorized change with the new receiving text and trace `incorporates` to the exact amendment material. Partial adoption requires change-level targets. Unresolved differences remain visible.

<!-- dreamdata:end
code: REV-Rule-1
-->

<!-- dreamdata:begin
code: VER-Rule-1
-->

### Support a verification claim

`VER-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · When reporting product behavior · The verifier MUST identify the tested version, environment, criterion, method, observation and supporting evidence. Only performed checks qualify for `verifies`. The report MUST distinguish failures, inconclusive observations and untested targets. A change of target or conditions requires a fresh basis for reliance.

<!-- dreamdata:end
code: VER-Rule-1
-->

<!-- dreamdata:end
code: SEC-4
-->

<!-- dreamdata:begin
code: SEC-5
-->

## Releases and framework succession

<!-- dreamdata:begin
code: HYP-Rule-1
-->

### Handle a Hypothesis finding

`HYP-Rule-1` · `AUT-Auth-1`, `AUT-Auth-2` · When a defect is suspected in a released Hypothesis · The maintainer MUST record the exact target, concern and impact in an eligible non-H record for release consideration. Users MUST NOT create H files or companions, change released bytes or append to either history. Only a new DreamData release MAY supply a changed Hypothesis under a fresh identity.

<!-- dreamdata:end
code: HYP-Rule-1
-->

<!-- dreamdata:begin
code: REL-Rule-1
-->

### Authorize a release

`REL-Rule-1` · `AUT-Auth-1` · Before publishing a DreamData release · The owner MUST separately authorize the exact version, contents, intended use and qualification criteria. The decision MUST identify supporting results, unresolved risks and exclusions. Experimental reliance stays within its recorded limits. Stable release requires an explicit qualification decision supported by evidence for every mandatory criterion.

<!-- dreamdata:end
code: REL-Rule-1
-->

<!-- dreamdata:begin
code: CHG-Rule-1
-->

### Replace the framework

`CHG-Rule-1` · `AUT-Auth-1` · When changing the project-wide rules · The owner MUST issue a fresh revision of this family, link the actual predecessor with `supersedes`, and state the effect on existing policies, grants and open work. Replacement takes effect only upon valid owner approval of the successor and satisfaction of its effective conditions. Historical decisions retain their original governing context.

<!-- dreamdata:end
code: CHG-Rule-1
-->

<!-- dreamdata:end
code: SEC-5
-->

<!-- dreamdata:begin
code: SEC-6
-->

## Compliance

The reviewer is the owner or an assessor assigned under `AUT-Auth-2`. The owner performs checks expressly reserved below. Assessment does not transfer decision authority.

For each applicable check, the assessor records the exact subject, rule, observed facts, expected condition, evidence and outcome outside the immutable input. Existing records suffice when they establish these facts.

A demonstrated violation fails the check. Unavailable evidence leaves it unresolved. Neither result supports a positive claim. An inapplicable check requires a stated reason. A failed or unresolved check holds only the decision that depends on it.

<!-- dreamdata:begin
code: AUT-Check-1
-->

### Verify the grant

`AUT-Check-1` · Checks `AUT-Rule-1` · The owner compares the grant and any withdrawal with the actor, action, subject and decision time. Pass only if a direct, unexpired grant covered the entire decision, barred further delegation and excluded reserved powers.

<!-- dreamdata:end
code: AUT-Check-1
-->

<!-- dreamdata:begin
code: GOV-Check-1
-->

### Check policy jurisdiction

`GOV-Check-1` · Checks `GOV-Rule-1` · The owner compares the proposed policy, its governing links and its controls with the applicable authorities. Pass only if its family, jurisdiction and effective conditions are explicit, the links resolve and every added control is compatible.

<!-- dreamdata:end
code: GOV-Check-1
-->

<!-- dreamdata:begin
code: GOV-Check-2
-->

### Check the resolution

`GOV-Check-2` · Checks `GOV-Rule-2` · The reviewer compares the disputed instructions, owner decision and action record. Pass only if the participant referred the conflict and withheld action until a valid resolution and any required revision took effect. A later instruction alone cannot settle a conflict.

<!-- dreamdata:end
code: GOV-Check-2
-->

<!-- dreamdata:begin
code: ARC-Check-1
-->

### Reconstruct the baseline

`ARC-Check-1` · Checks `ARC-Rule-1` · The reviewer inspects the cited source, validation results, Approval history and effective conditions at the time of use. Pass only if the selected entries resolve and the approved revision governed that decision.

<!-- dreamdata:end
code: ARC-Check-1
-->

<!-- dreamdata:begin
code: ARC-Check-2
-->

### Compare saved versions

`ARC-Check-2` · Checks `ARC-Rule-2` · The reviewer compares the prior bytes, candidate source, write record, actor and grounds. Pass a successor only with valid lineage, fresh histories and preserved originals. Pass an append only if the write was serialized, the transition was authorized and removing the single valid event restores the prior bytes exactly. A rejected write passes the preservation check only if it changed nothing.

<!-- dreamdata:end
code: ARC-Check-2
-->

<!-- dreamdata:begin
code: ARC-Check-3
-->

### Compare the source and view

`ARC-Check-3` · Checks `ARC-Rule-3` · The reviewer inspects the source snapshot, derived value and reconciliation record. Pass only if the value used is reproducible from the validated source or reliance remains suspended while the discrepancy is open.

<!-- dreamdata:end
code: ARC-Check-3
-->

<!-- dreamdata:begin
code: LOC-Check-1
-->

### Test independence

`LOC-Check-1` · Checks `LOC-Rule-1` · The reviewer examines the transfer instruction and contents for a handoff, or the proposed shared material and its dependencies for publication. Pass only for an authorized local handoff or a distribution free of local files and local dependencies. For promotion, also confirm source preservation and independent use of the recipient.

<!-- dreamdata:end
code: LOC-Check-1
-->

<!-- dreamdata:begin
code: WRK-Check-1
-->

### Check the operation

`WRK-Check-1` · Checks `WRK-Rule-1` · The reviewer compares the assignment, target, planned effects, applicable recovery provisions and any execution record. Pass only if permission preceded action, actual effects stayed within scope and required recovery measures were defined before execution.

<!-- dreamdata:end
code: WRK-Check-1
-->

<!-- dreamdata:begin
code: REV-Check-1
-->

### Trace the outcome

`REV-Check-1` · Checks `REV-Rule-1` · The reviewer inspects the finding, response and decision, plus any amendment and receiving revision. Pass only if each disposition has support, adopted text matches the authorized scope and omissions or divergences remain separately recorded. Approval of a proposal alone proves no adoption.

<!-- dreamdata:end
code: REV-Check-1
-->

<!-- dreamdata:begin
code: VER-Check-1
-->

### Reproduce the verdict

`VER-Check-1` · Checks `VER-Rule-1` · The reviewer compares the criteria fixed before execution with the run record, evidence and coverage. Pass only if each verdict follows from observed results and every untested target remains a gap. A faithful report of failed behavior can pass this check.

<!-- dreamdata:end
code: VER-Check-1
-->

<!-- dreamdata:begin
code: HYP-Check-1
-->

### Verify the release boundary

`HYP-Check-1` · Checks `HYP-Rule-1` · The owner compares the finding record and released source with the preserved release copy. Pass only if the exact target resolves, the original is unchanged, no H companion exists and any changed Hypothesis has a fresh identity supplied by a new release.

<!-- dreamdata:end
code: HYP-Check-1
-->

<!-- dreamdata:begin
code: REL-Check-1
-->

### Verify release eligibility

`REL-Check-1` · Checks `REL-Rule-1` · The owner compares the release contents and proposed claims with the decision, qualification evidence and outstanding findings. Pass only if the contents match, every mandatory criterion for the stated use is met and the claims remain within the authorized scope.

<!-- dreamdata:end
code: REL-Check-1
-->

<!-- dreamdata:begin
code: CHG-Check-1
-->

### Verify succession

`CHG-Check-1` · Checks `CHG-Rule-1` · The owner compares both revisions, their histories, the replacement link and transition provisions. Pass only if the predecessor is preserved, the transition covers affected work and the date of any transfer of authority follows from the recorded approval and effective conditions.

<!-- dreamdata:end
code: CHG-Check-1
-->

<!-- dreamdata:end
code: SEC-6
-->

<!-- dreamdata:begin
code: SEC-7
-->

## Exceptions and change

This framework permits no waiver of its rules. A narrower policy can authorize exceptions only to its own additional controls, within its mandate and under its recorded exception procedure. No project decision can relax either Hypothesis.

The owner retains revision authority under `AUT-Auth-1` and `CHG-Rule-1`. Independent assessments use the `C` series with `reviews`. Proposed amendments use the `A` series with `proposes`. Both target an exact eligible version in this family. Only a receiving `R` revision can put changed rules into effect.

Before approval, the owner verifies jurisdiction, consistency with higher authority, enforceability and delegation limits. Issuance consists of explicit owner approval of the exact revision. Progress MAY reach `finished` only after the effective conditions, authorities, checks and change route have been verified and the review and issuance work is complete. Ongoing compliance is a separate undertaking.

<!-- dreamdata:end
code: SEC-7
-->

<!-- dreamdata:end
code: DOC
-->