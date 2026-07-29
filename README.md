# agentdev

`agentdev` is a portable, repository-neutral skill for Andrew’s agentic engineering practice. It is designed for product, web, full-stack, infrastructure, and AI-agent work.

The package deliberately separates durable operating method from project policy. `SKILL.md` contains the transferable method. A receiving repository should keep its own `AGENTS.md` (or equivalent) for framework commands, directory conventions, supported accounts, release policy, data classification, and product-specific acceptance criteria.

## What it standardizes

- User-driven, specification-first delivery with observable acceptance criteria.
- YAGNI, thin vertical slices, small reversible batches, and narrow commits.
- TDD for behavior and root-cause-first debugging for failures.
- A coordinator/peer-reviewer/implementer model with safe multi-agent boundaries.
- Explicit ownership of shared contracts, serialized integration, and evidence over agent assertions.
- Documentation as an operating system: stories, decisions, plans, and evidence each have a distinct job.
- Real verification of builds, user journeys, source-system completion, and cleanup of costly or long-lived resources.
- Protection of dirty worktrees, credentials, personal data, account ownership, and authorization boundaries.

## Install in another repository

Copy `SKILL.md` into the receiving agent runtime’s skill-discovery location, or retain this repository as the canonical source and configure the runtime to discover it. Then add a short repository policy file that answers the project-specific questions this portable skill intentionally cannot answer:

```markdown
## Project additions to Andrew Development

- Canonical product/story documents: ...
- Required local commands and full quality gate: ...
- Supported environments and account owners: ...
- Data and secret handling rules: ...
- Deployment/rollback authority and release evidence: ...
- Required browser, realtime, hardware, or provider teardown: ...
```

Do not copy an old project’s provider names, development URLs, account identities, or release commands into a new repository. Verify them live in the receiving project.

## Recommended workflow

1. Load this skill and the receiving repository’s instructions.
2. Classify the request: investigation, plan, implementation, review, or authorized release.
3. Write or update the story/spec and a proportional plan.
4. Isolate the work if the checkout is dirty or concurrent work exists.
5. Execute behavior work through RED → GREEN → REFACTOR.
6. Parallelize only independent, non-overlapping work; keep contract and deployment integration serialized.
7. Run a specification review, then a code-quality review, and address verified findings.
8. Run fresh claim-matched checks; inspect the final diff; confirm external effects at their source.
9. Record evidence and limitations, then request approval for any still-consequential next action.

## Relationship to Superpowers

This package is an operating model, not a replacement for the installed Superpowers process skills. `SKILL.md` maps the practical handoffs to planning, TDD, worktrees, multi-agent execution, debugging, review, verification, and branch completion. Those skills provide the detailed procedures; this one supplies the cross-project rules for deciding which procedure is safe and appropriate.

## Validation record

The skill was pressure-tested before writing against three common failure patterns: deadline-driven overbuilding and skipped tests, overlapping agents editing a shared API/deployment path, and treating asynchronous HTTP acknowledgment as completed work while a credential has been exposed. A separate baseline outline omitted explicit external-action authority, account/secret stop rules, worktree isolation, shared-contract ownership, durable completion checks, evidence format, and teardown/cost controls. The final skill explicitly closes those gaps.

## Package layout

```text
agentdev/
  README.md       # adoption and project-local customization
  SKILL.md        # agent-readable operating method
```
