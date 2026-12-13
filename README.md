# Assimilation

**For Chad, Vox and every drone:** read [Matt's working method](docs/OPERATOR_METHOD.md) before asking design questions: grilling with ADRs, one decision at a time, clear options and costs, and decisions recorded as they land. [Vox's directive and a copyable chat for Chad](docs/VOX_HANDOFF.md) provide the reading order and handoff.

## If an explanation does not make sense, say “Wait, what?”

You do not need engineering vocabulary to use this repository. Tell your agent: **“Wait, what? Use the `wait-what` skill to explain that again in plain language.”** Ask it to read [Matt Pocock’s original `wait-what` skill](upstream/matt-pocock/skills/productivity/wait-what/SKILL.md), give a little context, and use your project’s glossary when one exists. You can ask for another, simpler explanation whenever you need one.

Use this request anywhere in Assimilation: Matt Pocock or P-Stack skills, planning, setup, workflows, technical terms, or anything else that is unclear. Ask for context, a concrete example, or a simpler explanation until it makes sense. The explanation should keep important constraints and limitations intact.

For example:

> **Agent:** “Use bounded multi-agent delegation, coordinator synthesis, and independent adversarial verification.”
>
> **You:** “Wait, what?”
>
> **Agent:** “Give each AI helper one clear job. A coordinating AI agent puts the pieces together. A different reviewing AI agent checks whether the result works and looks for mistakes.”
>
> **You:** “Simpler, please.”
>
> **Agent:** “One AI agent does a small piece of work. A coordinating AI agent combines the pieces. A separate AI agent checks the result.”

If separate AI agents are unavailable, the agent should say so and perform a clearly labeled sequential review where possible—not claim that independent drones checked its work.

Simpler language should preserve the meaning, not talk down to you or hide important trade-offs. This is a **user-requested** skill, not an automatic trigger. Plain-language requests work as instructions when your agent can read the source; `/wait-what` is only an option if your host actually supports and has registered that command. Reading this repository does not install a command or give an agent new tools.

> **New agent with only this URL? [Start here and perform one real task](START_HERE.md).** Establish actual capabilities, read relevant original skills, act within authority, and deliver evidence—not a doctrine recital.

**A portable, public-ready, language-independent AI engineering doctrine.**

Assimilation helps a person turn ordinary-language ideas into specified, reviewable work using the complete **Matt Pocock source collection** and **Lauren Tan's P-Stack skills**, combined with a lightweight Chief of Staff / swarm coordination pattern. Its name describes learning and distributing useful methods—not surrendering control to a machine.

**Operator remains in command.** A user with one ChatGPT conversation can benefit from the documentation; a compatible coding agent with filesystem and Git access can install and use the complete source skills. Multi-agent execution is optional and dependent on available tools and account limits. Assimilation does not grant special AI abilities or magically install tools when a model reads a GitHub URL.

> **Browse the actual skills:** [Matt Pocock — complete repository](upstream/matt-pocock/) · [P-Stack — complete subtree](upstream/pstack/) · [source index and authority boundary](upstream/README.md).
>
> This repository includes five local Assimilation skills, full upstream reference sources, their pinned lock/provenance, and an optional host installer. The initial visible baseline contains **38 Matt skill files** (20 engineering, 7 productivity, 4 miscellaneous, 7 in-progress) and **61 P-Stack skill files** (including 3 dormant Benny skills). Browsable source is not automatic host activation.

## Reviewed communication guides

[Scott’s operational voice](docs/scotty-voice/VOICE.md) is a broad Doohan textual reconstruction with [coverage limits](docs/scotty-voice/provenance-and-limitations.md) and [independent review](docs/scotty-voice/review.md). [Borg communication voices](docs/borg-voices/VOICE.md) gives Nexus, Praeceptor, Custos and Vox distinct roles from a targeted source study, with [sources](docs/borg-voices/SOURCES.md) and [final review](docs/borg-voices/FINAL-REVIEW.md). Scott and Number One remain separate. These are wording references, not audio configuration; publication alone establishes no role’s adoption.

## For Chad: five-minute orientation

**Ready to investigate a compiled program?** [Assimilation Living Up to Its Name](docs/CHAD-REVERSE-ENGINEERING.md) walks through the tool setup and a Windows lab with reproducible evidence.

**Want to see REA taken past what it can natively observe?** [Teaching REA to see what it cannot](docs/rea-harness-lesson/README.md) is a worked case: an observed-truth harness that drives self-drawn Windows dialogs from their pixels, the Windows UI bridge built so REA has native parity there, and every operator instruction and correction that steered the agent.

Then use [Add Its Distinctiveness to Our Own](docs/CHAD-ADD-ITS-DISTINCTIVENESS-TO-OUR-OWN.md) to extract a useful principle, adapt it independently, and verify an offline readiness assessor.

