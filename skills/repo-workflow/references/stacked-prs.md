# Stacked PRs

When a later stage depends on an unmerged PR, branch from it and open the PR with
that branch as base; say "stacked on #N, review that first" in the body.

1. **CI and bots.** CI triggered only by `pull_request` to `main` does not run on a
   stacked PR: dispatch the workflow on the head (`gh workflow run ci.yml --ref
   <branch>`) and link the run, with its head SHA, in a PR comment. Re-dispatch
   after every new head. CodeRabbit skips non-default bases until retargeted.
2. **Merging the base.** On owner approval: `gh pr merge N --squash
   --match-head-commit <sha>` (refuses if the head moved). With branch
   auto-deletion GitHub retargets dependents to `main`; confirm `baseRefName`.
3. **Collapse the dependent's diff.** Its branch still carries the base's
   pre-squash commits, so the PR shows both changes. If `git rev-parse
   origin/main^{tree}` equals the merged base head's tree and that head is an
   ancestor of the branch, run `git merge -s ours origin/main`, assert
   `HEAD^{tree}` is unchanged, and push (fast-forward, no force-push). Otherwise
   merge `main` normally and resolve. Check that `git diff --stat
   origin/main...HEAD` lists only the dependent change.
4. Request `@coderabbitai review` and re-request other reviews on the new head
   (still one triage round for the dependent change).
