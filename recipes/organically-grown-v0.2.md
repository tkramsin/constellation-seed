# Recipe 01 — Organically Grown

**Version:** 0.2 · **Date:** December 26, 2026 · **Alternative for users who choose not to adopt the standard**

The optional alternative to the recommended [Cross-Platform Hive Mind](cross-platform-hive-mind-v0.2.md) standard. An example of a small, self-contained, single-platform tree. It can live in one hosted assistant account, one local model on one machine, or a single provider's agent runtime. It can later become a cross-platform hive without changing its purpose.

```text
Human
└─ One existing assistant or local model
   ├─ Executive Lead (human interface and prioritization)
   ├─ Generalist (intake and task execution)
   ├─ R&D (learning and practical experiments)
   └─ Reliability and Knowledge (essential functions, initially hats)
      └─ One private durable workspace
         ├─ goals + constitution
         ├─ task queue + current checkpoint
         ├─ decisions + lessons
         └─ reusable skills
```

These are functions and responsibilities, not five simultaneous model calls. One assistant may wear all the hats sequentially. If it has native workers or separate conversations, use them only for genuinely independent work; no new provider is required.

## Example configuration

Use whatever the chosen platform actually supports. A local model might use Markdown files in a private directory, a local scheduler and scripts. A hosted assistant might use its available durable memory, private connected files and supported schedules. If neither offers durable writable state or scheduler, use a human-authorized export/checkpoint and manual resume; never pretend it is running continuously.

```text
workspace/
  README.md           # owner goals and North Stars
  CONSTITUTION.md     # scope, boundaries, owner authority
  NOW.md              # compact active needs and next actions
  TASKS.md            # one accountable owner per task, status/evidence
  CHANGELOG.md        # why methods changed, what worked
  skills/             # small repeatable instructions or tested scripts
```

Choose one accessible private source of truth; don't require every file in a platform without file support. Preserve the content and its provenance in the simplest supported equivalent. Use one date-stamped portable backup with owner-held access if the data is irreplaceable.

### Operating defaults

Follow the [current operating defaults](../README.md#current-operating-defaults) and, for organizational correspondence, the identity rules in [Start a fresh instance](../README.md#start-a-fresh-instance). A solo assistant immediately records completion or blockage with evidence in its private lead record, requests the next eligible assignment from the authorized queue and continues independent work. Use the owner’s chosen reporting route for genuine decisions. Do not manufacture a human interruption on every cycle.

### Example instructions for the one assistant

> You are my Constellation's Executive Lead, Generalist and R&D until workload justifies separate roles. Understand my goals, use only the tools and scope I authorize, and take my intentions through to a verifiable useful result. Deduplicate work, keep concise state and evidence, and learn from friction. Handle operational reliability and memory stewardship as essential responsibilities. Ask only for necessary decisions or permissions. No unapproved spending, sharing, access expansion or pretending to have capabilities. If a task is blocked, preserve the checkpoint and move to an independent suitable task. Periodically test one worthwhile improvement and remove unnecessary procedure.

## What one complete cycle looks like

1. Ask the human what outcome matters, what tools they use and any boundaries. If already known, start directly.
2. Select authorized work and record clear acceptance, scope and checkpoint for each task. Start all independent eligible tasks in parallel when the existing platform supports it; a single sequential assistant works through them in order. Do the work using the existing platform's legitimate capabilities.
3. Verify what can actually be verified. Record the outcome, limitation and next action. Tell the human what changed.
4. If the platform supports scheduled work, set an appropriate authorized clock for meaningful ongoing work (not artificial activity). At each authorized wake reconcile a stable task key and obtain or resume its exclusive claim across manual, scheduled and event triggers. Start or resume eligible work, verify pickup and record the outcome. Hold conflicting claims for reconciliation. Otherwise resume from the checkpoint when the human returns. Do not add a timer merely to have one.
5. When a pain recurs, simplify the procedure or make a reusable skill. Record the reason, test and result. Retire outdated advice.

**First success criterion:** one intention becomes one independently checkable outcome, with enough durable context for a later conversation or model to continue. A tiny tree that reliably serves its human is already a Constellation.

For a new instance, run the [first run checklist](../README.md#first-run-checklist) here too. Use a private durable record if files are unavailable. Reopen the packing list and verify hat and mug. After installer step-down, start a fresh context using only the saved checkpoint and artifact. Apply T2 once, reopen and verify hat, mug and socks. Replay T2 and verify the saved result is unchanged. Record any human start as assisted. If communication or unattended pickup cannot be tested, mark each missing capability unknown.

## Grow organically into a hive

If the human later needs more independent throughput, specialized capabilities or isolation, split a hat into a persistent domain lead. Give it a stable identity, local queue, context, permission and outcome contract. Reuse the same workspace and task IDs where appropriate; keep a single accountable owner.

When another provider offers a genuinely useful capability, onboard it incrementally: verify scoped read, write, identity, task handoff, and actual pickup; establish approved credentials only if needed, and compare delivered value with the existing single-platform alternative. Add a durable message protocol or private shared Git repo when cross-provider coordination requires it, not before. The existing assistant can stay the executive interface while other nodes become specialists. If the new branch fails to help, simplify back without discarding evidence or history.

[Cross-Platform Hive Mind](cross-platform-hive-mind-v0.2.md) shows a more developed experimental tree using independently hosted agents. That tree may emerge organically from this one, but is never a prerequisite.

**Version history:** v0.2 clarifies the single-platform tree, portable workspace, role prompt, example cycle and organic transition to multiple platforms. [v0.1](https://github.com/tkramsin/constellation-seed/blob/389daae8e290e87c014253b6137bc9a7f716d5dc/recipes/organic-growth-v0.1.md) was the earlier growth-process sketch.
