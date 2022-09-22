# Step by Step Guide Through CRS release

## Doing fixes in multiple versions at once

Ensure that you make the GitHub releases in order from _oldest branch_ (ex. 3.1) to _newest branch_ (ex. 3.3). Then, the newest version will be shown by GitHub as the "latest release" on the repository page.

## Preparation

* Update `CHANGES` file
* Check `SPONSORS.md` file
* Add new contributors to `CONTRIBUTORS.md` sorted by last name, or username if the real name is unknown (e.g. `git shortlog -s v3.0.1..v3.0/dev`)
* Upgrade `SECURITY.md` with the new supported version, and remove the oldest one.

* Update copyright in all the files if there is a new year

```
 import os
  excluded = ['.git']
  directory = "coreruleset/"
  # Iterate over over all files in the directory
  for root, dirs, files in os.walk(directory):
      for name in files:
          found = False
          # if our path contains an excluded name mark it as found
          for exclude_term in excluded:
              if root.find(exclude_term) != -1:
                  found = True
          # if we have an excluded path, skip
          if found is True:
              continue
          file_name = os.path.join(root, name)
          with open(file_name, 'r') as fil:
              filedata = fil.read()
S>            filedata = filedata.replace('# Copyright (c) 2006-2017', '# Copyright (c) 2006-2018')
          with open(file_name, 'w') as fil:
              fil.write(filedata)
```
* Update CRS version to `xyz` in `crs-setup.conf.example` (tx.crs_setup_version) 
* Update CRS version in rules and comments from `x.y.z-dev` to `x.y.z` using [python script by airween](https://github.com/coreruleset/coreruleset/tree/v3.4/dev/util/change-version)
```
python3 -m pip install --user --upgrade msc_pyparser
cd util/change-version
./change-version.py "../../rules/*.conf" ../../rules/ "OWASP_CRS/3.4.0" "3.4.0"
./change-version.py "../../rules/*.conf.example" ../../rules/ "OWASP_CRS/3.4.0" "3.4.0"
./change-version.py "../../crs-setup.conf.example" ../../ "OWASP_CRS/3.4.0" "3.4.0"
```

* Run tests. Make sure that a vanilla request does not trigger any rules due to messup (problem with 3.0.1 release)

## New branch

* Create a new branch `v3.2/main` forked off v3.2/dev. Bug fixes will go here.
* Create a new branch `v3.3/dev` forked off v3.2/dev. New development will continue here.
* Update CRS version to next version `xyz` (y=y+1) in `crs-setup.conf.example` (tx.crs_setup_version)
* Update CRS version to next version `vx.y/dev` in `CONTRIBUTING.MD` (see the line: "Base any changes on the latest dev branch (e.g., `v3.4/dev`)."
* Update CRS version to next version `x.y.z-dev` (y=y+1) in rules using [python script by airween](https://github.com/coreruleset/coreruleset/tree/v3.4/dev/util/change-version)
```
python3 -m pip install --user --upgrade msc_pyparser
cd util/change-version
./change-version.py "../../rules/*.conf" ../../rules/ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
./change-version.py "../../rules/*.conf.example" ../../rules/ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
./change-version.py "../../crs-setup.conf.example" ../../ "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
```
* In [GitHub branches settings](https://github.com/coreruleset/coreruleset/settings/branches), set the new dev branch as the default branch.
* Change the nightly builds to use the new branch in: `.github/workflows/nightly.yml`

## Release (RC or final)

* Create a tag:
```
cd ~/dev/coreruleset
git co v3.4/dev
git pull
git co v3.4/master
git merge v3.4/dev
git tag v3.4.1
git push --tags
```

* [Create a new release draft](https://github.com/coreruleset/coreruleset/releases/new). 
* Tag: Use format `v3.2.0-rc1` for a release candidate or `v3.2.0` for final; always use three digits.
* Release title: v3.2.0-rc1
* Write: This is the OWASP ModSecurity Core Rule Set version 3.2 RC1
* In case of a RC, enable the 'pre-release' checkbox.
* Press Publish on the release; GitHub will automatically create .tar.gz and .zip files of the source and add it to the release.
* [Sign the zip and tar.gz files with the CRS PGP key](https://wiki.debian.org/Creating%20signed%20GitHub%20releases):

```sh
gpg --armor --detach-sign coreruleset-3.3.0.zip
gpg --armor --detach-sign coreruleset-3.3.0.tar.gz
```

* Edit the release. Attach the signatures:

- coreruleset-4.0.0-rc1.zip.asc
- coreruleset-4.0.0-rc1.tar.gz.asc

## Quality Assurance before release

* Install the new version on some sites and watch for showstoppers. 
* Give the developers a day to try it out.
* Ask devs for active reports of their usage, reviews, etc.

## Announcement

* Prepare blogpost

### Release Candidate

* Post to OWASP slack channel
* Tweet
* Linkedin
* Inform sponsors

## Full release

* Update OWASP page with new version 
* Update CRS homepage with new version and release date
* Update CRS installation page (versions, zip, tar.gz, SHA sums, CHANGES, INSTALL, KNOWN_BUGS)
* Publish blog post on CRS website
* Inform sponsors
* Announce blog post on OWASP #coreruleset slack channel
* Announce blog post on twitter with CoreRuleSet account
* Announce blog post on LinkedIn with CoreRuleSet account
* Ask for retweets via the OWASP #amplify slack channel
* Send release message to CRS mailinglist - modsecurity-core-rule-set-project@owasp.org
* Crosspost release message to modsec mailinglist - mod-security-users@lists.sourceforge.net