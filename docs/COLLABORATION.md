# Collaboration

GSE treats multi-agent organization as a runtime decision shaped by dependency, risk, and integration cost.

## When delegation helps

Delegate when work can proceed independently, specialist judgment reduces a material risk, an independent evaluator reduces self-verification bias, or parallel execution has meaningful wall-clock value.

Keep work with the root GSE when tasks are tightly coupled, share mutable state, depend on the same interactive environment, or are too small to repay handoff and integration cost. Prefer direct work or concurrent tool calls for a small fix or deterministic collection; do not split work by fixed roles, stages, or headcount. Delegation retains the original task and root outcome owner.

## Sub-agent contract

A useful handoff contains:

- result to produce;
- common baseline;
- read scope and, if applicable, exclusive write scope;
- constraints and relevant authorization boundaries;
- evidence expected from the sub-agent;
- concise return format and unresolved blockers.

The reusable form is [`../templates/handoff.md`](../templates/handoff.md).

Sub-agents return evidence and a reviewable result. They do not close the root task merely because their local scope passed. A consumer may use a stable result as soon as its authorization and dependencies permit; it need not wait for the producer's entire turn or source task to close. The root owner checks the affected consumption result.

## Concurrent writers

Treat a checkout and its Git index/branch as one mutable write scope, even when agents intend to edit different files. Each concurrent writer needs an isolated checkout/branch or an equivalent exclusive write environment with a recorded baseline and relative write scope. Overlapping scopes must be serialized, split, or explicitly integrated against the same known baseline.

Apply the project's repository policy before choosing isolation. When it requires one canonical checkout on `main` and forbids new worktrees, serialize all source and Git writes there; parallel agents may inspect, research, or review without writing to that checkout. An isolated checkout is an option for projects that permit it, not a GSE requirement or an exception to local rules.

Protect unrelated dirty changes. A failed task cleans up only resources and changes it owns.

## Integration

The root GSE integrates candidates by checking baseline compatibility, scope, diff, evidence, and conflicts. Evidence attached to an older candidate is invalidated when a later change can affect the claim it was meant to prove.

Assign one accountable operator at a time to each shared build slot, installation target, desktop, device, or release channel. Do not start a competing operation or mutate a build's inputs while that operation depends on them. Coordinate actual shared capacity rather than adding a permanent concurrency limit. Independent development builds in separate caches that share no protected inputs or release resources do not require step-by-step release or desktop permission. The exact capacity and release cadence remain product decisions.

