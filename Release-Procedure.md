# Step by Step Guide Through CRS release

Let's use as an example here the release semantic version `4.2.0`.

## Preparation

👉 Send communications on internal channels when you start the release process. This should signal a merge freeze, so you can work without interruptions 👈

- Send this text in the `#coreruleset-devs` channel in slack: `Started releasing v4.2.0`. The release will involve approvals, so better to let the team know.
- all [changelog changes are merged](https://github.com/coreruleset/coreruleset/pulls?q=is%3Apr+%22chore%3A+changelog+updates%22+in%3Atitle+is%3Aopen). If needed, run https://github.com/coreruleset/coreruleset/actions/workflows/update-changelog.yaml workflow.
- 

## Release

1. Create a new branch for the release. Will contain all the changes needed for releasing. Name the branch `release/v4.2.0`.
2. Update `CHANGES.md` file with the content in `.changes-pending.md`. Add the version as h3 title, and the date of the release.
* ⭐ Important changes
* 🆕 New functionality and detections
* 📝 Stuff without impact on rules like docs and tools
* 🧹 Clean the `.changes-pending.md` file afterwards: `truncate -s 0 .changes-pending.md`
3. Check if `SPONSORS.md` file is still current
4. Check if `SECURITY.md` file points to latest security policy version, in the latest branch. Check also if the security policy must be updated with the new supported version, and remove the oldest one.
5. Add new contributors to `CONTRIBUTORS.md` sorted by last name, or username if the real name is unknown (e.g. `git shortlog -s v4.2.0..main`) Go to new contributors' GitHub profile pages and see if they have a real name. [This must be automated]
6. [Update copyright year and version in all the files. 
  - [AUTOMATED] This can be done automatically using `crs-toolchain`:
```
crs-toolchain chore update-copyright -y 2024 -v 4.2.0
```
  - [MANUAL] Update content in files:
    - the copyright year in the LICENSE file by hand
    - `tx.crs_setup_version` in the `crs-setup.conf.example` file to match the release
    - all the `rules/*.conf{.example}` files
* Always do a `git diff` before you push and look for anomalies.
7. Commit your changes and push the new branch. Create PR for the new branch and look for approvals.
8. After merging the branch `release/v4.2.0` to main you can do the release
  - perform the [release from the github interface](https://github.com/coreruleset/coreruleset/releases/new).
9. Sign the release using GPG. There is a script for that in [this gist](https://gist.github.com/fzipi/c7a8a32f782d254b50dc17a1e9089420): confirm you have the `gh` cli tool, run.
9. Post release
  - after the release, we need to change main to have the new dev release number. so we rename in main to `v4.2.1-dev`. Perform step 6. again, but with the updated dev release number. Call your branch `post-release/v4.2.1-dev`.
  - 💡 You can create both `release/...` and `post-release/...` branches at the same time from main. Then after merging the `release` branch to main you will have conflicts in the `post-release` one (of course, you changed the same). You can rebase the `post-release` branch by using `git rebase -X theirs main` (yes, `theirs` is _your_ branch in this case)
  - repeat step 7. for the new branch

## New branch (obsolete)

👉 We use `main` branch now.

Here we are assuming that we are creating a major release for v3.2, and moving development to v3.3.

* ~ Create a new branch `v3.2/main` forked off v3.2/dev. Bug fixes will go here.~ Not needed. We use `main` now for development.
* ~Create a new branch `v3.3/dev` forked off v3.2/dev. New development will continue here.~ Not needed.
* **Work on the `main` branch from now on**, and ensure that the versions are new here as well.
* In `crs-setup.conf.example` (tx.crs_setup_version), update CRS version to next version `xyz` (y=y+1)
* In `CONTRIBUTING.MD`, update CRS version to next version `vx.y/dev` (see the line: "Base any changes on the latest dev branch (e.g., `v3.4/dev`)."
* In rules, update CRS version to next version `x.y.z-dev` (usually y=y+1 unless major version change), using [change-version python script by airween](https://github.com/coreruleset/coreruleset/tree/v3.4/dev/util/change-version)
```
python3 -m pip install --user --upgrade msc_pyparser
cd util/change-version
./change-version.py "../../rules/*.conf" ../../rules/ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
./change-version.py "../../rules/*.conf.example" ../../rules/ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
./change-version.py "../../crs-setup.conf.example" ../../ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
```
* ~In [GitHub branches settings](https://github.com/coreruleset/coreruleset/settings/branches), set the new dev branch as the default branch.~
* ~In [GitHub branches settings](https://github.com/coreruleset/coreruleset/settings/branches), add the same protections to the new branch as the old branch.~
* ~In `.github/workflows/nightly.yml`, change the nightly builds to use the new branch: `commit: v3.4/dev`~ Not needed anymore.
* Always do a `git diff` before you push and look for anomalies.
* [later] If base branch was moved, you should update all PRs in the list to be against the new dev branch.

## (Old) Release (RC or final)

* [Create a new release draft](https://github.com/coreruleset/coreruleset/releases/new). 
* Create a new Tag: Use format `v3.2.0-rc1` for a release candidate or `v3.2.0` for final; always use three digits.
* The Tag must be created from the branch for development, normally `main`.
* Release title: v3.2.0-rc1
* Write: This is the OWASP CRS version 3.2 RC1. **In case there is really important news, such as dependency on a new ModSecurity/Coraza version, then please add a blurb about this in the release description.** [See for instance this one](https://github.com/coreruleset/coreruleset/releases/tag/v3.3.4)
* In case of a RC, enable the 'pre-release' checkbox.
* Press Publish on the release; GitHub will automatically create .tar.gz and .zip files of the source and add it to the release.
* Now you need to GPG sign the release next.

### Automated signing process 🆕 

Use https://gist.github.com/fzipi/c7a8a32f782d254b50dc17a1e9089420

### Manual signing process

* [Sign the zip and tar.gz files with the CRS PGP private key](https://wiki.debian.org/Creating%20signed%20GitHub%20releases). The project leads have the PGP keypair, if someone else is doing the release then ask for the keypair via a secure channel (e.g. WhatsApp, Signal) 

```sh
gpg --armor --detach-sign coreruleset-3.3.0.zip
gpg --armor --detach-sign coreruleset-3.3.0.tar.gz
```

* "Edit" the release on GitHub. Attach the PGP signatures by dropping them on the upload field:

- coreruleset-4.0.0-rc1.zip.asc
- coreruleset-4.0.0-rc1.tar.gz.asc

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

We need to update also:
- OWASP wiki/webpage with the latest release: https://github.com/OWASP/www-project-modsecurity-core-rule-set
- The CRS container at https://github.com/coreruleset/modsecurity-crs-docker
- The sandbox (after the previous step is done)

## Publications and announcements

* [OWASP page](https://owasp.org/www-project-modsecurity-core-rule-set/): update with new version: update the link and the link text in info.md ([GitHub repo](https://github.com/OWASP/www-project-modsecurity-core-rule-set))
* CRS Website: update https://github.com/coreruleset/website/blob/main/config/_default/params.yaml#L16
* CRS Website: Publish blog post (use the last release blog post as a template)
* Inform sponsors (@dune73)
* Announce blog post on OWASP #coreruleset slack channel
* Announce blog post on OWASP #project-modsecurity slack channel
* Announce blog post on Twitter with CRS account (may require 2FA to log in: speak to Alessandro and/or @dune73 for help)
* Announce blog post on LinkedIn with CRS account
* Ask for retweets via the OWASP #amplify slack channel
* Send release message to CRS Google Group: modsecurity-core-rule-set-project@owasp.org (typically just a plain text copy of the release blog post)
* Crosspost release message to ModSecurity mailing list: mod-security-users@lists.sourceforge.net