# Releases

Only on the owner's explicit go-ahead ("release if ready" means: judge readiness,
fix gaps first, then release).

1. **Audit readiness against the contract**, item by item, in the code and the
   real host or environment, not against PR descriptions. Each acceptance item
   needs evidence at the level it claims (real-provider items need a real run).
   Close gaps with a normal PR before releasing; state any agreed deviation in the
   closing comment.
2. **Release-prep PR:** version in every manifest, README/SECURITY wording,
   limitations, compatibility (exact host builds tested vs the CI pin), migrations
   and rollback. Check that every rollback command exists (`<cli> <cmd> --help`).
3. **Verify the exact release commit:** CI green on that SHA on `main`, plus an
   install of that exact SHA through the documented install path.
4. **Tag and release:** `gh release create <tag> --target <full sha> --prerelease
   --notes-file <notes>` for unstable releases. Tag rulesets usually forbid moving
   or deleting release tags: a mistake means a new patch tag, so step 3 comes
   first. Attach artifacts only if they are a supported install path.
5. **Close the issue** with a comment mapping each contract/acceptance item to its
   evidence, the reviews that actually ran, and follow-up issues.
