# Changelog

All notable changes to `repo-workflow` are documented in this file.

## [0.6.3] - 2026-11-28

- Step 8, CONTRIBUTING template and pitfalls: always comment `@coderabbitai review` on a ready PR; CodeRabbit skips automatic review on small repositories.

## [0.6.2] - 2026-11-28

- Review triage: the product-goal and hypothetical buckets never decline a reproducible break of a data-protection rule; escalate declines with user-visible harm, consistently in `SKILL.md`, the reference and the `AGENTS.md`/`CONTRIBUTING.md` templates (found by Sourcery on hermes-ariadne#72).

## [0.6.1] - 2026-11-28

- "Keeping the Repository Lean": untangle the shipped path in two PRs (verbatim AST-identical split with a fresh-interpreter boundary test and a head-vs-base failure-set diff, then deletion).
- "Maintaining This Skill": patch the installed copy and open the source PR in the same session, so updates never drop a lesson.

## [0.6.0] - 2026-11-28

- Restore lessons that existed only in an installed copy: `references/stacked-prs.md` (CI dispatch, merging the base, collapsing the dependent diff), `references/releases.md` (readiness audit, release-prep PR, exact-commit verification, tagging, closing comment) and `references/pitfalls.md` (branch characters, title length with ` (#N)`, CI polling, review-thread mechanics, dependency issues, resuming interrupted work, toolchain differences).
- `SKILL.md`: design comment for contract-changing issues, branch character rule, delegated-merge conditions, proposing issue closure after `Refs #N`, and a Documentation section.

## [0.5.0] - 2026-11-28

- Add `references/review-triage.md`: bot findings are triaged by the PR's agent into fix, decline or follow-up issue against the product goal, with one plain-language triage comment, one bot round per PR, no `AGENTS.md` rule from a single finding, and an independent spec review before handoff. Step 8 points to it.
- Input Gate: specs lead with product behavior; invariants protect real data rather than replace the product description.
- Add "Keeping the Repository Lean": one shipped path, deleting superseded implementations, stopping work on code being replaced, evidence for new rules, ratio warning signs and workspace hygiene.
- Handoff reports in product terms for an owner who does not read diffs.
- Templates: `AGENTS.md` gains a "Product" section and review-triage rules; `CONTRIBUTING.md` and the PR template describe the triage.

## [0.4.0] - 2026-11-14

- Move repository bootstrap and GitHub settings instructions to `references/bootstrap.md` for progressive disclosure, keeping `SKILL.md` focused on the change lifecycle.
- Add proportional ceremony tiers, an input specification gate, and pre-PR and review-resolution verification gates to `SKILL.md`.
- Add repeatable `--tag-pattern` (default `refs/tags/v*`) to `apply_github_settings.py` so multi-skill and monorepo tag formats can be protected.
- Update local notebook directory reference in `references/rationale.md` to `.notes/`.

## [0.3.1] - 2026-11-13

- Add per-skill `CHANGELOG.md` and adopt per-skill release tags (`repo-workflow-vX.Y.Z`).

## [0.3.0] - 2026-11-13

- Move the `PR conventions` check to its own `pr-conventions.yml` workflow template so editing a PR title or body does not cancel and restart CI.

## [0.2.1] - 2026-11-13

- Write rendered files with LF line endings on Windows in `bootstrap_repo.py`.

## [0.2.0] - 2026-11-13

- Make the skill agent-neutral and align frontmatter with the Agent Skills specification.
