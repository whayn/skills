# Day-to-day Pitfalls

Setup and settings pitfalls are in `bootstrap.md`.

- **Branch names allow only lowercase letters, digits and hyphens after the
  slash.** Write versions as `chore/release-v0-2-0`; a dot fails the conventions
  check. Renaming a PR's head branch afterwards closes the PR, so a replacement PR
  is needed.
- **PR titles are checked at 72 characters**, and the squash subject is the title
  plus ` (#N)`: keep the title short enough for both.
- **A merge refused because required checks are in progress** after a title/body
  edit means the edit restarted a check on the same head; wait for it, then merge
  with the full head SHA.
- **Poll CI in short calls** (`sleep` of a few minutes, then `gh pr checks N`)
  rather than one long blocking loop that can outlive the agent's command timeout.
- **Review thread mechanics.** Reply with GraphQL
  `addPullRequestReviewThreadReply` and resolve with `resolveReviewThread`; thread
  ids (`PRRT_...`) come from `pullRequest.reviewThreads`. REST replies take the
  numeric review-comment id instead. Bots skip draft PRs (CodeRabbit posts only a
  "draft not reviewed" notice); request reviews explicitly if the owner wants them
  on drafts. CodeRabbit also skips automatic review below its repository-size
  threshold ("Review skipped" status): comment `@coderabbitai review` on every
  ready PR rather than waiting for it.
- **A branch tracking `origin/main`** (created with `git branch x origin/main`) can
  push to the wrong place. Always `git push -u origin HEAD` from the branch.
- **Upstream issues for a dependency's gap** found while integrating: search the
  upstream tracker with several phrasings first, re-check every cited `path:line`
  against upstream `main` (`gh api repos/O/R/contents/<path>`), not only the
  locally installed build, and fill the upstream issue template. State the
  version observed and that `main` still has it.
- **Resuming after an interrupted turn:** inspect remote state first (`git branch
  -vv`, `gh pr list --state all`, `gh issue list`, review threads, runs on each
  head). A cut-off run may already have pushed, opened PRs or answered threads;
  verify that work instead of redoing it.
- **Local toolchains differ from CI pins.** Compare a suspicious failure against
  `main` in the same environment before attributing it to the change.
