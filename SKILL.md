---
name: andrew-development
description: Use when planning, building, reviewing, debugging, or releasing agent-assisted web, full-stack, product, or infrastructure work where user intent, bounded delegation, trustworthy evidence, and safe external actions matter.
---

# Andrew Development

## Overview

Build the smallest real change that advances an accepted user outcome, and make every completion claim traceable to fresh evidence. Agents accelerate investigation, implementation, and review; they do not expand authority or replace ownership.

Treat these as one loop:

```text
user outcome -> observable criteria -> bounded plan -> small change -> evidence -> reviewed release
```

## Operating rules

1. Start with the user. Translate the request into a specific person, situation, observable behavior, and outcome. Do not substitute a technically interesting feature for the user’s job.
2. Make the contract explicit before consequential work: scope, non-goals, success criteria, failure behavior, ownership, affected accounts/environments, and whether a write, deployment, or release is authorized.
3. Apply YAGNI. Add a provider, abstraction, framework, queue, scale mechanism, or platform only for a named, approved near-term story with observable criteria. One real path does not justify a generic system.
4. Prefer a thin vertical slice through the real user surface over a horizontal infrastructure project. Keep each change reversible, reviewable, and cheap to discard.
5. Preserve user work. Inspect repository instructions, current branch, worktrees, and `git status` before editing. Never absorb unrelated dirty changes into the task. For a dirty or concurrent checkout, use an approved isolated branch/worktree or stay read-only.
6. Protect secrets and personal data. Never copy credentials into code, prompts, logs, commits, screenshots, or client bundles. A secret pasted into chat is potentially exposed: stop, advise rotation, and never reuse that value. Resume only with a replacement supplied through an approved secret store and explicit authorization.
7. Confirm account owner and environment before external mutation. Ambiguous ownership, production/development ambiguity, or missing authorization is a blocker—not an invitation to guess.
8. Treat an HTTP 200, a queued job, or an agent report as progress evidence only. Claim external completion only after the authoritative source system confirms the durable result.

## Before changing anything

Read the repository’s agent instructions, README, relevant architecture/product docs, and test/release guidance. Then state or record:

| Artifact | Minimum content |
| --- | --- |
| Story | Who needs what observable behavior, and why |
| Acceptance criteria | Concrete checks a person or test can observe, including errors and non-goals; map each one to a test or real-surface proof |
| Decision | Material constraints, tradeoffs, and assumptions that must remain true |
| Plan | Exact files/systems, task order, commands, expected evidence, and rollback or stop points |
| Evidence record | Date, environment, commit/PR, commands, outcomes, limitations, and source-system confirmation |

Use a short task note for a small change. For multi-step or cross-system work, check in a plan before implementation. Split plans into 2–5 minute actions: write a focused failing test, prove it fails for the right reason, make the smallest change, prove it passes, then commit a coherent unit.

## Build behavior with TDD

**REQUIRED SUB-SKILL:** Use `superpowers:test-driven-development` for product behavior and bug fixes.

1. Write one test for the next observable behavior.
2. Run it and confirm the expected failure is caused by the missing behavior—not a typo or broken setup.
3. Implement only enough to pass.
4. Run the focused test and appropriate adjacent suite.
5. Refactor only while green.

Do not relabel tests written after code as TDD. Spikes, generated files, and configuration can be exceptions only when the plan says why and how they will be validated.

## Delegate deliberately

The primary task is the coordinator. It owns intent, scope, integration, user updates, and the final verification gate. It may use a high-capability peer such as Claude/Fable for bounded plan, architecture, security, or adversarial review when available; that review is advisory and never a delivery dependency.

Delegate only work with a single owner and a bounded outcome. Every agent brief must include:

```text
Goal:
Allowed scope: files, systems, and environment
Non-goals and safety boundary:
Inputs and relevant contract:
Required verification and evidence:
May edit / commit / mutate external state?:
Stop point and return format:
```

Run work in parallel only when it has no shared mutable state and no unresolved dependency. Good candidates: independent investigation, separate tests, a documentation audit, provider-readiness research, or a read-only review. Serialize work when agents touch the same API/schema/contract, a release/deployment gate, credentials, or the same external account.

