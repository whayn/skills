# Review triage

Bots review the diff, not the product. Each finding is locally plausible, so
handling them one at a time with no filter turns every PR into a guard, a test, a
doc line and a new rule, whether or not the case can happen. The PR's agent
triages findings against the product goal; the owner decides only what the triage
escalates.

## Buckets

| Bucket | Action |
| --- | --- |
| Defect in the shipped path, reproducible | Failing test first, fix, reply with commit SHA and test name, resolve |
| Hypothetical edge case or extra hardening | Decline with a one-line reason (why it cannot happen, or why the impact is acceptable), resolve |
| Code that is development-only or scheduled for deletion | Decline as out of scope, resolve |
| Contrary to the product goal (e.g. fail closed where the spec says degrade) | Decline citing the spec/issue, resolve. Never for data-protection rules (see below) |
| Style or nitpick | Fix only if trivial and inside the diff; otherwise decline |
| Real, but needs a larger change | Open an issue, link it in the thread, resolve; never grow this PR for it |

The product-goal and hypothetical buckets never decline a finding that a
data-protection rule of the project (losing, corrupting or leaking data, ignoring a
user's data restriction) is broken: if it reproduces, it is a shipped-path defect.

A finding is a claim. Reproduce it (a failing test, a command, a `path:line` read
of the current head) before fixing; a finding you cannot reproduce is declined
with what you checked.

## Triage comment

One comment on the PR after the triage, one line per finding:

```text
- [fix] <short title> — <commit> / <test>. If unfixed: <what the user sees>, <when>, <how likely>.
- [decline: hypothetical] <short title> — <reason>. If unfixed: <impact>.
- [issue #N] <short title> — <why later>. If unfixed: <impact>.
```

The impact sentence is written for an owner who does not read code. If you cannot
write it, the finding probably does not matter; say so. Escalate (mention the
owner) only when the action is unclear, or when the impact names user-visible
harm you chose not to fix.

## Limits

- One bot round per PR. Re-request review only after a fix that changed behavior,
  not after declines or trivial fixes. New findings raised on fix commits are
  triaged the same way; only shipped-path defects reopen work.
- When successive findings flag the same rule at different sites, fix the class in
  one pass (search every path that handles that data) rather than per finding.
- A review finding never adds or tightens an `AGENTS.md` rule by itself. Rules need
  repeated real failures, named in the PR that adds them.
- A bot that hit a usage limit did not review: report it as not run.

## Spec review

Before handoff, an independent agent (not the author) reviews the frozen diff
against the issue: does it implement the specified behavior, nothing more, and do
the tests prove the acceptance criteria? It reports at the product level. When it
disagrees with a bot, the spec review wins; when it finds the spec itself wrong,
that goes to the owner.

## Tuning the bots

Fewer, configured reviewers beat several default ones. Give them the product goal
and scope in the repository's review configuration and in `AGENTS.md` "Code
Review Rules" (which Codex reads): what is shipped, what is out of scope, which
behaviors are intentional.
