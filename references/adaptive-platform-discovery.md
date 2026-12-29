# Discover the right platforms for your Constellation

This is a bootstrap procedure, not a list of required vendors. The Constellation principles and reference recipes are meant to survive changes in AI models, companies and interfaces. A provider mentioned in a dated example may no longer exist, or may no longer be the best choice. Run the discovery procedure when onboarding a new human and repeat it when their goals, circumstances, provider capabilities or costs materially change.

## 1. Begin with the human

Find out what the owner wants the Constellation to accomplish, what environments and subscriptions they already use, the agent they have the richest ongoing relationship with, their budget (including a no-new-spending option), device/accessibility preferences, privacy requirements and tolerance for setup or ongoing maintenance. Inspect only existing authorized context. Ask a few concrete questions only when necessary. Do not request a complete chat export or distribute private history to compare providers.

The initial Executive Lead can be the existing assistant that knows the human best, provided it can coordinate supported work or recruit a capable delegated administrator. Long familiarity is not the same as administrative strength, and a new high-benchmark model is not automatically a better personal lead. A person who primarily chats with one consumer assistant may start there; someone working in a different ecosystem or using a local assistant may start elsewhere. Separate the relationship/intake role from the execution and administrative control roles if useful. The human chooses the lead and may change it later through a verified handoff.

## 2. Research current candidates before recommending a stack

If you have online research access, use it now. Search the web for current AI agent platforms, persistent assistants, native bots, managed coding agents and local/open-weight or self-hosted alternatives relevant to the owner's use case. Include credible newer or lesser-known candidates, not only vendor names in this repository. Check their actual product availability in the owner's region and account tier. For a platform that no longer exists, mark it retired and identify a supported alternative. If research is unavailable, say so and provide a provisional, bounded recommendation; do not invent current capability or price claims.

Use primary provider documentation, release notes, public plan/pricing and terms, supported integration and security docs, and reputable independent test results. Record URLs, source dates, exact product/model/version where available, and the date you checked. Confirm important claims with independent evidence where possible; official feature announcements and third-party testimonials are not proof that a feature is operational on this account. Include public benchmarks relevant to the owner's tasks, with dataset/version, methodology, date, model, scoring, sample limitations and tool/agent harness where reported. Compare like with like: a model leaderboard is not a test of a deployed bot's scheduling, connectors, budget or reliable task completion. Mark advertised, benchmarked, configured, tested and genuinely operational separately. If evidence is not comparable or is missing, say unknown rather than assigning invented scores.

## 3. Evaluate the actual agent, not just the model

Build a small dated decision matrix. Use owner priorities as weights instead of a permanent universal ranking.

| Dimension | Evidence to collect |
|---|---|
| Personal continuity and interaction | Existing relationship/history (without disclosing it), voice/mobile/accessibility, ability to understand preferences and goals |
| Real work capability | Relevant reasoning, coding/research/tool-use evaluations; complementary strengths; independently tested outcomes, failures, latency, cost |
| Independent bot runtime | Persistent conversation/state, named distinguishable agent, actual supported event wake or scheduled execution, interruption recovery, task receipt and deduplication |
| Interoperation | Documented native APIs, CLI, MCP or other supported connectors; actual private shared-repo/message read and write, identity attribution and handoff |
| Administration and resilience | Supported authorized account/control-plane operation, least appropriate scope, durable checkpoints, export/restore, fallback lead and recovery |
| Privacy and sovereignty | Data retention and sharing terms, portability, local/self-hosted options, credentials and revocation, regional/legal constraints |
| Economics | Human's existing included allowance, shared quota pools, reset windows, actual use limits, subscription and hosting costs, overage/renewal rules, no-new-cost alternative |

Treat must-have constraints as gates: legitimate supported access; owner-approved privacy and spending; role-appropriate identity, authority and actual functionality. Then compare qualified candidates using the human's relative priorities. A good text model lacking durable bot execution might be a valuable advisory worker, not a fully independent Star or fallback lead. Give different confidence to verified live functionality, a reproducible public evaluation, an official documentation claim and an unverified anecdote. Prefer complementary failure domains, not merely seven accounts sharing one service or quota pool.

## 4. Present options, recommend a small first constellation, and test it

Offer two or three useful choices (where feasible): a minimal existing-tools/no-additional-spend setup, a balanced cross-platform Hive Mind with complementary roles, and an alternative emphasizing local control, privacy, accessibility, or specialized work if those matter. For each, identify the initial lead, potential second Star or delegated functions, reasons, tradeoffs, expected total recurring and usage-based costs with assumptions, unresolved capability gaps and the smallest next step. There need not be a paid component or a specific number of Stars. Give your reasoned recommendation, let the human choose, and get explicit approval for paid changes and sensitive access. Never open accounts, enable paid usage, broaden permissions or transfer their data solely because an option appears promising.

Start with the existing supported assistant and one private persistent coordination home. The [Cross-Platform Hive Mind](../recipes/cross-platform-hive-mind-v0.2.md) is a reference architecture; adapt its named components, not its core principles, to current supported equivalents when a dated service is unavailable or a better fit exists. If only one suitable assistant is accessible, offer the [Organically Grown recipe](../recipes/organically-grown-v0.2.md) openly; do not silently substitute it.

Prove each admitted Star with a small owner-authorized useful task (or harmless fictional canary): correct recipient/runtime, private read/write and remote readback, one task key/claim, verified receiving pickup distinct from queue delivery, independently accepted result, and if supported a scheduled or event wake without human prompting. Check actual included funding, recovery and authority before a lead handoff. An unproven or blocked candidate can still be shown as such; do not expand it to a trusted full Star until it meets the relevant gates. Record the exact dated evidence, cost, results and human interventions. Revisit the selections periodically or on material changes to providers and owner needs, using measured outcomes rather than protecting a brand or a past recommendation. Do not add a recurring paid research service or extra clock merely to maintain this procedure.

**The invariant is the human-directed, portable, resilient system. The particular products are replaceable implementations.**