Carry tightly dependent steps and a shared interactive session continuously to a complete business-safe point: the intended operation and necessary save/readback are complete, its effects are known, and the next operator can proceed safely. A tool step or checkpoint alone does not require a handback. With no ready waiter for the resource, continue similar authorized work only within the current [accepted scope](LIFECYCLE.md#outcome-contract) without releasing and requesting it again; repair or release ownership neither broadens that scope nor transfers a consumer's business outcome. Hand control to a ready waiter at that safe point. For repair or release work, normally hand back to the original consumer once the artifact is consumable; if an explicit, authorized temporary delegation in the accepted scope includes the consumer's backlog, follow that delegation's exit and handback conditions instead. Finishing a consumer's backlog is not otherwise part of repair or release acceptance. Release resources no longer needed while retaining outcome responsibility. Keep changes small enough to review and observe on the product's fast feedback surface.

Separate the **change owner** from the **release lane owner**. The latter can batch publication for several changes after checking candidate identity and each change's inclusion; it does not silently inherit or close their outcome contracts. A busy lane is a scheduling dependency with an owner and wake event, not automatically a blocked feature. See [continuous delivery states](LIFECYCLE.md#continuous-delivery-states).

## Messages and handover

Keep engineering facts in the project's declared source of truth, such as its original GitHub issue or PR. At a consumable version, real blocker, or acceptance point, the outcome owner updates the current scope, version, evidence, remaining work, and next action; reconcile the current checklist with new evidence while preserving history. Keep private originals in authorized storage and link only appropriate references. Routine progress, acknowledgements, completion announcements, and reminders do not normally warrant cross-chat messages. The coordinator reads relevant changes when a user discussion or an existing delivery checkpoint requires them; do not replace push traffic with frequent model-driven polling.

Before removing a notification on an active dependency, the original outcome owner identifies the consumer, stable artifact, readiness condition, next check, and an authorized continuation mechanism that has actually been verified. Verify consumption separately from posting or turn completion. If no reliable mechanism exists, retain one necessary readiness or decision handoff to the sole consumer with the original record link and the change, without requesting an acknowledgement. Honor stricter project rules; if both sides are idle without a supported continuation path, record the pending next authorized invocation rather than claiming automatic delivery. Do not create a coordinator, queue, service, or standing automation to fill that gap without its own authorization.

Use immediate concise coordination when necessary to prevent data loss, unauthorized action, a severe production outage, or replay of an uncertain effect; restore safety before backfilling the original record. Ordinary blockers belong in that record while independent authorized work continues. Avoid relaying the same result through several layers.

An acknowledgement, final receipt, no-reply message, or unchanged status does not request another execution round. Preserve explicit pauses and budget controls. Reconcile uncertain effects and confirm the old writer has stopped or is effectively isolated before admitting a replacement. In-turn progress, cross-turn wakeup, and standing automation each require their own applicable authorization and supported mechanism; see [continuation](LIFECYCLE.md#continuation-and-compaction).

## Review scope and evidence reuse

Proposal review checks the intended approach and execution readiness. Code review checks a candidate implementation. Formal-report review checks the claims and evidence presented to its audience. Runtime validation proves affected behavior. Apply each only under its own user, project, or platform requirements; one does not automatically trigger the others. Candidate-level independent code review is required by an explicit user instruction, an applicable project contract, or a specific high-risk gap. Preserve existing user-required and platform-required checks.

Reuse evidence that covers the same candidate, environment, scope, and required independence. One independent review may satisfy multiple GSE entrypoints for claims it actually checked. A change invalidates only affected conclusions. Keep uncovered claims explicit and recheck substantive changes rather than repeating valid review. Proposal review follows the GSE proposal-review route in [skill routing](../skills/generative-software-engineering/references/skill-routing.md#方案审查).

## Resolve coordination stalls

Use this when parallel work waits on another task, repeatedly checks the same state, or accumulates ready changes behind one release. Apply it within the existing outcome owner, task record, permissions and continuation mechanism; it does not create a coordinator or a new queue.

- Identify the next runnable operation and its actual prerequisite: the artifact/version/configuration or exclusive resource needed, its current owner, and the observable event that satisfies the dependency. Keep this in the original record only where a wait needs explaining. Do not make a producer's whole turn, issue closure or unrelated acceptance a prerequisite for consuming a stable result.
- Separate source ownership, the frozen release transaction, and each change's outcome acceptance. Once a complete increment is frozen, put unrelated ready changes in a subsequent safe batch instead of continually rebuilding that candidate. Keep changes that must switch together in the same batch. A newly proven repair needed to complete or recover the active transaction belongs to its current operator; do not preempt the transaction or infer permission from a timeout.
- Trace the actual wait chain when tasks wait on each other. Remove unsupported dependencies, release resources no longer used at a complete safe point, and let the existing owner execute the next authorized operation. Preserve exclusions around active build inputs and deployment transactions. A real service, provider or authentication failure needs repair or its exact external remedy; changing a status label does not resolve it. Multiple consumers need one shared publication result, not competing investigations or release operators.
- Send only information that changes the recipient's next action: a consumable artifact, an actual handover, a new blocker, an uncertain effect or a correction. Read only the change needed for the next decision, using supported events or cursors. Avoid relay chains, acknowledgements that trigger acknowledgements, and independent polling of the same release by every consumer. A posted coordination message need not wait for an acknowledgement to count as sent; this does not prove adoption, transfer an uncertain writer, or fulfill the original outcome. Confirm actual writer handover and promised consumption under their existing contracts.
- Consumers validate their own affected behavior as soon as the required version/configuration is adopted. An unavailable tool, device or optional workstream blocks only outcomes that depend on it; retain the full final acceptance obligation. Continue independent authorized work and use an existing supported continuation mechanism for real waits, without adding a standing coordination agent, fixed message cadence or permanent concurrency cap.

For example, if a service repair, a permission change and a mobile page share one frozen release, finish or safely recover that transaction first. Each change owner can then consume its exact adoption receipt and test its own entry. An independent command-line tool need not wait for that release; the permission change need not wait for the mobile task to close. A missing device remains pending for device acceptance. Preserve the existing task and evidence instead of creating a second delivery ledger.

## Measuring collaboration

Compare organizations on the same task inputs and environment. Record final quality, total model/tool cost across all participants, elapsed time, handoff count, rework, and failure modes. Do not infer efficiency from the root agent's token count alone.

The benchmark protocol is defined in [`../research/BENCHMARK_PROTOCOL.md`](../research/BENCHMARK_PROTOCOL.md).