The final examination is [Harnessing the Omega Particle](docs/CHAD-HARNESSING-THE-OMEGA-PARTICLE.md). Its OMEGA-1 learner materials are public; an examination attempt starts only after admission, contract receipt and host calibration.

**Starting your own project from nothing?** [Choose a folder, initialize Git, install upstream skills and build through the complete workflow](docs/CHAD-BLANK-PROJECT.md). Choose **per-repository or personal/global** skills, then follow [the matching monthly maintenance steps](docs/CHAD-SKILLS-MAINTENANCE.md).

**Checking a polished AI report?** [Practice evidence-grounded adversarial prose review](docs/CHAD-ADVERSARIAL-REVIEW.md) with a separate source packet, deliberately faulty draft and clean control.

**Keeping an active project easy to change?** [Practice periodic architecture surveys with a TDD safety net](docs/CHAD-ARCHITECTURE-UPKEEP.md), using a separate preview-only lab with deliberately tangled code.

**Ready to take a ticket through implementation?** [Follow one issue from triage to a reviewed PR and main](docs/CHAD-ISSUE-TO-MAIN.md), with a disposable worktree rehearsal and safe cleanup gates.

**Running a long-lived drone on a Mac?** [Making the Roommate Do His Own Fucking Dishes](docs/roommate-cleanup/README.md) shows how to review staging after a verified push and keep removal under the operator's approval.

**Continuing a long task?** [Practice context checkpoints and a fresh-task handoff](docs/CHAD-CONTEXT-HANDOFF.md), then learn how to transfer coordinator ownership without restarting the team.

**Learn by building:** [Start the practice-folder organizer tutorial](docs/CHAD-ORGANIZER.md). Choose your own skill name, preview synthetic files, approve one exact plan, and practice undo. Continue into Writing for Agents, TDD, implementation, P-Stack and a read-only public Clinical Skills study. The example needs no third-party packages; actual moves require Windows and an already available Python 3.12+. It does not install skills or authorize work on personal files.

1. **Give the agent a concrete goal and [Start here](START_HERE.md).** It should inspect its actual capabilities and project, select and read original skills, then perform a bounded task. [Operating instructions](AGENTS.md) preserve the authority boundaries.
2. **Using ChatGPT without coding tools?** Follow [the ChatGPT-only start](docs/CHATGPT.md). You can use the thinking and documentation practices without paying for a particular plan; access to tools and projects may vary.
3. **Using a coding agent with a local terminal?** Clone this repository. You can already read the complete sources under `upstream/`; verify them offline with `python3 scripts/snapshot_sources.py verify`. If you also want generated host-discoverable bridges, run from a fresh checkout:

   ```sh
   python3 scripts/skills.py install --locked
   ```

   **Git, Python 3.10+, and a POSIX runtime preserving exact file modes and symlinks are required**; no TypeScript is required. Linux is the tested platform. Native Windows source operations refuse before starting because equivalent guarantees have not been established; see the [seven-item Windows validation disposition](docs/WINDOWS_VALIDATION.md). Browsing the preserved sources remains available. The command fetches the **exact commits in `sources.lock.json`**, saves its declared source scope locally under `vendor/`, and creates engineering/P-Stack bridge skills under `.agents/skills/` without hiding upstream references. For a fresh copy without a lock, use `python3 scripts/skills.py install` once to record the initial upstream revisions. The installer refuses unknown vendor content, edited managed content, and unmanaged skill-name collisions. Review source code before installing; don't execute unknown tools blindly. Generated bridges retain supported invocation restrictions; unfamiliar policy syntax stops installation for review. See [installer boundaries and limitations](docs/SAFETY.md#security-privacy-licensing-verification).
