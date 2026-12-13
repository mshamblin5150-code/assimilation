# Making the Roommate Do His Own Fucking Dishes

I kept finding builds, wheels, old checkout snapshots, and test output after
the agent that made them had moved on. Give the agent another terabyte and it
has another terabyte to leave behind.

I wanted the space back. The agent already knew what it made, what it pushed,
and what tomorrow's test still needed. It could clean up its own work area
while it still knew which files mattered. Any agent that writes staging to
disk can use the same rule, on any host its runner and cleanup tool support.
A build takes disk space. A running process uses RAM. This job is to reclaim
the disk space.

## Use the cleanup skill

Start with the [Agent Work Cleanup skill](agent-work-cleanup/SKILL.md). It gives the drone the checkpoint and approval rules; this lesson shows them in a worked example. The public skill does not install or authorize Home’s cleanup tools.

## The checkpoint

Say a drone is working a ticket in a second repository. It still needs its
current build for tomorrow's validation. An older, sealed package is free of
consumers. Its seal is the file hash the drone saved before release. The two
paths can have similar names and very different futures.

1. Record the older package as released after its last consumer finishes.
   Keep the current build, latest verified candidate, evidence, active and
   paused work, and recovery inputs in the protected set. Record the intended commit before pushing.
2. On the host that owns staging, route the selected push through an
   authorized Home launcher that has the cleanup checkpoint wired. The
   runner reads the task's policy and manifest. Git must succeed,
   then the hook reads the remote branch back and verifies the exact commit.
3. Write one report to the ticket's evidence directory. The report marks
   eligible files and records what was held. The push path leaves both the
   files and the branches in place.
4. If I approved unattended cleanup for this ticket and its host policy opts
   in, build a separate apply manifest from the report and approval. In the
   example, select only `old-package.bin`. Keep the current build, evidence,
   and `old-test.log` protected even if the log closes after the report.
   If a candidate groups a directory, identify the approved files from the
   task's output records and protect each deferred file inside that directory.
   Check the removal receipt and measure the space recovered. Save branch decisions
   for closeout.

If the push succeeds and writing the receipt fails, find out what the remote
actually holds before doing anything else. The unfinished checkpoint marker
keeps the runner from repeating the command at that receipt path. The report
can be rebuilt after the original operation is reconciled. A second push
proves a second push.

## Give the agent the order once

For a long-running ticket, I can give standing approval in the ticket handoff.

> On this ticket, after each verified push, review the staging you produced
> on the owning host. I approve unattended removal of this ticket's released
> build packages under its recorded staging root. Keep active and paused work,
> the latest verified candidate, evidence, and anything with an unresolved
> hold. Run the removal step when something qualifies. Tell me exactly what
> came out and how much space you recovered.

The agent records that scope and configures the owning host's policy with
`allow_apply: true` and `allow_push_cleanup: true`. Those switches implement
the standing approval. The agent still has to decide which reported paths
are inside that approval.

1. Take the [push report](receipt.example.json). It shows one eligible
   package. The old log was open. The current build and evidence are protected.
2. Prepare the [approved policy](policy.apply.example.json) and a separate
   [apply checkpoint](checkpoint.apply.example.json) using the real host,
   paths, remote and revision. Keep only `old-package.bin` as a candidate.
   Carry over the protected paths and add `old-test.log`. Even if the log
   closed while the agent read the report, it stays out of this apply.
3. Measure free space on the staging filesystem before apply. Substitute
   the task's actual staging root, and save the number with the report.

   ```text
   python -c "import shutil, sys; print(shutil.disk_usage(sys.argv[1]).free)" "ABSOLUTE_STAGING_ROOT"
   ```

4. Run apply on the owning host with Python 3.11 or newer. Apply also requires
   `lsof` on macOS, Linux, and WSL. From the private evidence directory, use
   the actual `approved-policy.json` and `apply-checkpoint.json` files and the
   absolute path to Home's `tools/staging_cleanup.py`.

   ```text
   python "ABSOLUTE_HOME_CLEANUP_SCRIPT" clean --policy approved-policy.json --manifest apply-checkpoint.json --event push --apply
   ```

