# LTS Release Procedure Addendum

This document supplements the [main Release Procedure](https://github.com/coreruleset/coreruleset/wiki/Release-Procedure) with specific steps for releasing CRS v4.25.x LTS point releases. The LTS release process is deliberately simpler than a full release to minimize maintenance burden.

## Prerequisites

- All backport PRs labeled `backport:lts-4.25` have been cherry-picked and merged to `lts/v4.25.x`.
- The full regression test suite passes on the `lts/v4.25.x` branch for all CI matrix targets.
- At least one core developer has reviewed the cumulative diff since the last LTS point release.

## Initial Setup (One-Time, at v4.25.0 Fork)

These steps are performed exactly once when the LTS branch is created:

1. **Create the branch**: From the `v4.25.0` release tag on `main`, create the `lts/v4.25.x` branch.

   ```bash
   git checkout v4.25.0
   git checkout -b lts/v4.25.x
   ```

2. **Update version strings**: Update the version in all rule files to `4.25.1-dev`:

   ```bash
   crs-toolchain chore update-copyright -y $(date +%Y) -v 4.25.1-dev
   ```

3. **Update CI workflow triggers**: Add `lts/v4.25.x` to the branch list in `.github/workflows/test.yml`:

   ```yaml
   branches:
     - main
     - lts/v4.25.x
   ```

4. **Pin CI dependencies**: Verify and pin the go-ftw version, Docker image tags, and GitHub Actions versions to the versions current at fork time. These should not be updated unless strictly necessary.

5. **Update SECURITY.md**: On both `main` and `lts/v4.25.x`, update the supported versions table to reflect the LTS status.

6. **Commit and push**:

   ```bash
   git add -A
   git commit -m "chore: initialize lts/v4.25.x branch"
   git push origin lts/v4.25.x
   ```

7. **Protect the branch**: Configure branch protection rules on GitHub for `lts/v4.25.x`:
   - Require PR reviews (at least 1 approval).
   - Require status checks to pass.
   - Do not allow force pushes.

## Incremental Cherry-Pick Workflow (Between Releases)

Rather than waiting until a release is being cut to backport everything labeled `backport:lts-4.25.N` at once, cherry-pick each PR directly into `lts/v4.25.x` as soon as it merges to `main` and is labeled — one small, independent PR per backport. Batching many backports together right before a release compounds exactly the conflict risk this section exists to avoid: the longer a cherry-pick waits, the further `main` and `lts/v4.25.x` have drifted, and stacking several PRs' appended tests into the same YAML files at once produces tangled `test_id` collisions that are much harder to reason about than one at a time. Doing it incrementally keeps each conflict small and isolated, and keeps the branch continuously release-ready instead of requiring a scramble right before a release or when an urgent out-of-band security fix is needed.

**`release/vX.Y.Z` branches are reserved for the actual release cut** (see "Prepare the Release" below) — never use that naming for an individual incremental backport, since it collides with the release-branch convention.

**Never name an incremental backport branch under `lts/**` either.** A repository ruleset ("LTS releases") requires the two regression status checks to already be recorded for a commit before it can become the tip of any `refs/heads/lts/**` branch — including on first creation. A brand-new commit has never had CI run against it in any context, so pushing (or renaming into) a fresh `lts/v4.25.x-backport-...`-style branch is rejected outright (`GH013` / "repository rule violations"). Use the **`lts-backport/<PR#>`** prefix instead (`<PR#>` is the original PR number on `main`, e.g. `lts-backport/4713`) — a different top-level path segment, so the ruleset (which only matches `lts/**`) doesn't apply, and the branch can be created and pushed immediately.

### Label conventions

- `backport:lts-4.25.N` — applied to the **original PR on `main`** to mark it as queued for backporting. This is the to-do label; do not reuse it on the backport PR itself.
- `backport:release-lts-4.25.x` — applied to **each individual backport PR** that merges the fix directly into `lts/v4.25.x`.
- `release:ignore` — also applied to **each individual backport PR**. Without it, the backport PR gets picked up as an unreleased change against `main` (since it's a merged PR that was never itself merged to `main`) and ends up listed in `main`'s own release notes/changelog generation, even though it's LTS-only content that's already covered by the LTS release's own `CHANGES.md` entry.

### Steps, per backport

1. **Create a dedicated branch off the current LTS tip**, named `lts-backport/<PR#>`:

   ```bash
   git checkout lts/v4.25.x
   git pull origin lts/v4.25.x
   git checkout -b lts-backport/<PR#>
   ```

2. **Cherry-pick the merged PR's commit(s)**:

   ```bash
   git cherry-pick -n <commit-sha>
   ```

3. **Resolve conflicts by intent, not by line.** The two shapes to expect:
   - **Generated-regex conflicts** (`.ra` files and their compiled `rules/*.conf` output): never hand-merge two conflicting regex strings. If the LTS branch's `.ra` file has diverged from `main`'s — e.g. it predates an unrelated formatting/refactor PR that was never itself backported — re-derive the *equivalent* fix directly against the LTS branch's own `.ra` structure instead of pulling in the unrelated refactor just to make the cherry-pick apply cleanly. Then run `crs-toolchain regex compare <id>` to see the diff, `crs-toolchain regex update <id>` to regenerate, and `crs-toolchain regex compare <id>` again to confirm it now matches.
   - **Test file `test_id` collisions**: keep the LTS-only tests first, append the incoming ones, then run `crs-toolchain util renumber-tests <id>` to close any gaps or renumber into a clean sequence.

4. **Verify before pushing**:
   - Revert the fix in the working tree and confirm the newly-merged tests fail; reinstate and confirm they pass. This proves the backport actually changes behavior on this branch, not just that the diff applied cleanly.
   - Run the full regression suite for the affected rule family — shared `.ra` includes can affect sibling rules.
   - Run the CI-pinned `crs-linter` against **both** the unmodified LTS baseline and the branch with the cherry-pick applied, and diff the `::error` lines. The bar is "no new errors," not "zero errors" — LTS branches carry pre-existing, unrelated lint deviations.

5. **Add the `CHANGES.md` entry for this backport in the same commit/PR**, not at release-cut time. Append to (or create, if this is the first backport this cycle) the `### v4.25.N - YYYY-MM-DD` section for the upcoming point release, with the date left as a literal `YYYY-MM-DD` placeholder until the release is actually cut. This spreads the changelog-writing work across the whole cycle instead of requiring someone to reconstruct it from a cherry-pick log right before release.

6. **Push and open a PR**: `lts-backport/<PR#>` targeting `lts/v4.25.x` directly, labeled `backport:release-lts-4.25.x` **and** `release:ignore`. Once merged, delete the branch — it's single-use, not reused across backports.

By the time an actual release is ready to cut, `lts/v4.25.x` already has every accumulated backport merged in directly, and `CHANGES.md` already has accurate entries for the cycle — "Prepare the Release" below only needs to fill in the date and bump the version, not reconstruct any of it.

**Never rename a branch that has an open PR against it, for any reason** (fixing a typo, matching a naming convention, anything) — GitHub's branch-rename API closes the PR instead of repointing it to the new name, discarding no data but forcing you to recreate the PR (same title/body/labels/reviewers, new number) from the renamed branch. If a backport branch is misnamed, either live with it for that one backport or accept the PR-recreation churn; don't assume the rename will follow through.

## LTS Point Release Procedure (Recurring)

For each LTS point release (v4.25.1, v4.25.2, ...):

### 1. Prepare the Release
<!-- fzipi: added shell and link for easy access -->
1. Ensure all pending cherry-picks from labeled PRs (`backport:lts-4.25.1`) have been applied and merged.\
    Shell:
    ```bash
    gh search prs --repo coreruleset --owner coreruleset --label backport:lts-4.25.1 --state open
    ```
    Website: [backport PRs](https://github.com/coreruleset/coreruleset/pulls?q=is%3Apr+label%3A%22backport%3Alts-4.25.1%22+is%3Aopen)

2. Review the cumulative changes since the last LTS release:

   ```bash
   git log --oneline v4.25.N-1..lts/v4.25.x
   ```

   where `N-1` is the previous point release number. Verify that every commit falls within the backport policy.

3. Create a release branch (this is the one place `release/vX.Y.Z` naming is used — see the note in [Incremental Cherry-Pick Workflow](#incremental-cherry-pick-workflow-between-releases) above):

   ```bash
   git checkout lts/v4.25.x
   git pull origin lts/v4.25.x
   git checkout -b release/v4.25.N
   ```

4. Update `CHANGES.md` with the changes included in this release. **If entries were already added incrementally per backport** (the normal case — each backport PR adds its own entry directly on `lts/v4.25.x`), this is just filling in the actual date on the `### v4.25.N - YYYY-MM-DD` heading and doing a final read-through, not writing it from scratch. Otherwise, reconstruct it from the cherry-pick log using this concise format:

   ```markdown
   ### v4.25.N - YYYY-MM-DD

   #### Security Fixes
   - Backport fix for [advisory ID] via [rule/change description] (Author, cherry-pick of #NNNN)

   #### Bug Fixes
   - [Description] (Author, cherry-pick of #NNNN)
   ```

5. Update the version in all rule files:

   ```bash
   crs-toolchain chore update-copyright -y $(date +%Y) -v 4.25.N
   ```

6. Do a `git diff` and review for anomalies. Commit the changes.

7. Create a PR from `release/v4.25.N` targeting `lts/v4.25.x`. Add labels: `release` and `release:ignore`.

8. Get at least one core developer approval.

### 2. Tag and Release

1. Merge the release PR to `lts/v4.25.x`.

2. Create an annotated, signed tag:

   ```bash
   git checkout lts/v4.25.x
   git pull origin lts/v4.25.x
   git tag -a -s v4.25.N -m "chore: release v4.25.N"
   git push --tags
   ```

3. Create the GitHub release from the tag:
   - Title: `v4.25.N (LTS)`
   - Mark as "Latest" only for the LTS line (do **not** mark as the overall latest release if a newer stable version exists).
   - Attach the minimal release files (rules + plugins).

4. Sign the release archives:

   ```bash
   # Use the release signing gist:
   # https://gist.github.com/fzipi/2d58181f2b5d9d627c256e397850ce92
   ```

5. Verify the release locally:
   - Download the archive from GitHub.
   - Run the regression tests against it using Docker + go-ftw.

### 3. Post-Release
<!-- fzipi: I don't think this is necessary. We can go from N to N+1 directly. -->
1. Update the version to the next dev version:

   ```bash
   git checkout lts/v4.25.x
   crs-toolchain chore update-copyright -y $(date +%Y) -v 4.25.N+1
   ```

   Commit and push as a post-release PR with labels `post-release` and `release:ignore`.

2. Update SECURITY.md on `main` if needed (e.g., to reflect the new latest LTS point release).

3. **Docker containers**: Trigger builds for:
   - `modsecurity-crs-docker` with tags `4.25-lts` and `4.25.N-lts`
   - `coraza-crs-docker` with equivalent tags

4. **Announcements**:
   - Blog post on coreruleset.org (for quarterly releases; for security-only out-of-band releases, a shorter security advisory post is sufficient).
   - Tweet/post from the CRS account.
   - Email to modsecurity-core-rule-set-project@owasp.org mailing list.
   - Cross-post to mod-security-users@lists.sourceforge.net.

### 4. Out-of-Band Security Releases

For security fixes that cannot wait for the next quarterly release:

1. Follow the same procedure as above, but:
   - The release contains **only** the security fix and any minimal dependencies.
   - The blog post is a security advisory, not a full release announcement.
   - The announcement explicitly states that this is a security release and users should upgrade immediately.

2. If the security fix also applies to `main`, ensure it is merged to `main` **first** (or simultaneously), then cherry-picked to `lts/v4.25.x`.

## What Is NOT Done for LTS Releases

The following steps from the main release procedure are **skipped** for LTS point releases to reduce overhead:

- **Contributor scraping**: No `git shortlog` or CONTRIBUTORS.md updates on the LTS branch (contributors are credited on `main`).
- **Generate Release Notes**: Do not use GitHub's "Generate Release Notes" button. Write the CHANGES.md entry manually based on the cherry-pick log.
- **Testing period**: LTS backports have already been tested on `main` and re-tested via CI on the LTS branch. No additional multi-week testing period is required unless the backport involved non-trivial adaptation.
- **CRS Sandbox deployment**: The CRS Sandbox tracks `main`. LTS releases are not deployed to the Sandbox.

## Schedule

| Release Type | Cadence | Scope |
|---|---|---|
| Quarterly LTS | Every 3 months | All accumulated backports |
| Out-of-band LTS | As needed | Security fixes only |

## End of Life

When the LTS reaches its EOL date (published in SECURITY.md):

1. Publish a final blog post announcing EOL.
2. Update SECURITY.md on `main` to mark v4.25.x as unsupported.
3. Archive the `lts/v4.25.x` branch (do not delete; mark as read-only via branch protection).
4. Close any remaining open issues or PRs targeting the LTS branch.
