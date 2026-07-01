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

3. Create a release branch:

   ```bash
   git checkout lts/v4.25.x
   git pull origin lts/v4.25.x
   git checkout -b release/v4.25.N
   ```

4. Update `CHANGES.md` with the changes included in this release. Use a concise format:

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