5. Save the command's JSON as the removal receipt. Check `mode: apply`,
   `removed_files: 1`, and the exact path. Confirm the package is absent
   and the log, build, and evidence survive. Run the free-space check again
   and record the difference. The receipt's allocated-byte estimate and
   measured free-space change describe different observations.

The hook can leave the report and finish its part. The agent has the standing
approval to take the next step. That is the part that gets the dishes done.

## What I expect to see

> Pushed the ticket branch and verified its tip. One old package is eligible
> for cleanup. The current build and the evidence are protected. The
> checkpoint removed zero files. Continuing the ticket.

> With standing approval, I removed `old-package.bin`. The receipt shows
> one removal. The open log and latest build are still there. I recorded the
> free-space change on the owning filesystem. Continuing the ticket.

At closeout, approval for files, the local branch, and the remote task branch
are separate choices. The merge destination stays protected.

## Files to read

These synthetic examples can be inspected without a Home checkout. The paths,
host key, and Git revisions are placeholders.

| File | What to inspect |
| --- | --- |
| [Policy](policy.example.json) | The owning host, project checkout, staging root, trusted origin, and both apply switches. |
| [Checkpoint](checkpoint.example.json) | The published tip, released package, current candidate, and protected evidence. The canned artifact contains the three bytes `abc`. |
| [Receipt](receipt.example.json) | One eligible file, zero removals, and the reason for holding an open output. |
| [Approved policy](policy.apply.example.json) | Both unattended apply switches for this example ticket. |
| [Apply checkpoint](checkpoint.apply.example.json) | The single approved package and the held log carried into protection. |
| [Removal receipt](receipt.apply.example.json) | One package removed. The open log does not enter the apply decisions. |

In an authorized Home checkout, read these implementation files alongside the
examples.

| Home file | Part it owns |
| --- | --- |
| `AGENTS.md` | When the drone reviews older staging. |
| `docs/agent-work-cleanup.md` and `skills/agent-work-cleanup/SKILL.md` | Ownership, release, retention, and separate approval decisions. |
| `docs/cloud-startup.md` and `tools/startup.py` | Which Home launch actions run the hook on the owning host. |
| `tools/staging_cleanup_hook.py` | Child result, in-progress marker, and publication of the receipt. |
| `tools/staging_cleanup.py` and `tools/staging_cleanup_windows.py` | Exact remote verification, file eligibility, and the separately approved removal path. |
| `tests/test_startup_cleanup.py`, `tests/test_staging_cleanup_hook.py`, and `tests/test_staging_cleanup.py` | The launcher, process and receipt lifecycle, and cleanup behavior. |

## Make the test prove something

Use [TDD](../../upstream/matt-pocock/skills/engineering/tdd/SKILL.md) to force
the wrong outcome first. In a disposable fixture, let the push succeed and
make receipt publication fail. Try the same checkpoint again. Count how many
times the push ran. The right answer is one. Use
[Make Operations Idempotent](../../upstream/pstack/skills/principle-make-operations-idempotent/SKILL.md)
to work through the retry and reconciliation path.

Use [Prove It Works](../../upstream/pstack/skills/principle-prove-it-works/SKILL.md)
to check the actual remote tip, the report, and the bytes of a protected
sample file. Repeat through the owning runner on macOS, Linux, Windows, or WSL
before claiming that environment is covered. A direct hook test shows what
the hook does. A launcher test shows the hook actually gets called.

Use [Code Review](../../upstream/matt-pocock/skills/engineering/code-review/SKILL.md)
to ask two separate questions. Does the agent do the thing I asked for?
Can a reviewer explain what happens after a failed push, a wrong remote tip,
or an interrupted report? Use
[Writing for Agents](../../upstream/matt-pocock/skills/productivity/writing-for-agents/SKILL.md)
to put the rule where the next drone encounters the checkpoint.

I wanted the drone to leave a usable work area for the next shift. If I still
have to ask it which files it made, what it needs, or whether it already
pushed, I am still doing the dishes.
