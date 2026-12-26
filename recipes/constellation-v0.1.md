# Recipe 01 — Constellation with persistent domain leads

**Version:** 0.1 · **Date:** December 26, 2026 · **Status:** active experiment, not yet a proven high-performing reference.

This is a sanitized architecture example from the original Constellation experiment. It describes a portable operating pattern, not a copy of someone's private workspace or an installation script.

## Begin with the seed

The human establishes the North Stars and authority. The Executive Lead is the human's point of contact and allocates work, resolves cross-domain dependencies, and handles decisions that require the human. Two foundational functions persist: Generalist and Research & Development. Other domains emerge as sustained work warrants.

```text
Human
└─ Executive Lead
   ├─ Generalist / Intake
   ├─ Research & Development
   ├─ Memory & Knowledge
   ├─ Platform & Reliability
   └─ Client / Project Delivery
```

A domain lead is a persistent construct, not a model or vendor. It owns a scoped queue, context, working methods, subordinate workers as justified, and delivery through verified acceptance. Each can use different eligible platforms and tools. The lead retains continuity even as workers turn over.

## Use existing tools

| Function | Example implementation |
|---|---|
| Durable instructions and evidence | A private Git repository, concise versioned charters and checkpoints |
| Queue and priorities | A task tracker or simple issue list, one owner per issue; domain views rather than duplicate boards |
| File custody | Private cloud storage; scoped folders and recoverable copies |
| Coordination | Chat or an authorized message channel, selective escalations; durable handoff fallback |
| Reasoning and execution | Persistent agent conversations plus temporary task-specific workers, selected for verified capabilities |
| Clock | A supported scheduler that resumes a lead's existing session; stagger cycles to limit simultaneous load |

Tools are examples, not prerequisites. A simple file-based prototype is valid. Folders and project views are not access controls: use genuine permissions when domains have different audiences.

## An initial clock experiment

Give each lead a bounded hourly cycle:

1. Reconcile its queue, previous checkpoint, limits and actual ongoing work.
2. Choose the highest-value unblocked next outcome. Act or delegate within authorized scope.
3. Independently verify the result where appropriate and retain evidence.
4. Record a compact checkpoint with next action or blocker.
5. Escalate only when a decision, dependency or material exception needs attention.

Avoid overlapping cycles, duplicated jobs, busywork, and speculative spending. A missing observation is unknown, not a reliable diagnosis. A scheduled wake, admitted execution, and accepted result are distinct.

In the initial trial, five durable project-manager conversations completed bootstrap, and hourly staggered clocks were configured for a finite six-cycle pilot. The clocks currently use the Executive Lead as a small routing shim; provider-independent clock delivery and measurable productivity gains are not yet established. This is a starting hypothesis, not a scalability guarantee.

## What would make this a better recipe?

Compare actual accepted outcomes, queue age and delivery latency, owner/lead intervention, rework, and observable resource use against comparable prior work. Keep missing coverage explicit. If a persistent domain or clock adds overhead without increasing usefulness, merge, simplify or retire it without losing the work history.

## Version history

- **0.1 (2026-12-26):** Initial five-domain trial and portable architecture description. Bootstrap verified; timed resumes and outcome comparison pending.

Future revisions should retain useful historical versions and distinguish measured results from hypotheses. Link only to public evidence or appropriately anonymized aggregates; never publish private logs, credentials, personal data or client information.
