# Making the Roommate Do His Own Fucking Dishes

I was running drones on a Mac Studio with limited memory. I needed the work to
keep moving without having to sort through yesterday's builds by hand.
First I had to name what we could reclaim. Old wheels, build directories,
test outputs, and source snapshots take up disk space. A running model or VM
uses RAM. This lesson addresses staging on disk. Memory pressure calls for
looking at the processes using RAM and deciding which work can stop.

The drone already knew which work it had done, which revision it had pushed,
and what its next test needed. I wanted it to use that knowledge while it
still had it.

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

## What I expect to see

> Pushed the ticket branch and verified its tip. One old package is eligible
> for cleanup. The current build and the evidence are protected. The
> checkpoint removed zero files. Continuing the ticket.

After approved removal, I expect the actual files removed and the space
recovered. If a path is open, the name and the hold are enough for the next
review. I do not need a new approval prompt after every push. At closeout,
approval for files, the local branch, and the remote task branch are separate
choices. The merge destination stays protected.

## Files to read

These synthetic examples can be inspected without a Home checkout. The paths,
host key, and Git revisions are placeholders.

| File | What to inspect |
| --- | --- |
| [Policy](policy.example.json) | The owning host, project checkout, staging root, trusted origin, and both apply switches. |
| [Checkpoint](checkpoint.example.json) | The published tip, released package, current candidate, and protected evidence. The canned artifact contains the three bytes `abc`. |
| [Receipt](receipt.example.json) | One eligible file, zero removals, and the reason for holding an open output. |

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
