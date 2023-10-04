**This is a working document to get the [CRS v4 Changelog](https://github.com/coreruleset/coreruleset/blob/v4.0/dev/CHANGES.md) into shape**

We're currently trying out the procedure. So this is still a testrun.

### Procedure

* Pick a PR below in the _Pull request list_ below
* Open the commits in a separate tab
* Look through PR and commits
* Update separate Changelog document in the wiki ([here](...))
* Tick checkbox of PR in the _Pull request list_ below
* Repeat for next PR

### Changelog entry rules
* Only enter stuff for rules that still exist. (A lot of updates were later removed during the rule overhaul, regex-assembly removal etc.)
* Always name an author: If we know the real world name (especially CRS devs) we use real world name, otherwise github name
* Prefix with `fix:`, `feat:`, `tests:`, `update:`. **Not sure about this, feedback welcome**
* Always list the PR number
* Always name the rule IDs affected **Not sure about this, feedback welcome**
  


### Pull request list

| *Status*               | *PR*  | *Tree*                      | *Commits* |
|------------------------|-------|-----------------------------|-----------|
| <ul><li>[ ] </li></ul> | #2660 | fzipi/v4.0/dev-update-ssrf-lists | [commits](https://github.com/coreruleset/coreruleset/pull/2660/commits) |
| <ul><li>[ ] </li></ul> | #2763 | airween/v4.0/ctheadercheck | [commits](https://github.com/coreruleset/coreruleset/pull/2763/commits) |
| <ul><li>[ ] </li></ul> | #2989 | fzipi/fix-922110 | [commits](https://github.com/coreruleset/coreruleset/pull/2989/commits) |
| <ul><li>[ ] </li></ul> | #2894 | lifeforms/xss-filenames | [commits](https://github.com/coreruleset/coreruleset/pull/2894/commits) |
| <ul><li>[ ] </li></ul> | #2552 | wfinn/pidstat | [commits](https://github.com/coreruleset/coreruleset/pull/2552/commits) |
| <ul><li>[ ] </li></ul> | #3034 | theMiddleBlue/remove-resp-body-part | [commits](https://github.com/coreruleset/coreruleset/pull/3034/commits) |
| <ul><li>[ ] </li></ul> | #3043 | airween/v4.0/varscleanup | [commits](https://github.com/coreruleset/coreruleset/pull/3043/commits) |
| <ul><li>[ ] </li></ul> | #2975 | franbuehler/status_page_test_941240 | [commits](https://github.com/coreruleset/coreruleset/pull/2975/commits) |
| <ul><li>[ ] </li></ul> | #2803 | fzipi/test-pipeline | [commits](https://github.com/coreruleset/coreruleset/pull/2803/commits) |
| <ul><li>[ ] </li></ul> | #2758 | coreruleset/add_archive_extensions_comment | [commits](https://github.com/coreruleset/coreruleset/pull/2758/commits) |

This list was generated as follows (above is a sample, below is the full list generator):

```
$ echo "| *Status*               | *PR*  | *Tree*                      | *Commits* |"; echo "|------------------------|-------|-----------------------------|-----------|"; git log | grep "Merge pull" | tr -d "#" | awk '{print "| <ul><li>[ ] </li></ul> | #"$4 " | " $6 " | [commits](https://github.com/coreruleset/coreruleset/pull/" $4 "/commits) |"}'
```
