# Step by Step Guide Through CRS release

Let's use as an example here the release semantic version `4.2.0`.

## Preparation

👉 Send communications on internal channels when you start the release process. This should signal a merge freeze, so you can work without interruptions. Nobody outside the Release Master is allowed to merge during the merge freeze period. 👈

- Send this text in the `#coreruleset-devs` channel in slack:  "👉 Started releasing v4.2.0 - Please do not merge anything until I say the sky is clear again". The release will involve approvals, so better to let the team know.
- all [changes have proper tags for the release](https://github.com/coreruleset/coreruleset/pulls?q=is%3Apr+is%3Amerged+sort%3Acreated-desc). If there are PRs without tags, add them.
  - to get the latest release date, use: `git log --tags --simplify-by-decoration --pretty="format:%ci %d" | grep '(tag: v' | head -1 | cut -f1 -d' '` and look at the last release tag date.
  - then use that date to list merged PRs using: `https://github.com/coreruleset/coreruleset/pulls?q=is%3Apr+merged%3A>2026-05-04` (replace the date from the previous step)
  - One liner: `printf "https://github.com/coreruleset/coreruleset/pulls?q=is%%3Apr+merged%%3A>%s\n" $(git log --tags --simplify-by-decoration --pretty="format:%ci %d" | grep '(tag: v' | head -1 | cut -f1 -d' ')`

## Release

1. Create a new branch for the release. Will contain all the changes needed for releasing. Name the branch `release/v4.2.0`.
2. Simulate creating a new release [here](https://github.com/coreruleset/coreruleset/releases/new), use the "Generate Release Notes" and use as base the previous release. Update `CHANGES.md` file with the content from the generated release notes. Add the version as h3 title, and the date of the release.
* ⭐ Important changes
* 🆕 New functionality and detections
* 📝 Stuff without impact on rules like docs and tools
3. Check if `SPONSORS.md` file is still current
4. Check if `SECURITY.md` file points to latest security policy version, in the latest branch. Check also if the security policy must be updated with the new supported version, and remove the oldest one. For v4, the last supported until we release an LTS will be the one you are releasing now.
5. Add new contributors to `CONTRIBUTORS.md` sorted by last name, or username if the real name is unknown (e.g. `git shortlog -s v4.2.0..main`) Go to new contributors' GitHub profile pages and see if they have a real name. [This must be automated]
6. Update copyright year and version in all the files. 
```
crs-toolchain chore update-copyright -y 2024 -v 4.2.0
```
* Always do a `git diff` before you push and look for anomalies.
7. Commit your changes and push the new branch. Create PR for the new branch and look for approvals (tag: `core-developers` group). Add labels to the PR: `release:ignore` (so it won't come listed in the next release notes), and `release` (so we can find all release PRs).
8. After merging the branch `release/v4.2.0` to main, create an annotated tag for the next release. Use `git tag -a -s "chore: release v4.2.0"` for the new annotated tag. Push the tag afterwards! `git push --tags`
9. Perform the [release from the github interface](https://github.com/coreruleset/coreruleset/releases/new). Select the tag created the previous step.
10. Publishing the release runs the `Attest release artifacts` workflow (`.github/workflows/attest-release.yaml`). It builds the "minimal" archives (only the rules and plugins files, for people who want a smaller version of the CRS), attaches them to the release, and attests the build provenance of all four archives. Check that the workflow passed and that `coreruleset-X.Y.Z-minimal.zip` and `.tar.gz` are attached. Never rebuild or re-upload these archives: different bytes break their attestation.
11. Sign the release using GPG with [`sign-crs-release-minimal.sh`](https://gist.github.com/fzipi/2d58181f2b5d9d627c256e397850ce92) (needs the `gh` cli tool and the CRS key): `./sign-crs-release-minimal.sh X.Y.Z`. When the release already has the minimal archives, it downloads them, verifies the attestations, signs the four archives and uploads only the `.asc` files. On a release without them (an LTS branch without the attest workflow), it builds and uploads the minimal archives first.
12. Check the result: download one archive and its `.asc` from the release and run `gpg --verify` and `gh attestation verify <file> --repo coreruleset/coreruleset`.
13. Post release: updating text in files to have the new `-dev` version.
  - pull main branch and create a new branch `post-release/v4.3.0-dev`
  - Perform step 6. again, with the updated dev release version. E.g. `crs-toolchain chore update-copyright -y 2024 -v 4.3.0-dev`
  - repeat step 7. for the new branch, now using the label `post-release` instead of `release`. Keep the `release:ignore`.
14. Now after merging the release version dev, main is open for merges again.

### Automated signing process 🆕 

- Use [`sign-crs-release-minimal.sh`](https://gist.github.com/fzipi/2d58181f2b5d9d627c256e397850ce92) (step 11). Don't use the older `sign-crs-release.sh` gist: it signs minimal archives it builds itself, and those signatures don't match the minimal archives attached by the workflow.

### Manual signing process

* [Sign the zip and tar.gz files with the CRS PGP private key](https://wiki.debian.org/Creating%20signed%20GitHub%20releases). The project leads have the PGP keypair, if someone else is doing the release then ask for the keypair via a secure channel (e.g. WhatsApp, Signal) 

```sh
gpg --armor --detach-sign coreruleset-3.3.0.zip
gpg --armor --detach-sign coreruleset-3.3.0.tar.gz
gpg --armor --detach-sign coreruleset-3.3.0-minimal.zip      # the ones downloaded from the release
gpg --armor --detach-sign coreruleset-3.3.0-minimal.tar.gz
```

* "Edit" the release on GitHub. Attach the PGP signatures by dropping them on the upload field:

- coreruleset-4.0.0-rc1.zip.asc
- coreruleset-4.0.0-rc1.tar.gz.asc
- coreruleset-4.0.0-rc1-minimal.zip.asc
- coreruleset-4.0.0-rc1-minimal.tar.gz.asc

# Quality assurance before publishing

* Download the zip file from GitHub and run and test it locally (using Docker + Go-FTW) and ideally install it on a real Apache and Nginx webserver to ensure that the release is viable and does not contain fatal errors. **If a fatal error happens, abort and delete the release from GitHub.** [This must be automated]
* The zipfile can be downloaded by adding `zipball` as prefix in the url. Example: `https://github.com/coreruleset/coreruleset/zipball/v3.3/master` will generate a zipfile from the `v3.3/master` branch.
* Sandbox should be updated to have this release so that all of our developers can mess around with it.

In case of release candidates:

* **TODO: we currently do not do enough testing.**
* Testers should install the new version on some sites and watch for showstoppers, such as fatal errors or unacceptable false positives. 
** @lifeforms has some servers such as coreruleset.org and some close customers who will accept some instability in return for getting the latest protection. But all running in PL2.
** @airween can run the webserver with releases in PL4.
** Ideally get some commitments from multiple people that they will run the new version. 
* Give the testing a month, so that there is time for our developers to react to errors, false positives, etc. This development should go on in the dev branch of the version to be released.

## Doing multiple version releases at once?

Ensure that you make the GitHub releases in order from _oldest version_ (ex. 3.1) to _newest version_ (ex. 3.3). Then, the newest version will be shown by GitHub as the "latest release" on the repository page.

If you have made a mistake, you can still edit any release and select it as the "Latest release".

## Backporting

In case of security backports, we can only go by commits. The PRs that need to be backported, need to be inspected to generate a list of commit hashes.

Then these commit hashes must be backported one-by-one in chronological order (to minimize risk of merge conflicts).

Go to the old dev branch and do: `git cherry-pick -x abcdef` replacing this by the commit hash. If there is a PR that has more than one commit, you can use the range syntax on cherry-pick: `git cherry-pick <start>..<end>`.

⚠️ If you are cherry picking from future or previous versions, changes might be necessary to preserve the major release you are targeting. E.g. changes in the crs version, or changes in a variable name, most notably the anomaly scoring rename from v4.x -> v3.x.

Then test and push the old release.

## After releasing

👉 RenovateBot will take care of these below.

We need to update also:
- [CRS website](https://github.com/coreruleset/website/blob/main/config/_default/params.yaml#L16) (update both `latest_major_version` and `prev_major_version` as needed)
- [OWASP webpage](https://github.com/OWASP/www-project-modsecurity-core-rule-set/blob/master/info.md?plain=1#L8) (update with new version: update both the link and the link text)
- The [CRS container](https://github.com/coreruleset/modsecurity-crs-docker). Easiest way is to trigger a [Renovate Run](https://github.com/coreruleset/modsecurity-crs-docker/issues/240)
- The sandbox (after the previous step is done)

## Publications and announcements

* CRS website: Publish blog post (use the last release blog post as a template)
* Inform sponsors (@dune73)
* Announce blog post on OWASP #coreruleset slack channel
* Announce blog post on OWASP #project-modsecurity slack channel
* Announce blog post on Twitter with CRS account (may require 2FA to log in: speak to Alessandro and/or @dune73 for help)
* Announce blog post on LinkedIn with CRS account
* Ask for retweets via the OWASP #amplify slack channel
* Send release message to CRS mailing list: modsecurity-core-rule-set-project@owasp.org (typically just a plain text copy of the release blog post)
* Cross-post release message to ModSecurity mailing list: mod-security-users@lists.sourceforge.net