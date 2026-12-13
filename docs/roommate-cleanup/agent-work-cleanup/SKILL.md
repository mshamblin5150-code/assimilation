---
name: agent-work-cleanup
description: Review disposable outputs owned by the current task after a verified push, after validation without a push, or at closeout. Apply only explicitly authorized cleanup.
---

# Agent work cleanup

This is the portable teaching version of Home's cleanup skill. Use the target project's own rules and an authorized cleanup tool on the host that owns the staging. Reading this file grants no authority, installs no tool, and does not make the example paths runnable. For a worked example, read [Making the Roommate Do His Own Fucking Dishes](../README.md). Without an authorized runner, use the synthetic examples as a read-only exercise.

1. **Identify owned outputs.** Use the producing task's output records, checkpoints, and ownership rules. Review its builds, packages, caches, test outputs, source snapshots and disposable worktrees. A name or age doesn't prove ownership. If there are no owned outputs or branches, stop.
2. **Protect what must survive.** Hold active and paused work, the latest verified candidate, checkouts, unpublished changes, evidence, recovery inputs, and all project exclusions. Verify worktree registration, open files, and recoverability on the owning host. Defer anything you cannot account for. Never infer approval from a report, a closed file, or a tool setting.
3. **Report at the checkpoint.** After a push, verify the exact remote tip before reviewing staging. After validation without a push, report only. At closeout, list only eligible cleanup choices. Record eligible, retained, and deferred paths in private evidence. If the push succeeded but the receipt failed, reconcile the remote and rebuild the report; do not repeat the push merely to obtain a receipt.
4. **Apply only approved scope.** After a verified push, unattended removal requires explicit task-scoped standing approval and an opted-in host policy. Narrow a separate apply manifest to approved released files, preserve deferred paths even if their state changes, and recheck before applying. At closeout, ask for separate approval for any eligible local files, local task branch, and merged remote task branch; provide exact paths, sizes, branch tips, and the merge destination. Protect the merge destination. If nothing qualifies, record that without asking.
5. **Verify and record.** After apply, verify exactly what was removed and what survived. Record the measured free-space change, retained and deferred paths, and the receipt in the task handoff. Keep evidence outside disposable storage.
