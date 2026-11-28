---
name: repo-workflow
description: Bootstrap and run an evidence-first GitHub repository workflow (spec/issue, branch, tests first, verified PR, bot review and CI, owner merge). Use when setting up a new repository, adopting the workflow in an existing one, making any change in a repository whose CONTRIBUTING.md points to this skill, or doing repository housekeeping.
license: MIT
compatibility: Any coding agent that can run shell commands. Needs git and Python 3.9+; applying GitHub settings needs the GitHub CLI (gh) with admin rights.
metadata:
  author: whayn
  version: "0.6.3"
  source: https://github.com/whayn/skills
---

# Repo Workflow

An issue/spec → branch → tests-first → verified PR → bot review + CI → owner-merge
workflow for GitHub projects maintained with coding agents.

- **Static project contract (`AGENTS.md`, `CONTRIBUTING.md`):** lives in each repository and defines its exact commands, architecture boundaries and conventions.
- **Operational playbook (this `SKILL.md`):** how to size changes, lock specifications before coding, verify honestly, triage bot reviews, keep the repository lean and hand off.
- **Review triage policy (`references/review-triage.md`):** read it at step 8 of every PR that receives bot reviews.
- **On demand:** `references/stacked-prs.md` (a PR based on another unmerged PR), `references/releases.md` (only on the owner's go-ahead), `references/pitfalls.md` (branch/title checks, CI polling, thread mechanics, resuming interrupted work).

The owner is assumed to work at the product level: they read issues, PR descriptions and triage summaries, not diffs. Everything the owner must decide is written for that level.
- **One-time bootstrap & GitHub settings (`references/bootstrap.md`):** read `references/bootstrap.md` only when scaffolding a repo, adopting this workflow, or updating branch protection / required checks / tag rulesets (`scripts/bootstrap_repo.py` and `scripts/apply_github_settings.py`, both dry-run first).

Don't use for: one-off scripts without a remote, or repositories whose owners run a different process (follow theirs).

## Authority

Defaults; a project may tighten them in its `AGENTS.md` "Project specifics".

| Agent may do without asking | Requires the owner's explicit approval |
| --- | --- |
| Create branches/worktrees, commit on feature branches | Merge any PR (`gh pr merge`) |
| Push feature branches, open draft or ready PRs | Tags, releases, deployments, package publishing |
| Trigger bot reviews, reply to and resolve its own review threads | Force-push a shared branch; anything on `main` after bootstrap |
| Open issues for follow-up work | Close an issue not resolved by a merged `Fixes #N` |
| Run `bootstrap_repo.py --dry-run` or `apply_github_settings.py` (dry run) | Overwrite files (`--force`) or mutate settings (`--apply`), secrets, app installs, visibility |

Finished work is pushed and opened as a PR. Unpublished local commits are not "done": nobody else can review them and CI never sees them.

## Proportional Ceremony

Scale ceremony to the blast radius of the change:

| Tier | Scope | Required Path |
| --- | --- | --- |
| **Fast-path** | Small docs, comments, typos, narrow config | Branch → local verification → PR → CI green → handoff (skip prior issue and `@codex review` on pure prose). |
| **Standard** | Features, bug fixes, refactors, CI/tooling | Spec/issue → worktree branch → failing test first → implementation → local verification → PR + bot reviews + CI → handoff. |
| **High-risk** | Parsers, schemas, state machines, concurrency, auth/security | Standard path + explicit invariants/property tests (or an independent review of the frozen diff) before handoff. |

## Change Lifecycle

1. **Sync and search.** `git fetch --prune`; fast-forward `main`; search open and closed issues/PRs. Done when `main` equals `origin/main` and duplicates are ruled out.
2. **Specify before coding (Input Gate).** For behavioral, schema or public-API changes, clarify ambiguities with the owner and freeze the spec in an issue (`bug: ...` / `feat: ...`) or `.notes/plans/` before writing code. Lead with **product behavior**: what the user sees, what must never happen to them, what it costs, and the reference design if one is being followed. Then problem, non-goals, inputs/outputs, edge cases and executable acceptance criteria. Invariants are for protecting real data (never corrupt, leak or silently drop it), not a substitute for describing the product: a spec made only of prohibitions gets optimized for rule compliance instead of the behavior the owner wanted. For contract-changing work (formats, validation rules, host behavior), post a design comment on the issue before code: the source facts it rests on (file paths verified against the current checkout), the proposal, numbered open questions with a stated leaning, and proposed acceptance criteria; wait for the owner's answers.
3. **Branch** `type/short-kebab` or `type/123-short-kebab` (lowercase letters, digits and hyphens only after the slash) from fresh `main`, in its own worktree (`.worktrees/<branch>`). Push with `git push -u origin HEAD` and confirm `git rev-parse --abbrev-ref @{u}` names the feature branch, not `origin/main`.
4. **Tests first.** Write the behavior or regression test, watch it fail for the expected reason (on the base revision for bugs), then implement. Never weaken assertions or mock the boundary being claimed.
5. **Commits** `type(scope): imperative description`, ≤72 chars, no trailing period (`feat fix docs test refactor perf build ci chore revert`; `!` + `BREAKING CHANGE:` footer for incompatible changes). No AI co-author trailers, model names, emoji or `[verified]` badges.
6. **Verify locally (Pre-PR Gate).** Run the project's lint, test and build commands from `CONTRIBUTING.md` on the clean, committed tree (`git status --porcelain` empty). Record exact commands and real output, including skips. If a failure looks environmental, rerun it on `main` in the same environment before blaming the environment.
7. **Open the PR** with the template: problem, changes, verification actually run, what was **not** run, risks/rollback. One problem per PR. Draft if incomplete. `Refs #N` links; `Fixes #N` only when it fully resolves the issue.
8. **Bot review (Review-Resolution Gate).** Trigger the reviewers the project uses: Sourcery reviews automatically; **always comment `@coderabbitai review` once the PR is ready** (CodeRabbit skips automatic review on small or new repositories and on non-default bases, and the explicit command overrides that); `@codex review` on substantive code and wait for actual findings (a reaction or request is not a review). Then triage every finding per `references/review-triage.md`, which is mandatory:
   - Sort each finding into fix (reproducible defect in the shipped path, fixed with a failing test first), decline (hypothetical, out of scope, contrary to the product goal, nitpick) or follow-up issue. Never fix what you cannot reproduce.
   - Reply in each thread (commit SHA and test name, or a one-line reason) and resolve it (mechanics: `references/pitfalls.md`).
   - Post **one triage comment** with each finding's bucket, action and plain-language impact ("If unfixed: <what the user sees>, <when>, <how likely>"). Escalate to the owner unclear cases and any finding declined despite user-visible harm. A reproducible break of a data-protection rule is always a fix, never "contrary to the product goal".
   - **One bot round per PR.** Re-request review only when a fix changed behavior. A review finding never adds a rule to `AGENTS.md` on its own.
   - Before handoff, an independent agent reviews the frozen diff **against the issue** (does it do what was specified, nothing more; do the tests prove it). That spec review outranks bot findings.
9. **CI** must pass on the final head. Editing the PR title or body reruns only `PR conventions`.
10. **Hand off.** Report, in product terms, what changed for the user, what is verified at which evidence level, what is not, and the review triage outcome; then that the PR is ready for the owner to squash-merge. When the owner delegates the merge, merge only with all checks green, zero unresolved threads and `mergeStateStatus` CLEAN, via `gh pr merge N --squash --match-head-commit <full sha>`. After merge: delete the branch and worktree, fast-forward `main`, update `HANDOFF.md` (current state and next acceptance step only), and open follow-up issues instead of burying them in PR comments. `Refs #N` never closes an issue: list the issues the PR fully implemented and propose closing them with a comment; keep umbrella issues open until their stated goal is met.

## Evidence Rules

- Distinguish unit tests, synthetic integration, installed-package checks and real external/provider behavior; passing one level does not establish the next.
- Performance claims (`perf`) need before/after measurements from a committed, reproducible benchmark, with dataset sizes and hardware stated.
- Agent, subagent and bot reports, and zero exit codes of piped commands, are claims; verify against the diff, artifacts and real exit codes.
- Never fabricate output. Report blocked checks as blocked in "What was not tested".

## Keeping the Repository Lean

Agent-maintained repositories drift toward more code, more tests and more rules, because each change adds and nothing removes. Counter it explicitly:

- **One shipped path.** When an implementation is superseded, schedule its deletion in an issue, with its tests, docs and settings. The shipped path must not depend on development or experimental code (enforce it with an import-boundary test). Check this before building on an existing module. Untangle in two PRs: first **split** (copy what the shipped path uses verbatim and confirm each copy is AST-identical to its original; add a boundary test that imports the shipped modules in a fresh `python -I` interpreter and fails on the base revision; prove behavior is preserved by running the full suite on a frozen head and on base with the same harness and diffing the sorted FAILED/ERROR sets), then **delete**.
- **Stop work on code being replaced.** Close (as not planned) issues and draft PRs that optimize or harden code scheduled for deletion.
- **Rules need evidence.** Add an `AGENTS.md` rule only after repeated real failures, and name them in the PR. When code is deleted, delete the rules that only applied to it. Rules state product behavior and data protection, not one reviewer's edge case.
- **Watch the ratios.** Tests and docs growing much faster than source, many documents per feature, or several engines/implementations of one feature are signals to stop and consolidate, not progress. Raise it with the owner.
- **Workspace hygiene.** Remove merged worktrees, scratch copies, virtualenvs and proof artifacts from the checkout; they mislead later agents.

## Documentation

- No version number in the README title; versions live on the releases page.
- The README leads with the product: what it does, install, status/limitations link, then a short list linking development internals. Move internal detail into `docs/` verbatim (check the moved block is byte-identical apart from link rewrites, and grep for pointers to the old README sections) rather than deleting it.

## Agent Topology & Inner-Loop Skills

Default to one capable agent per coherent change. Delegate only for independent components, broad parallel exploration, or an independent review of a frozen diff; workers get bounded file ownership and acceptance criteria, and do not commit, push or redesign.

This skill owns the outer repository lifecycle. Developer tooling and inner-loop methodologies (brainstorming/spec design, strict TDD, systematic debugging, property-based testing, code review) live in composable skills installed in the user's agent environment, not hardcoded in `AGENTS.md`:
- When those skills are installed, invoke them at **Step 2** (spec/planning), **Step 4** (TDD), **Step 6** (debugging) and **Step 8** (independent spec review).
- Even when no separate skill is installed, the Input Gate, Pre-PR Gate and Review-Resolution Gate above remain mandatory.

## Maintaining This Skill

Source: `https://github.com/whayn/skills` (`skills/repo-workflow`). Change the source through that repository's PR workflow; when a lesson must apply at once, patch the installed copy too and open the source PR in the same session, keeping the wordings equivalent, so an update never drops it. Rationale and sources: `references/rationale.md`. Review triage: `references/review-triage.md`. Stacked PRs, releases and pitfalls: `references/stacked-prs.md`, `references/releases.md`, `references/pitfalls.md`. Bootstrap and settings reference: `references/bootstrap.md`.
