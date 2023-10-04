**This is a working document to get the [CRS v4 Changelog](https://github.com/coreruleset/coreruleset/blob/v4.0/dev/CHANGES.md) into shape**

We're currently trying out the procedure. So this is still a testrun.

### Procedure

**For the testrun do not actually update the Changelog document. Just try to come up with a record that follows the policy below. If you think that works, then cool, if you think it doesn't then speak up on Slack. Also: Keep checkboxes unchecked.**

* Pick a PR below in the _Pull request list_ below
* Open the commits in a separate tab
* Look commits, also look through conversation of PR if necessary
* Update separate Changelog document in the wiki [here](https://github.com/coreruleset/coreruleset/wiki/CRSv4-Changelog) (see below for policy) 
* Tick checkbox of PR in the _Pull request list_ below
* Repeat for next PR

### Changelog entry policy

* Only enter stuff for rules that still exist. (A lot of updates were later removed during the rule overhaul, regex-assembly removal etc.)
* Make sure you add the change to the right section, choosing from:
  * `Important changes`
  * `New functionality and detections`
  * `Improved compatibility`
  * `Fixes and improvements`
* Always name an author: If we know the real world name (especially CRS devs) we use real world name, otherwise github name
* Prefix with `fix:`, `feat:`, `tests:`, `update:`. **Not sure about this, feedback welcome**
* Always list the PR number at the end (e.g. end the line with `[#2165]`)
* Always name the rule IDs affected
* If unsure, do not checkbox PR, but add a remark to remark column on _Pull request list_ below and add **FIXME** to remark as long as the question is open
* If deciding a PR will not appear in the Changelog (e.g. PR for rule that was later removed), set checkbox and explain reason in remark column
* Let's not consolidate the existing entries / reconcile them with new ones. This should be easier once we have everything in there, marked with rule ids and PR (this will allow to group things and consolidate quickly)
  


### Pull request list
| *Status*               | *PR*  | *Commits*                   | *Tree* | *Remarks*   |
|------------------------|-------|-----------------------------|--------|-------------|
| <ul><li>[ ] </li></ul> | [#2952](https://github.com/coreruleset/coreruleset/pull/2952) | [commits](https://github.com/coreruleset/coreruleset/pull/2952/commits) | coreruleset/status_page_test_920100 |  |
| <ul><li>[ ] </li></ul> | [#3274](https://github.com/coreruleset/coreruleset/pull/3274) | [commits](https://github.com/coreruleset/coreruleset/pull/3274/commits) | franbuehler/fix-fp-932236 |  |
| <ul><li>[ ] </li></ul> | [#3126](https://github.com/coreruleset/coreruleset/pull/3126) | [commits](https://github.com/coreruleset/coreruleset/pull/3126/commits) | theseion/consolidate-unix-evasion-prefix |  |
| <ul><li>[ ] </li></ul> | [#3301](https://github.com/coreruleset/coreruleset/pull/3301) | [commits](https://github.com/coreruleset/coreruleset/pull/3301/commits) | coreruleset/contributing_guidelines_sync |  |
| <ul><li>[ ] </li></ul> | [#2727](https://github.com/coreruleset/coreruleset/pull/2727) | [commits](https://github.com/coreruleset/coreruleset/pull/2727/commits) | coreruleset/add_url_file_931130 |  |
| <ul><li>[ ] </li></ul> | [#2958](https://github.com/coreruleset/coreruleset/pull/2958) | [commits](https://github.com/coreruleset/coreruleset/pull/2958/commits) | karelorigin/add-dev |  |
| <ul><li>[ ] </li></ul> | [#3135](https://github.com/coreruleset/coreruleset/pull/3135) | [commits](https://github.com/coreruleset/coreruleset/pull/3135/commits) | dune73/ask-for-curl-call-in-issues |  |
| <ul><li>[ ] </li></ul> | [#3102](https://github.com/coreruleset/coreruleset/pull/3102) | [commits](https://github.com/coreruleset/coreruleset/pull/3102/commits) | franbuehler/bypass-list-pl2-headers |  |
| <ul><li>[ ] </li></ul> | [#3089](https://github.com/coreruleset/coreruleset/pull/3089) | [commits](https://github.com/coreruleset/coreruleset/pull/3089/commits) | dune73/remove-test-920340-2 |  |


This list was generated as follows (above is a random sample, below is the full list generator):

```
$ echo "| *Status*               | *PR*  | *Commits*                      | *Tree* |"; echo "|------------------------|-------|-----------------------------|-----------|"; git log | grep "Merge pull" | tr -d "#" | awk '{print "| <ul><li>[ ] </li></ul> | [#" $4 "](https://github.com/coreruleset/coreruleset/pull/" $4 ") | [commits](https://github.com/coreruleset/coreruleset/pull/" $4 "/commits) | " $6 " |  |"}'
```