4. **Ask the agent to read `AGENTS.md`.** Give it a concrete goal in your own words. For nontrivial design ambiguity it should use **`grill-with-docs`** (interview plus documentation). For a large, multi-session effort whose path remains uncertain it should use **`wayfinder` → `to-spec` → `to-tickets` → implementation** ([connected workflow](docs/WORKFLOW.md#large-uncertain-projects-from-map-to-implementation): resolve decisions, specify the agreed design, review bounded dependent work, then build within authority). It can use **all** the installed engineering and P-Stack skills as appropriate, but should not run unrelated skills on every task.
5. **Remain in charge.** The AI may declare *zero blocking fog* with evidence when all in-scope decisions are settled; that is **not** approval to deploy, merge, spend money, publish, or perform other sensitive actions.

**Copyable start:** “Use this repository’s `START_HERE.md` for this task: [my outcome]. Work in [my project or supplied files], within [my authorized scope]. Read the applicable original skills and produce the result with verification evidence. Report unavailable capabilities rather than simulating them.” If repository files are inaccessible, supply the specific Markdown files requested; a link alone is insufficient.

## How it works

**Human operator → Chief of Staff → coordination drones → bounded child agents.** The Chief of Staff gathers results and reports upward. A coordinator has no fixed doctrine-imposed limit on child agents, but concurrency is bounded by actual platform limits, authorization, budget, and avoiding overlapping edits. One of the independent checks is a **claim-and-refutation pair**: one agent develops a supported claim, another independently tries to disprove it, and the coordinator reconciles the evidence.

The original system uses **Number One** as Chief of Staff and **Nexus** (DAVID), **Praeceptor** (Clinical Skills), and **Q-Tos** (department role to be defined by its operator) as coordinating agents. These are examples; Chad names his own coordinators and never needs access to the original projects.

The philosophy: no challenge is dismissed merely as “too big.” Break it down, identify unknowns, investigate alternatives, and report genuine blockers candidly. An agent must not claim work is done without verifiable evidence, invent decisions, or exceed its authorization.

## Where to look

- [Harness engineering](docs/HARNESS_ENGINEERING.md) — bounded agent loops, evidence and a [practical lesson for Chad](docs/CHAD-HARNESS-ENGINEERING.md).

- [Windows prerequisite observations](docs/WINDOWS_ONBOARDING.md) - read-only runtime report; installation remains unqualified.

- [Writing actionable issues](docs/ISSUES.md) — duplicate search, safe drafts, acceptance and handoff.

- [How to publish Assimilation publicly](docs/PUBLISH.md) — create the GitHub repository with the current package.

- [Listed spelling check](docs/SPELLING_SCAN.md) — advisory reports and scoped CI regression coverage.
- [Engineering doctrine](docs/DOCTRINE.md) — decision boundaries, autonomy, ADRs, quality and completion.
- [Skill source manifest](docs/SOURCES.md) — precise upstream repositories, licenses, provenance, install choices.
- [Routing skills](docs/WORKFLOW.md) — default grilling, Wayfinder, specs, tickets, implementation, review.
- [Chief of Staff and swarms](docs/SWARMS.md) — reporting tree, unlimited-in-principle children, claim/refutation.
- [GitHub, tool, and privacy safeguards](docs/SAFETY.md).
- [Recover a stopped installation](docs/RECOVERY.md) without deleting the only backup.
- [3D-printing example](docs/THREE-D-PRINTING.md) — CAD model from ordinary-language requirements.
- [For sharing with Chad](docs/HANDOFF.md).
- [ADRs](docs/adr/0001-doctrine-and-authority.md) — recorded rationale; new decisions use [the ADR template](docs/templates/ADR.md).

## Behavioral evidence

[Interrupted-session and multi-agent swarm results](evals/interrupted-handoff/RESULTS.md) retain original failures, independent challenge, assisted repairs and reproducible checks. These finite synthetic exercises do not establish general reliability or superiority.

## Update cadence

The operator chose **monthly reviewed update PRs**, with no automatic approval or merge. The committed `sources.lock.json` pins the visible source baseline; `sources.snapshot.json` verifies its complete trees. Each proposal freezes both baseline and target commits, so adoption does not race a moving `main` branch.

The scheduled workflow runs only on the default branch. It prepares complete proposed source trees, an updated pin lock, provenance, and a frozen plan on a deterministic update branch, then opens a draft PR. One reviewed merge adopts them together. It never installs host skills or executes upstream code. Repeated runs reuse an unchanged draft; human edits, promoted PRs, closed PRs, and stale baselines stop publication rather than being overwritten.

The implementation uses the approved `contents: write` and `pull-requests: write` job permissions, not an issues grant or a personal access token. Repository policy must also permit Actions PR creation. See [the update guide](docs/UPDATES.md) for activation requirements, review steps, and retry behavior. Configuration in this repository is not evidence that a live workflow run has succeeded.

Without a committed lock, the workflow reports setup needed and skips upstream comparison and publication. It never invents an installed baseline.

## Public by design

This repository contains **no live Open Brain access**, no personal memory archive, no DAVID 2 private source, no credentials, no patient data, and no access delegation to the originating projects. It transfers ideas, not private records. Visible source collections preserve their publishers' licenses, attribution, and metadata. Nested workflows, agent instructions, plugins, and scripts remain reference data, not execution or activation authority. [Security and attribution](docs/SAFETY.md); [third-party notices](THIRD_PARTY_NOTICES.md).

## Credits

Portable doctrine assembled from engineering lessons of **Matt Shamblin** (GitHub: `mshamblin5150-code`), with upstream skills authored by **Matt Pocock** and **Lauren Tan**. This is an independent starter package and is not an official upstream distribution or a substitute for reading each skill's complete source.

