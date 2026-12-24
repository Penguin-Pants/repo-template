# Standards changelog

## Unreleased
Adds engineering conventions for shared mutable data, transaction side effects and precise test assertions. `implementing-bounded-changes` now lists every place a change must reach and sets an order of preference for reuse before new code.

Adds `writing-build-plans` (23 skills, 115 evaluation cases): decision-complete handoff plans for a fresh session on a smaller model. `executing-build-plans` now uses a plan's preflight, read budget, verified evidence, exact literals, declared failures and done-when checks. `delivering-features` and `preparing-implementation` point to the new skill for handoffs.

Adds a PR follow-up rule: auto-merge with required checks replaces polling check-ins; resolve review threads; at most one backup check-in per PR.

Updates four skills. `executing-build-plans` finds the resume point and checks the directory and branch before the first edit. `writing-build-plans` requires a typed contract for each changed layer boundary. `evaluating-agent-skills` requires fixtures and criteria that a do-nothing run fails. `auditing-error-messages` corrects a garbled authorization rule. All 23 boundary evaluation cases now name a fixture and an expected primary skill. No behavioral case has been run.

## 2.1
Approved D01-D12: severity and disposition, two review variants, decision checkpoints, authorization modes, dynamic inputs, canonical discovery, 22 skills with synchronized Claude copies and static and behavioral evaluation scaffolding.

## 2.0
Consolidates shared agent rules and repository audit findings. Removes personal medical details. Adds Git safety, security, two-pass review, risk-based testing, portable tooling and optional project scaffolding. Tier definitions remain proposed pending authoritative confirmation.