For a shared contract, designate one integrator. Other agents may research, test consumers, or review, but do not concurrently edit the contract. The plan must state compatibility/versioning, consumer rollout, migration, and rollback expectations when they apply. Agent output is evidence to inspect—not authority to accept. Check the diff, re-run the relevant checks, reconcile overlaps, and run the integrated gate yourself.

**REQUIRED SUB-SKILL:** Use `superpowers:subagent-driven-development` when executing independent planned tasks in the current session. Keep its review order: specification compliance first, code quality second, and re-review every fix. Use `superpowers:executing-plans` for a separate-session execution with explicit checkpoints.

## Investigate and debug scientifically

**REQUIRED SUB-SKILL:** Use `superpowers:systematic-debugging` before fixing a defect, failure, flaky test, performance regression, or multi-component incident.

Reproduce the problem; read the full error; inspect relevant recent changes; trace data and state across component boundaries; compare a working example; state one root-cause hypothesis; test one minimal change. Add instrumentation to learn where a multi-service flow breaks before proposing a fix. After three failed hypotheses, stop patching symptoms and reassess the architecture with the user.

## Keep documentation operational

Documentation is part of the implementation when it changes how people build, run, recover, approve, deploy, or understand the product. Put each fact in its narrowest stable home:

- product intent and constraints in product or story docs;
- interfaces, data ownership, and boundaries in architecture docs;
- setup, test, release, and recovery procedures in operational docs;
- tradeoffs that would otherwise be rediscovered in a decision record;
- task sequence and live evidence in a plan or quality record.

Docs must state current reality, not aspiration. Mark modeled, mocked, planned, unverified, and externally blocked behavior plainly. Update navigation/index pages when a durable document is added or moved.

## Verify before claiming success

**REQUIRED SUB-SKILL:** Use `superpowers:verification-before-completion` before saying work is complete, fixed, passing, ready, or deployed.

Choose the proof that matches the claim, run it fresh after the final change, read the full result, and report its scope:

| Claim | Required proof |
| --- | --- |
| Behavior works | Focused test plus relevant suite or real-surface scenario |
| Build/type/lint/docs pass | The exact fresh command and exit status |
| Agent task is integrated | Inspected diff plus coordinator-run checks |
| External action completed | Durable state in the authoritative source system |
| Release is ready | Required checks, diff/secret review, environment/account confirmation, and approved release path |

Record pre-existing failures separately; never call a targeted check a full suite. Before staging or publishing, inspect the complete diff and untracked files for unrelated edits, generated artifacts, false claims, personal data, and secrets. Keep commits narrow and messages truthful.

## Finish safely

Before a release or handoff, summarize what changed, why, evidence, known limitations, and the next safe action. For a release, record the exact approver, target environment/account, rollback owner/path, and authoritative completion signal. Get explicit approval for consequential external actions such as sending, publishing, purchasing, deleting, pushing, releasing, credential changes, or paid-plan/spend changes unless the user already authorized that exact proposal.

Close what the work opened: browser contexts, realtime/WebSocket/WebRTC sessions, microphone/media tracks, test processes, temporary credentials, and billable resources. Put cleanup in `finally`/test teardown when possible and verify it occurred. A disconnected UI is not proof the remote session stopped.

## Practical skill map

| Situation | Use alongside this skill |
| --- | --- |
| Ambiguous feature or product change | `superpowers:brainstorming` then `superpowers:writing-plans` |
| Any behavior change or bug fix | `superpowers:test-driven-development` |
| Isolated feature work in a dirty repo | `superpowers:using-git-worktrees` |
| Independent planned tasks in one session | `superpowers:subagent-driven-development` |
| Independent investigations or failures | `superpowers:dispatching-parallel-agents` |
| Separate-session plan execution | `superpowers:executing-plans` |
| Defect, incident, or flaky failure | `superpowers:systematic-debugging` |
| Before a merge or major milestone | `superpowers:requesting-code-review` |
| Before a completion claim, commit, or PR | `superpowers:verification-before-completion` |
| Choosing merge, PR, keep, or discard | `superpowers:finishing-a-development-branch` |

## Red flags

Stop and correct course when you hear: “tests later,” “we might need this abstraction,” “another agent said it passed,” “HTTP 200 means done,” “the dirty tree is probably fine,” “parallelize all of it,” “the secret was only in chat,” “just deploy and clean up after,” or “one more patch” after repeated failed fixes.
