# Delivery coordination

Read this only when substantial development shares integration or release resources across tasks, or when an existing delivery workflow needs continuation or recovery. It is not an entry checklist for routine debugging.

## Shared integration and release resources

Use [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) for independent features. Start each short branch in its own Codex worktree at a verified target commit. Create a branch before pushing a detached HEAD. Separate trees may edit the same path. Keep unrelated changes intact. Reserve delegation and handback rules for subtasks within one outcome.

Keep the original PR. Use the repository queue when available. Otherwise verify the current base, reviewed head and combined behavior before merging. If the base moves, refresh invalidated evidence. Check both changes even after a clean merge. Read back the merge and exercise affected paths. Link the issue without closing it while installation or actual acceptance remains open.

Isolate outputs and caches. Use existing tool locks only for conflicting writes to the same mutable target through the necessary readback. While one device installs, other builds proceed. Preserve unsaved input, pauses and pending operations. Release unused resources while waiting.

Each change owner delivers their feature. Batch compatible changes when useful. Check actual inclusion on the latest merged source before a version-only bump. Verify each platform's digest against its artifact and use the same source commit for a batch. Reject downgrades and conflicting origins. Reconcile uploads by app, version, build and original operation ID. Reuse a matching receipt. Never replay an unknown result. Keep signing, installation, distribution and actual use distinct in each original issue.

## Existing continuation and recovery mechanisms

An agent turn cannot continue itself after it ends. A status note, active Goal, queued job, or skill instruction alone cannot wake an agent or close an issue. Use an actual supported continuation mechanism when the authorized workflow requires one, and verify that it ran. If none exists, report the exact pending gate and owner without promising automatic recovery. Ordinary software work does not authorize a new recurring automation.

When a project already provides a delivery graph, register the next executable operations using its source identity, owner, authorization, candidate, dependencies, resources, and evidence. Use its supported events and attempt receipts rather than adding a polling loop per task. Cross-task messages carry consumable artifacts, actual handovers, new blockers, unknown effects, or necessary corrections. An acknowledgement, final receipt, no-reply message, or unchanged status does not request another execution round. A stable artifact may be consumed once its authorization and dependencies permit, without waiting for the producer's whole task to close. Queued, acknowledged, and completed are different states.

Treat routine executor recovery as engineering work within existing authority. Diagnose the pending operation and supported executor; verify useful progress after recovery. Preserve explicit pauses, budget controls, authentication and approval boundaries. A stale label or timeout does not authorize duplicate work or takeover of an uncertain writer. Read back uncertain side effects before retrying.

Follow the maintained [harness boundary](https://github.com/felixlark/generative-software-engineering/blob/main/docs/HARNESS.md) when changing the delivery infrastructure itself. Do not construct a new harness to repair a localized product defect.

## Coordination stalls

For mutual waits, repeated unchanged status checks, or ready increments stuck behind one release, use [Resolve coordination stalls](https://github.com/felixlark/generative-software-engineering/blob/main/docs/COLLABORATION.md#resolve-coordination-stalls). That section owns the dependency diagnosis, frozen-batch sequencing and distinction between message delivery, writer handover and outcome acceptance.
