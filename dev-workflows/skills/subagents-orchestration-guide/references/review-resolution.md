# Review Resolution

Use this protocol when a deliverable reviewer or verifier returns findings that can route correction or progression. Correct evidenced defects while preserving the requirements, exclusions, and compatibility obligations, using existing responsibilities. Accepted design decisions are the currently selected means: a correction may remove or narrow one while those boundaries remain true. Verification output used as evidence by a downstream specialist remains part of that specialist handoff.

Preserve reviewer/verifier evidence ownership so each gate converges on the governing sources; orchestrator reinterpretation would create unreviewed requirements and make approval or reconciliation non-terminal.

## Verdict Gate

Route a document-reviewer result in this order:

- a `rejected` verdict first resolves its governing-source conflict through source precedence or the parent workflow's requirement or authority gate before another review, regardless of its issue set.
- an empty actionable issue set completes the review; downstream consumers receive the reviewed artifact path and pre-existing governing evidence only.
- a non-empty actionable issue set continues to section 1.

After `rejected` precedence, issue evidence governs routing when `pass` or `needs_revision` differs from the issue set. A completed review creates no author correction or downstream semantic input.

For verifier, design-sync, code-reviewer, scope-reviewer, security-reviewer, and integration-test-reviewer results, enter section 1 only for the status or findings that their caller contract routes to correction.

Use the result producer's declared verification mode:

- **Reconciliation reviewer**: document-reviewer, code-reviewer, security-reviewer, and integration-test-reviewer accept `prior_feedback` and return `prior_feedback_reconciliation` after correction.
- **Bounded verifier**: code-verifier accepts the previous complete result, dispositions, and correction diff or paths as `prior_feedback`. Recheck the prior findings and inconsistencies directly introduced by the correction, and preserve unaffected evidence. For code-verifier with `unit_inventory`, its full current-document inventory accounting still applies. A decline-only result is complete.
- **Whole-change assessment**: Assess the scope-reviewer verdict and its findings together under section 1. Route accepted corrections under section 2. Verify each against the resulting artifact or diff and applicable checks. Report unresolved corrections as incomplete. Scope-reviewer receives no reconciliation or repeat assessment.
- **Cross-document comparison**: Run design-sync once. Assess each conflict under section 1 and send applied findings to the document owners under section 2. Return directly to the caller when each conflict is declined or corrected in every affected document. Report an unresolved correction as incomplete.

## 1. Assess Every Finding

Before assigning a disposition, inspect the relevant parts of the current deliverable, cited repository evidence, and governing sources. Confirm the reported behavior. When the finding relies on a governing source, read the passage it relies on in context and judge the behavior against what that passage commits to, under the conditions it covers. Treat a design choice as binding only to the extent that narrowing or removing it would violate a requirement, preserved contract, or repository rule.

**Product value comes first.** Judge a behavior by the benefit and burden to the people using it in the situation the request describes. Implementation convenience cannot justify imposing work on them. Take on necessary engineering work to relieve that burden. Honor an existing promise under the conditions its source covers. Do not extend it to another case by analogy. Drop work beyond the requested outcome and those promises unless the evidence already at hand explains why its distinct benefit clearly outweighs its ongoing cost. Do not seek evidence or an owner decision to justify keeping it. For the agreed experience, revisit the existing design and choose the simplest final system that delivers it in full.

Default to decline. Read the governing source on its own terms: what would users already be entitled to expect if this review had never been written? Apply a finding that demonstrates where the work falls short of the requested outcome or how the change introduces or worsens a failure to honor an existing commitment. Never use the finding itself to broaden a commitment or narrow a user's exclusion. Otherwise keep the existing behavior unless the evidence shows that the incremental user benefit clearly outweighs what future changes, tests and operations must sustain. If adoption depends on supplying a missing premise, decline. State the deciding evidence and correct an established failure at its cause.

The correction owner selects the correction from current evidence within the agreed boundary. When evidence shows the outcome cannot be achieved within existing responsibilities, leave Review Resolution and apply the parent workflow's existing design or requirement gate before changing them. When the outcome, desired-future requirements, and non-goals cannot all remain true and the user must choose which value boundary changes, apply the parent workflow's Requirement Change Detection. When correction requires authorization for an irreversible external action, apply the parent workflow's authority gate. These workflow exits are not finding dispositions; an optional expansion receives `decline`.

The orchestrator records one disposition for every actionable finding:

| Disposition | Use when |
|---|---|
| `apply` | Leaving the current deliverable unchanged would prevent the outcome, violate a binding requirement, preserved contract, or repository rule, leave required correctness or verification unsupported, or commit downstream work to added design surface whose total complexity lacks current evidence. |
| `decline` | The finding depends on a stronger commitment than its source makes; the finding is outside the agreed boundary above or the reviewer's declared artifact boundary, or reverses an exclusion. |

A confirmed exploitable gap in a relied-upon trust boundary, implementation divergence, or governing-source contradiction receives `apply` when correction preserves the value boundaries; cost alone leaves that classification unchanged. Technical design, contract, or implementation changes are correction work rather than user decisions when those boundaries remain true.

For each finding record:

- stable finding ID;
- disposition;
- governing basis and concrete evidence;
- the reason when `decline`.

The disposition controls routing. For `apply`, forward the complete reviewer finding object exactly as returned, preserving every field and value, and add only the `apply` disposition. This verbatim transfer keeps correction grounded in reviewed evidence; an orchestrator-authored paraphrase or supplement would become an unreviewed requirement. The author or executor determines the correction from the governing sources and current repository evidence.

Only findings with `apply`, and maintained `apply` findings under section 3, enter an author or executor handoff.

## 2. Revise and Reconsider

Select the existing correction owner from the accepted state each finding requires:

- use the owning document author when the implementation already satisfies the value boundaries and the technical artifact must change;
- use the executor when the implementation must change to reach the accepted state;
- when a correction removes a mechanism the Design Doc selected that the required outcome does not need, use both owners (design statement first).

For a mixed set, complete author-owned corrections first and re-evaluate executor-owned findings against the corrected governing artifact. Pass complete `apply` finding objects verbatim with their dispositions to the selected owner. Invoke a document author as a fresh update call with those findings and the original target. For a cross-document conflict, use each Design Doc whose guidance needs correction as the target for its owning author, even when the comparison started elsewhere. The artifact supplies unaffected context. When an executor is used, preserve its original `task_file` or three direct-scope fields and add the findings as `correction_findings`; correction remains inside the original execution scope.

For an applied Design Doc finding about an unverified decision-changing premise, the fresh technical-designer invocation applies its review-triggered bounded self-verification gate. The finding carries the exact premise and required evidence; the designer selects existing evidence, a smaller design valid under every unresolved outcome, or a probe when all gate conditions hold. After the update, rerun the originating code-verifier or document-reviewer.

For a reconciliation reviewer, reuse the initial reviewer inputs and add `prior_feedback` as an array of `{ id, disposition, reason?, evidence }`. For each ID, preserve the original finding claim and basis verbatim in `evidence`, alongside the correction diff or paths.

The correction assessment covers exactly every received item. The reviewer completes that scope and then:

- mark an applied item `resolved` when current evidence shows that the artifact satisfies the finding and preserves the changed boundary; otherwise mark that item `maintained`, citing current evidence;
- mark a declined finding `withdrawn` when current evidence and governing sources no longer support it; otherwise mark that item `maintained`, citing current evidence;
- emit exactly one `prior_feedback_reconciliation` entry for every received ID.

Derive the correction re-review status or verdict only from these reconciliation entries. An independent factual verifier may repeat an observed discrepancy; the orchestrator assigns its disposition from governing evidence.

For a bounded verifier, rerun after at least one correction is applied from its latest result. Pass the previous complete result, dispositions, and correction diff or paths. The returned result replaces corrected items and carries unaffected evidence forward. Match materially identical findings by their claim or conflict and cited source and target evidence rather than a regenerated positional ID. A new finding enters routing only when its evidence links it causally to the correction or code-verifier’s required full inventory accounting establishes a current omission.

## 3. Converge or Report

Resolve correction re-review entries by their recorded `prior_disposition`:

- `resolved` and `withdrawn` are complete;
- `maintained` with `prior_disposition: apply` returns the original finding and the complete reconciliation entry verbatim through the same author or executor path, followed by another correction re-review;
- `maintained` with `prior_disposition: decline` retains that decline and does not reopen the correction cycle.

For a bounded verifier, a current finding with `apply` returns through the correction path, a current finding with a retained or newly assigned `decline` is complete, and an empty actionable result is complete.

After the same `apply` finding remains material through two consecutive correction attempts, finish the correction cycle as incomplete and report the finding with its latest implementation and verification evidence. Apply the same terminal report to a required input or verification prerequisite that remains unavailable after in-scope recovery. Progress after every `apply` correction is complete and every other actionable finding has a `decline` disposition. The parent requirement and authority gates independently control their workflow stops.

Handoffs contain this exact set:

- the original review target identifier;
- initial reviewer or verifier inputs unchanged when rechecking;
- complete `apply` finding objects verbatim, with only their orchestrator dispositions added;
- the complete reconciliation entry when a maintained `apply` finding returns to its author or executor;
- declined IDs with reasons and evidence in `prior_feedback` when the next consumer accepts reviewer reconciliation;
- for a bounded verifier, the previous complete result and correction diff or paths in the same `prior_feedback` handoff.

An author handoff contains no other orchestrator-authored semantic content.

The final user report lists every declined actionable finding with its ID, governing reason, and evidence.

## Resolved Verification Evidence

After Review Resolution completes for code-verifier output, pass one `verification_evidence` object to the next document reviewer:

- start from the latest verifier result after every applied correction and rerun;
- preserve its `summary`, `inventoryCoverage`, and `limitations` unchanged;
- preserve each remaining discrepancy unchanged and add its `disposition`, plus `dispositionReason` and `dispositionEvidence` for a decline;
- include remaining discrepancies only after each carries a resolved `decline` disposition; applied corrections are represented by the latest verifier result.

The document reviewer consumes this resolved evidence but does not own verifier-disposition convergence. Update and reverse-engineer flows may pass the current verifier result as `verification_evidence` before correction resolution when that result is the evidence being reviewed.
