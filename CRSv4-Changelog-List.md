**This is a working document to get the [CRS v4 Changelog](https://github.com/coreruleset/coreruleset/blob/v4.0/dev/CHANGES.md) into shape**

**Testrun is over. We're active now.**

### Procedure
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
* Always name an author: If we know the real world name (especially CRS devs) we use real world name. For contributors real world name slash github account, If real world name is not known, then github account only (e.g. Jan Goara / terjanq)
* Prefix with `fix:`, `feat:`, `tests:`, `update:`, `docs`
* Fixes and feature changes can also contain tests. No need to list them in that situation.
* Always list the PR number at the end (e.g. end the line with `[#2165]`)
* Always name the rule IDs with its paranoia level (e.g. 942340 PL2`)
* If unsure, do not checkbox PR, but add a remark to remark column on _Pull request list_ below and add **FIXME** to remark as long as the question is open
* If deciding a PR will not appear in the Changelog (e.g. PR for rule that was later removed), set checkbox and explain reason in remark column
* Let's not consolidate the existing entries / reconcile them with new ones. This should be easier once we have everything in there, marked with rule ids and PR (this will allow to group things and consolidate quickly)
  


### Pull request list

| *Status*               | *PR*  | *Commits*                   | *Tree*    | *Remarks* |
|------------------------|-------|-----------------------------|-----------|-----------|
| <ul><li>[x] </li></ul> | [#3309](https://github.com/coreruleset/coreruleset/pull/3309) | [commits](https://github.com/coreruleset/coreruleset/pull/3309/commits) | theseion/add-false-positive-tests-to-932200 | Added as Tests: fix |
| <ul><li>[x] </li></ul> | [#3316](https://github.com/coreruleset/coreruleset/pull/3316) | [commits](https://github.com/coreruleset/coreruleset/pull/3316/commits) | Xhoenix/detect-mysql-scientific-notation-payload | Addition of new rule 942560 to CHANGELOG |
| <ul><li>[x] </li></ul> | [#3303](https://github.com/coreruleset/coreruleset/pull/3303) | [commits](https://github.com/coreruleset/coreruleset/pull/3303/commits) | coreruleset/add_modsec3_exclusions_note |  |
| <ul><li>[x] </li></ul> | [#3305](https://github.com/coreruleset/coreruleset/pull/3305) | [commits](https://github.com/coreruleset/coreruleset/pull/3305/commits) | Homesteady/andy/fix-comment-typo |  |
| <ul><li>[x] </li></ul> | [#3300](https://github.com/coreruleset/coreruleset/pull/3300) | [commits](https://github.com/coreruleset/coreruleset/pull/3300/commits) | theseion/3180-fix-fps-in-referer |  |
| <ul><li>[x] </li></ul> | [#3301](https://github.com/coreruleset/coreruleset/pull/3301) | [commits](https://github.com/coreruleset/coreruleset/pull/3301/commits) | coreruleset/contributing_guidelines_sync | Added as docs: |
| <ul><li>[ ] </li></ul> | [#3282](https://github.com/coreruleset/coreruleset/pull/3282) | [commits](https://github.com/coreruleset/coreruleset/pull/3282/commits) | theseion/2644-consolidate-restricted-files |  |
| <ul><li>[x] </li></ul> | [#3293](https://github.com/coreruleset/coreruleset/pull/3293) | [commits](https://github.com/coreruleset/coreruleset/pull/3293/commits) | theMiddleBlue/fix-unneeded-setvar-1 | Changelog entry text: "remove unneeded TX variables from rules 942130, 942131 and 942521" |
| <ul><li>[x] </li></ul> | [#3296](https://github.com/coreruleset/coreruleset/pull/3296) | [commits](https://github.com/coreruleset/coreruleset/pull/3296/commits) | fzipi/improve-942300 | Added as improvement to rule 942300 |
| <ul><li>[x] </li></ul> | [#3295](https://github.com/coreruleset/coreruleset/pull/3295) | [commits](https://github.com/coreruleset/coreruleset/pull/3295/commits) | fzipi/create-942440-chain1 |  |
| <ul><li>[x] </li></ul> | [#3273](https://github.com/coreruleset/coreruleset/pull/3273) | [commits](https://github.com/coreruleset/coreruleset/pull/3273/commits) | M4tteoP/php_dict_creator | ~~FIXME: I would maybe split it into two different lines. I'm thinking about: - feat: add automation for generating PHP function dictionaries and revisted detection (933160 PL1, 933161 PL3, 933150 PL1, 933151 PL2) - feat: extends spell.sh script with opt-in manual list of common and partial words.~~ Included twice, splitting automation and spell.sh script. It might still not be splitted consistently with other PRs changelog, but I wanted to avoid further splitting (Automation, Run automation/revisit detection, add/fix tests, spell.sh script) |
| <ul><li>[x] </li></ul> | [#3290](https://github.com/coreruleset/coreruleset/pull/3290) | [commits](https://github.com/coreruleset/coreruleset/pull/3290/commits) | theMiddleBlue/fix-942440-rx |  |
| <ul><li>[x] </li></ul> | [#2302](https://github.com/coreruleset/coreruleset/pull/2302) | [commits](https://github.com/coreruleset/coreruleset/pull/2302/commits) | theMiddleBlue/fix-933161 |  |
| <ul><li>[x] </li></ul> | [#3263](https://github.com/coreruleset/coreruleset/pull/3263) | [commits](https://github.com/coreruleset/coreruleset/pull/3263/commits) | fzipi/update-941220 |  |
| <ul><li>[x] </li></ul> | [#3262](https://github.com/coreruleset/coreruleset/pull/3262) | [commits](https://github.com/coreruleset/coreruleset/pull/3262/commits) | fzipi/update-941210 |  |
| <ul><li>[x] </li></ul> | [#3274](https://github.com/coreruleset/coreruleset/pull/3274) | [commits](https://github.com/coreruleset/coreruleset/pull/3274/commits) | franbuehler/fix-fp-932236 |  |
| <ul><li>[x] </li></ul> | [#3269](https://github.com/coreruleset/coreruleset/pull/3269) | [commits](https://github.com/coreruleset/coreruleset/pull/3269/commits) | M4tteoP/adds-back-test-conf-900005 | Not adding to Changelog since it just reverts a doc change made few time before |
| <ul><li>[x] </li></ul> | [#3256](https://github.com/coreruleset/coreruleset/pull/3256) | [commits](https://github.com/coreruleset/coreruleset/pull/3256/commits) | M4tteoP/updates_comments_http3 | Not relevant, fixes a comment that we missed in the HTTP3 support PR (#3218), the key changelog line is about the added support for http3|
| <ul><li>[x] </li></ul> | [#3218](https://github.com/coreruleset/coreruleset/pull/3218) | [commits](https://github.com/coreruleset/coreruleset/pull/3218/commits) | azurit/http3 |  |
| <ul><li>[x] </li></ul> | [#3152](https://github.com/coreruleset/coreruleset/pull/3152) | [commits](https://github.com/coreruleset/coreruleset/pull/3152/commits) | coreruleset/rework_restricted_headers |  |
| <ul><li>[x] </li></ul> | [#3203](https://github.com/coreruleset/coreruleset/pull/3203) | [commits](https://github.com/coreruleset/coreruleset/pull/3203/commits) | coreruleset/934100_improve_transformation_pipeline |  |
| <ul><li>[x] </li></ul> | [#3170](https://github.com/coreruleset/coreruleset/pull/3170) | [commits](https://github.com/coreruleset/coreruleset/pull/3170/commits) | franbuehler/replace-932115-with-932380 |  |
| <ul><li>[x] </li></ul> | [#3232](https://github.com/coreruleset/coreruleset/pull/3232) | [commits](https://github.com/coreruleset/coreruleset/pull/3232/commits) | dextermallo/v4.0/dev |  |
| <ul><li>[x] </li></ul> | [#3242](https://github.com/coreruleset/coreruleset/pull/3242) | [commits](https://github.com/coreruleset/coreruleset/pull/3242/commits) | theseion/replace-spell |  |
| <ul><li>[x] </li></ul> | [#3241](https://github.com/coreruleset/coreruleset/pull/3241) | [commits](https://github.com/coreruleset/coreruleset/pull/3241/commits) | dune73/remove-913110-new |  |
| <ul><li>[x] </li></ul> | [#3235](https://github.com/coreruleset/coreruleset/pull/3235) | [commits](https://github.com/coreruleset/coreruleset/pull/3235/commits) | coreruleset/remove-913120 |  |
| <ul><li>[x] </li></ul> | [#3219](https://github.com/coreruleset/coreruleset/pull/3219) | [commits](https://github.com/coreruleset/coreruleset/pull/3219/commits) | Xhoenix/v4.0/dev |Added PR #3219 to CHANGELOG |
| <ul><li>[x] </li></ul> | [#3238](https://github.com/coreruleset/coreruleset/pull/3238) | [commits](https://github.com/coreruleset/coreruleset/pull/3238/commits) | theseion/improve-spell |  |
| <ul><li>[x] </li></ul> | [#3237](https://github.com/coreruleset/coreruleset/pull/3237) | [commits](https://github.com/coreruleset/coreruleset/pull/3237/commits) | theMiddleBlue/fix-C9K-230327 |  |
| <ul><li>[x] </li></ul> | [#3223](https://github.com/coreruleset/coreruleset/pull/3223) | [commits](https://github.com/coreruleset/coreruleset/pull/3223/commits) | coreruleset/sync_contrib_guidelines | This is a clear duplicate and is already represented the changelog |
| <ul><li>[x] </li></ul> | [#3215](https://github.com/coreruleset/coreruleset/pull/3215) | [commits](https://github.com/coreruleset/coreruleset/pull/3215/commits) | Xhoenix/v4.0/dev |Added PR #3215 to CHANGELOG  |
| <ul><li>[x] </li></ul> | [#3214](https://github.com/coreruleset/coreruleset/pull/3214) | [commits](https://github.com/coreruleset/coreruleset/pull/3214/commits) | Xhoenix/v4.0/dev |Added PR #3214 to CHANGELOG  |
| <ul><li>[x] </li></ul> | [#3213](https://github.com/coreruleset/coreruleset/pull/3213) | [commits](https://github.com/coreruleset/coreruleset/pull/3213/commits) | Xhoenix/v4.0/dev |Added PR #3213 to CHANGELOG  |
| <ul><li>[x] </li></ul> | [#3212](https://github.com/coreruleset/coreruleset/pull/3212) | [commits](https://github.com/coreruleset/coreruleset/pull/3212/commits) | Xhoenix/v4.0/dev |Added PR #3212 to CHANGELOG  |
| <ul><li>[x] </li></ul> | [#3211](https://github.com/coreruleset/coreruleset/pull/3211) | [commits](https://github.com/coreruleset/coreruleset/pull/3211/commits) | theseion/fix-container-entrypoints-of-test-images | Not adding to the Changelog as this improvement is irrelevant to everyone apart from one or two CRS devs internally. |
| <ul><li>[x] </li></ul> | [#3210](https://github.com/coreruleset/coreruleset/pull/3210) | [commits](https://github.com/coreruleset/coreruleset/pull/3210/commits) | azurit/OctoberCMS | Minor update to `restricted-files.data`. Not adding to CHANGELOG. |
| <ul><li>[x] </li></ul> | [#3208](https://github.com/coreruleset/coreruleset/pull/3208) | [commits](https://github.com/coreruleset/coreruleset/pull/3208/commits) | M4tteoP/adds_matteo_pace_devs | Not adding to Changelog since this is only about contributors  |
| <ul><li>[x] </li></ul> | [#3207](https://github.com/coreruleset/coreruleset/pull/3207) | [commits](https://github.com/coreruleset/coreruleset/pull/3207/commits) | franbuehler/fix-fp-942330 |  |
| <ul><li>[x] </li></ul> | [#3206](https://github.com/coreruleset/coreruleset/pull/3206) | [commits](https://github.com/coreruleset/coreruleset/pull/3206/commits) | airween/v4.0/formatrules |  |
| <ul><li>[ ] </li></ul> | [#3186](https://github.com/coreruleset/coreruleset/pull/3186) | [commits](https://github.com/coreruleset/coreruleset/pull/3186/commits) | theseion/3172-fp-in-932250 | The commits contain significant changes (additions) to a regexp-assemble file. Unsure how to document this. |
| <ul><li>[x] </li></ul> | [#3196](https://github.com/coreruleset/coreruleset/pull/3196) | [commits](https://github.com/coreruleset/coreruleset/pull/3196/commits) | airween/v4.0/dev-guideline |  |
| <ul><li>[x] </li></ul> | [#3029](https://github.com/coreruleset/coreruleset/pull/3029) | [commits](https://github.com/coreruleset/coreruleset/pull/3029/commits) | theMiddleBlue/script-spell-data |  |
| <ul><li>[x] </li></ul> | [#3141](https://github.com/coreruleset/coreruleset/pull/3141) | [commits](https://github.com/coreruleset/coreruleset/pull/3141/commits) | M4tteoP/optional_init_coll |  |
| <ul><li>[x] </li></ul> | [#3158](https://github.com/coreruleset/coreruleset/pull/3158) | [commits](https://github.com/coreruleset/coreruleset/pull/3158/commits) | coreruleset/status_page_test_921150 |  |
| <ul><li>[x] </li></ul> | [#3167](https://github.com/coreruleset/coreruleset/pull/3167) | [commits](https://github.com/coreruleset/coreruleset/pull/3167/commits) | theseion/improve-docs-on-980170-tests | Just adding "Will match rules X, Y, Z" comments to some tests. Not adding to the Changelog. |
| <ul><li>[x] </li></ul> | [#3187](https://github.com/coreruleset/coreruleset/pull/3187) | [commits](https://github.com/coreruleset/coreruleset/pull/3187/commits) | theseion/3172-fp-in-932236 | Added PR #3187 to CHANGELOG |
| <ul><li>[x] </li></ul> | [#3192](https://github.com/coreruleset/coreruleset/pull/3192) | [commits](https://github.com/coreruleset/coreruleset/pull/3192/commits) | jf-viguier/addprestashopfiles |  |
| <ul><li>[x] </li></ul> | [#3185](https://github.com/coreruleset/coreruleset/pull/3185) | [commits](https://github.com/coreruleset/coreruleset/pull/3185/commits) | theseion/fix-nightly-2 | Not relevant. |
| <ul><li>[x] </li></ul> | [#3175](https://github.com/coreruleset/coreruleset/pull/3175) | [commits](https://github.com/coreruleset/coreruleset/pull/3175/commits) | theseion/fix-typos | Typos in comments. Not adding this one. |
| <ul><li>[x] </li></ul> | [#3161](https://github.com/coreruleset/coreruleset/pull/3161) | [commits](https://github.com/coreruleset/coreruleset/pull/3161/commits) | airween/v4.0/rules-check |  |
| <ul><li>[ ] </li></ul> | [#3169](https://github.com/coreruleset/coreruleset/pull/3169) | [commits](https://github.com/coreruleset/coreruleset/pull/3169/commits) | azurit/v4.0/dev | Several things going on here: updating the Go-FTW testing version (?) and updating a regex pattern file. Not sure how best to describe these changes. |
| <ul><li>[x] </li></ul> | [#3166](https://github.com/coreruleset/coreruleset/pull/3166) | [commits](https://github.com/coreruleset/coreruleset/pull/3166/commits) | theseion/fix-failing-tests | Internal change to tweak a test to make Go-FTW happy. Not adding this change. |
| <ul><li>[x] </li></ul> | [#3157](https://github.com/coreruleset/coreruleset/pull/3157) | [commits](https://github.com/coreruleset/coreruleset/pull/3157/commits) | airween/v4.0/rules-check |  |
| <ul><li>[x] </li></ul> | [#3135](https://github.com/coreruleset/coreruleset/pull/3135) | [commits](https://github.com/coreruleset/coreruleset/pull/3135/commits) | dune73/ask-for-curl-call-in-issues | This is about issue templates. Not adding to changelog |
| <ul><li>[x] </li></ul> | [#3155](https://github.com/coreruleset/coreruleset/pull/3155) | [commits](https://github.com/coreruleset/coreruleset/pull/3155/commits) | GenialHacker/v4.0/dev | This is about adding exclusions for FP. Not adding to CHANGELOG. |
| <ul><li>[x] </li></ul> | [#3142](https://github.com/coreruleset/coreruleset/pull/3142) | [commits](https://github.com/coreruleset/coreruleset/pull/3142/commits) | theseion/update-docs | Not relevant. |
| <ul><li>[x] </li></ul> | [#3132](https://github.com/coreruleset/coreruleset/pull/3132) | [commits](https://github.com/coreruleset/coreruleset/pull/3132/commits) | franbuehler/rce-in-headers |  |
| <ul><li>[x] </li></ul> | [#3134](https://github.com/coreruleset/coreruleset/pull/3134) | [commits](https://github.com/coreruleset/coreruleset/pull/3134/commits) | M4tteoP/add_statuses_http_version |  |
| <ul><li>[x] </li></ul> | [#3133](https://github.com/coreruleset/coreruleset/pull/3133) | [commits](https://github.com/coreruleset/coreruleset/pull/3133/commits) | M4tteoP/fix_uri_934130_934131 |  |
| <ul><li>[x] </li></ul> | [#3131](https://github.com/coreruleset/coreruleset/pull/3131) | [commits](https://github.com/coreruleset/coreruleset/pull/3131/commits) | theseion/fix-YM9WT5NU |  |
| <ul><li>[x] </li></ul> | [#3128](https://github.com/coreruleset/coreruleset/pull/3128) | [commits](https://github.com/coreruleset/coreruleset/pull/3128/commits) | theseion/merge-932236 | Not including. While a lot of work is in there, it was just one of the steps towards the new *nix RCE rules. Most of the things from this PR have meanwhile been rewritten |
| <ul><li>[x] </li></ul> | [#3120](https://github.com/coreruleset/coreruleset/pull/3120) | [commits](https://github.com/coreruleset/coreruleset/pull/3120/commits) | theseion/N9FKP2XQ |  |
| <ul><li>[x] </li></ul> | [#3056](https://github.com/coreruleset/coreruleset/pull/3056) | [commits](https://github.com/coreruleset/coreruleset/pull/3056/commits) | KramNamez/method-override |  |
| <ul><li>[x] </li></ul> | [#3119](https://github.com/coreruleset/coreruleset/pull/3119) | [commits](https://github.com/coreruleset/coreruleset/pull/3119/commits) | azurit/PHPErrorsFPFix | |
| <ul><li>[x] </li></ul> | [#3126](https://github.com/coreruleset/coreruleset/pull/3126) | [commits](https://github.com/coreruleset/coreruleset/pull/3126/commits) | theseion/consolidate-unix-evasion-prefix | Internal shuffling around / optimising regex-assemble files. Not adding this change. |
| <ul><li>[x] </li></ul> | [#3092](https://github.com/coreruleset/coreruleset/pull/3092) | [commits](https://github.com/coreruleset/coreruleset/pull/3092/commits) | fzipi/split-932150 | Included twice, for splitting rules and for changing rule IDs of two associated rules |
| <ul><li>[x] </li></ul> | [#3113](https://github.com/coreruleset/coreruleset/pull/3113) | [commits](https://github.com/coreruleset/coreruleset/pull/3113/commits) | airween/v4.0/rules-check |  |
| <ul><li>[x] </li></ul> | [#3102](https://github.com/coreruleset/coreruleset/pull/3102) | [commits](https://github.com/coreruleset/coreruleset/pull/3102/commits) | franbuehler/bypass-list-pl2-headers |  |
| <ul><li>[x] </li></ul> | [#3112](https://github.com/coreruleset/coreruleset/pull/3112) | [commits](https://github.com/coreruleset/coreruleset/pull/3112/commits) | airween/v4.0/before-crs-check | Added as an "Important Change" as it seems like one, and it was important enough that we backported it to the 3.x release line. |
| <ul><li>[x] </li></ul> | [#3108](https://github.com/coreruleset/coreruleset/pull/3108) | [commits](https://github.com/coreruleset/coreruleset/pull/3108/commits) | franbuehler/bypass-list-pl2-headers-rce-5 | related to #3300 by Max (new explicit rule for referer header) |
| <ul><li>[x] </li></ul> | [#3107](https://github.com/coreruleset/coreruleset/pull/3107) | [commits](https://github.com/coreruleset/coreruleset/pull/3107/commits) | franbuehler/bypass-list-pl2-headers-4 |  |
| <ul><li>[x] </li></ul> | [#3106](https://github.com/coreruleset/coreruleset/pull/3106) | [commits](https://github.com/coreruleset/coreruleset/pull/3106/commits) | franbuehler/bypass-list-pl2-headers-3 |  |
| <ul><li>[x] </li></ul> | [#3104](https://github.com/coreruleset/coreruleset/pull/3104) | [commits](https://github.com/coreruleset/coreruleset/pull/3104/commits) | franbuehler/bypass-list-pl2-headers-2 | Combined with #3318 because rule 932236 was later split into 932239 for detecting unix rce in user-agent and referer |
| <ul><li>[x] </li></ul> | [#3083](https://github.com/coreruleset/coreruleset/pull/3083) | [commits](https://github.com/coreruleset/coreruleset/pull/3083/commits) | coreruleset/status_page_test_921120 |  |
| <ul><li>[x] </li></ul> | [#3093](https://github.com/coreruleset/coreruleset/pull/3093) | [commits](https://github.com/coreruleset/coreruleset/pull/3093/commits) | fzipi/fix-annoying-comment-upload-artifact |  |
| <ul><li>[x] </li></ul> | [#3090](https://github.com/coreruleset/coreruleset/pull/3090) | [commits](https://github.com/coreruleset/coreruleset/pull/3090/commits) | dune73/contributing.md-addendum-+E |  |
| <ul><li>[x] </li></ul> | [#3089](https://github.com/coreruleset/coreruleset/pull/3089) | [commits](https://github.com/coreruleset/coreruleset/pull/3089/commits) | dune73/remove-test-920340-2 |  |
| <ul><li>[x] </li></ul> | [#2954](https://github.com/coreruleset/coreruleset/pull/2954) | [commits](https://github.com/coreruleset/coreruleset/pull/2954/commits) | emphazer/942370-regex-assemble |  |
| <ul><li>[x] </li></ul> | [#3019](https://github.com/coreruleset/coreruleset/pull/3019) | [commits](https://github.com/coreruleset/coreruleset/pull/3019/commits) | franbuehler/fix-942320-data-types |  |
| <ul><li>[x] </li></ul> | [#3040](https://github.com/coreruleset/coreruleset/pull/3040) | [commits](https://github.com/coreruleset/coreruleset/pull/3040/commits) | franbuehler/fix-newline-overlay |  |
| <ul><li>[x] </li></ul> | [#3081](https://github.com/coreruleset/coreruleset/pull/3081) | [commits](https://github.com/coreruleset/coreruleset/pull/3081/commits) | airween/remove-resp-body-part | #3034 and #3081 are pretty much the same. |
| <ul><li>[x] </li></ul> | [#3059](https://github.com/coreruleset/coreruleset/pull/3059) | [commits](https://github.com/coreruleset/coreruleset/pull/3059/commits) | fzipi/update-932110-list | |
| <ul><li>[x] </li></ul> | [#2948](https://github.com/coreruleset/coreruleset/pull/2948) | [commits](https://github.com/coreruleset/coreruleset/pull/2948/commits) | fzipi/do-not-make-backlog-stale | Not relevant. |
| <ul><li>[x] </li></ul> | [#3076](https://github.com/coreruleset/coreruleset/pull/3076) | [commits](https://github.com/coreruleset/coreruleset/pull/3076/commits) | fzipi/deprecate-ftw-2023 |  |
| <ul><li>[x] </li></ul> | [#3075](https://github.com/coreruleset/coreruleset/pull/3075) | [commits](https://github.com/coreruleset/coreruleset/pull/3075/commits) | fzipi/update-copyright-year-2023 | I don't think it is relevant to list year updates on the copyright ¯\_(ツ)_/¯ |
| <ul><li>[x] </li></ul> | [#2933](https://github.com/coreruleset/coreruleset/pull/2933) | [commits](https://github.com/coreruleset/coreruleset/pull/2933/commits) | theMiddleBlue/add-datafile-for-932200 |  |
| <ul><li>[x] </li></ul> | [#3034](https://github.com/coreruleset/coreruleset/pull/3034) | [commits](https://github.com/coreruleset/coreruleset/pull/3034/commits) | theMiddleBlue/remove-resp-body-part | #3034 and #3081 are pretty much the same. |
| <ul><li>[x] </li></ul> | [#3067](https://github.com/coreruleset/coreruleset/pull/3067) | [commits](https://github.com/coreruleset/coreruleset/pull/3067/commits) | fzipi/add-check-pr-title |  |
| <ul><li>[x] </li></ul> | [#3063](https://github.com/coreruleset/coreruleset/pull/3063) | [commits](https://github.com/coreruleset/coreruleset/pull/3063/commits) | fzipi/add-9P5LL13Y-test |  |
| <ul><li>[x] </li></ul> | [#3066](https://github.com/coreruleset/coreruleset/pull/3066) | [commits](https://github.com/coreruleset/coreruleset/pull/3066/commits) | fzipi/fix-issue-templates | Not adding to changelog. |
| <ul><li>[x] </li></ul> | [#3048](https://github.com/coreruleset/coreruleset/pull/3048) | [commits](https://github.com/coreruleset/coreruleset/pull/3048/commits) | MutableLoss/dbrown-101222-java_classes-documentation |  |
| <ul><li>[x] </li></ul> | [#3058](https://github.com/coreruleset/coreruleset/pull/3058) | [commits](https://github.com/coreruleset/coreruleset/pull/3058/commits) | coreruleset/status_page_test_920470 |  |
| <ul><li>[x] </li></ul> | [#3057](https://github.com/coreruleset/coreruleset/pull/3057) | [commits](https://github.com/coreruleset/coreruleset/pull/3057/commits) | coreruleset/match_sql_operators_in_paths |  |
| <ul><li>[x] </li></ul> | [#3043](https://github.com/coreruleset/coreruleset/pull/3043) | [commits](https://github.com/coreruleset/coreruleset/pull/3043/commits) | airween/v4.0/varscleanup |  |
| <ul><li>[x] </li></ul> | [#3035](https://github.com/coreruleset/coreruleset/pull/3035) | [commits](https://github.com/coreruleset/coreruleset/pull/3035/commits) | khiemdoan/update-actions | Not relevant. |
| <ul><li>[x] </li></ul> | [#3032](https://github.com/coreruleset/coreruleset/pull/3032) | [commits](https://github.com/coreruleset/coreruleset/pull/3032/commits) | theseion/renumber-tests | Internal metadata of tests. Skipping this change. |
| <ul><li>[x] </li></ul> | [#3031](https://github.com/coreruleset/coreruleset/pull/3031) | [commits](https://github.com/coreruleset/coreruleset/pull/3031/commits) | theseion/update-github-actions | Not relevant. |
| <ul><li>[x] </li></ul> | [#3018](https://github.com/coreruleset/coreruleset/pull/3018) | [commits](https://github.com/coreruleset/coreruleset/pull/3018/commits) | fzipi/cover-IN2OZO3N-php-data-scheme |  |
| <ul><li>[x] </li></ul> | [#2791](https://github.com/coreruleset/coreruleset/pull/2791) | [commits](https://github.com/coreruleset/coreruleset/pull/2791/commits) | fzipi/update-lfi-os-files |  |
| <ul><li>[x] </li></ul> | [#3028](https://github.com/coreruleset/coreruleset/pull/3028) | [commits](https://github.com/coreruleset/coreruleset/pull/3028/commits) | theseion/add-missing-php-config-directives |  |
| <ul><li>[x] </li></ul> | [#2996](https://github.com/coreruleset/coreruleset/pull/2996) | [commits](https://github.com/coreruleset/coreruleset/pull/2996/commits) | fzipi/add-tests-VYYFBP5V-GU2FIXLC |  |
| <ul><li>[x] </li></ul> | [#2950](https://github.com/coreruleset/coreruleset/pull/2950) | [commits](https://github.com/coreruleset/coreruleset/pull/2950/commits) | fzipi/add-tests-bugbounty-rce |  |
| <ul><li>[x] </li></ul> | [#3017](https://github.com/coreruleset/coreruleset/pull/3017) | [commits](https://github.com/coreruleset/coreruleset/pull/3017/commits) | theseion/add-assembly-formatting-lint-step | Internal change to linter. Skipping this change. |
| <ul><li>[x] </li></ul> | [#3007](https://github.com/coreruleset/coreruleset/pull/3007) | [commits](https://github.com/coreruleset/coreruleset/pull/3007/commits) | theseion/format-data-files | Pretty-fying regex-assemble files. Skipping this change. |
| <ul><li>[x] </li></ul> | [#3002](https://github.com/coreruleset/coreruleset/pull/3002) | [commits](https://github.com/coreruleset/coreruleset/pull/3002/commits) | fzipi/move-data-dir |  |
| <ul><li>[x] </li></ul> | [#2997](https://github.com/coreruleset/coreruleset/pull/2997) | [commits](https://github.com/coreruleset/coreruleset/pull/2997/commits) | coreruleset/new-test-932160-8 |  |
| <ul><li>[x] </li></ul> | [#2995](https://github.com/coreruleset/coreruleset/pull/2995) | [commits](https://github.com/coreruleset/coreruleset/pull/2995/commits) | franbuehler/status_page_test_941140 |  |
| <ul><li>[x] </li></ul> | [#2994](https://github.com/coreruleset/coreruleset/pull/2994) | [commits](https://github.com/coreruleset/coreruleset/pull/2994/commits) | franbuehler/status_page_test_941170 |  |
| <ul><li>[x] </li></ul> | [#2993](https://github.com/coreruleset/coreruleset/pull/2993) | [commits](https://github.com/coreruleset/coreruleset/pull/2993/commits) | franbuehler/status_page_test_941200 |  |
| <ul><li>[x] </li></ul> | [#2992](https://github.com/coreruleset/coreruleset/pull/2992) | [commits](https://github.com/coreruleset/coreruleset/pull/2992/commits) | fzipi/enable-utf8-validation |  |
| <ul><li>[x] </li></ul> | [#2989](https://github.com/coreruleset/coreruleset/pull/2989) | [commits](https://github.com/coreruleset/coreruleset/pull/2989/commits) | fzipi/fix-922110 |  |
| <ul><li>[x] </li></ul> | [#2945](https://github.com/coreruleset/coreruleset/pull/2945) | [commits](https://github.com/coreruleset/coreruleset/pull/2945/commits) | coreruleset/reexpress_942210_regex_data_file |  |
| <ul><li>[x] </li></ul> | [#2975](https://github.com/coreruleset/coreruleset/pull/2975) | [commits](https://github.com/coreruleset/coreruleset/pull/2975/commits) | franbuehler/status_page_test_941240 |  |
| <ul><li>[x] </li></ul> | [#2966](https://github.com/coreruleset/coreruleset/pull/2966) | [commits](https://github.com/coreruleset/coreruleset/pull/2966/commits) | fzipi/bb-test-BBBZARPI |  |
| <ul><li>[x] </li></ul> | [#2974](https://github.com/coreruleset/coreruleset/pull/2974) | [commits](https://github.com/coreruleset/coreruleset/pull/2974/commits) | franbuehler/status_page_test_941310 |  |
| <ul><li>[x] </li></ul> | [#2939](https://github.com/coreruleset/coreruleset/pull/2939) | [commits](https://github.com/coreruleset/coreruleset/pull/2939/commits) | theMiddleBlue/fix-datafile-942170 |  |
| <ul><li>[x] </li></ul> | [#2942](https://github.com/coreruleset/coreruleset/pull/2942) | [commits](https://github.com/coreruleset/coreruleset/pull/2942/commits) | theMiddleBlue/fix-datafile-942290 |  |
| <ul><li>[x] </li></ul> | [#2972](https://github.com/coreruleset/coreruleset/pull/2972) | [commits](https://github.com/coreruleset/coreruleset/pull/2972/commits) | coreruleset/status_page_test_920340 |  |
| <ul><li>[x] </li></ul> | [#2971](https://github.com/coreruleset/coreruleset/pull/2971) | [commits](https://github.com/coreruleset/coreruleset/pull/2971/commits) | coreruleset/status_page_test_920250 |  |
| <ul><li>[x] </li></ul> | [#2970](https://github.com/coreruleset/coreruleset/pull/2970) | [commits](https://github.com/coreruleset/coreruleset/pull/2970/commits) | lifeforms/fix-94250-pl |  |
| <ul><li>[x] </li></ul> | [#2969](https://github.com/coreruleset/coreruleset/pull/2969) | [commits](https://github.com/coreruleset/coreruleset/pull/2969/commits) | franbuehler/status_page_test_941400 |  |
| <ul><li>[x] </li></ul> | [#2968](https://github.com/coreruleset/coreruleset/pull/2968) | [commits](https://github.com/coreruleset/coreruleset/pull/2968/commits) | franbuehler/status_page_test_942170 |  |
| <ul><li>[x] </li></ul> | [#2967](https://github.com/coreruleset/coreruleset/pull/2967) | [commits](https://github.com/coreruleset/coreruleset/pull/2967/commits) | franbuehler/status_page_test_942270 |  |
| <ul><li>[x] </li></ul> | [#2965](https://github.com/coreruleset/coreruleset/pull/2965) | [commits](https://github.com/coreruleset/coreruleset/pull/2965/commits) | franbuehler/status_page_test_942350 |  |
| <ul><li>[x] </li></ul> | [#2964](https://github.com/coreruleset/coreruleset/pull/2964) | [commits](https://github.com/coreruleset/coreruleset/pull/2964/commits) | franbuehler/status_page_test_942500 |  |
| <ul><li>[x] </li></ul> | [#2962](https://github.com/coreruleset/coreruleset/pull/2962) | [commits](https://github.com/coreruleset/coreruleset/pull/2962/commits) | franbuehler/status_page_test_943100 |  |
| <ul><li>[x] </li></ul> | [#2877](https://github.com/coreruleset/coreruleset/pull/2877) | [commits](https://github.com/coreruleset/coreruleset/pull/2877/commits) | M4tteoP/920400-tests |  |
| <ul><li>[x] </li></ul> | [#2894](https://github.com/coreruleset/coreruleset/pull/2894) | [commits](https://github.com/coreruleset/coreruleset/pull/2894/commits) | lifeforms/xss-filenames |  |
| <ul><li>[x] </li></ul> | [#2938](https://github.com/coreruleset/coreruleset/pull/2938) | [commits](https://github.com/coreruleset/coreruleset/pull/2938/commits) | franbuehler/fix-regexasse-942230-942240 |  |
| <ul><li>[x] </li></ul> | [#2932](https://github.com/coreruleset/coreruleset/pull/2932) | [commits](https://github.com/coreruleset/coreruleset/pull/2932/commits) | franbuehler/fix-regexasse-942200 |  |
| <ul><li>[x] </li></ul> | [#2963](https://github.com/coreruleset/coreruleset/pull/2963) | [commits](https://github.com/coreruleset/coreruleset/pull/2963/commits) | airween/v4.0/rulecorr_932240 |  |
| <ul><li>[x] </li></ul> | [#2956](https://github.com/coreruleset/coreruleset/pull/2956) | [commits](https://github.com/coreruleset/coreruleset/pull/2956/commits) | coreruleset/status_page_test_920190 |  |
| <ul><li>[x] </li></ul> | [#2960](https://github.com/coreruleset/coreruleset/pull/2960) | [commits](https://github.com/coreruleset/coreruleset/pull/2960/commits) | theMiddleBlue/fix-932240 |  |
| <ul><li>[x] </li></ul> | [#2937](https://github.com/coreruleset/coreruleset/pull/2937) | [commits](https://github.com/coreruleset/coreruleset/pull/2937/commits) | emphazer/fix-unused-vars |  |
| <ul><li>[x] </li></ul> | [#2832](https://github.com/coreruleset/coreruleset/pull/2832) | [commits](https://github.com/coreruleset/coreruleset/pull/2832/commits) | airween/v4.0/otherfixes |  |
| <ul><li>[x] </li></ul> | [#2958](https://github.com/coreruleset/coreruleset/pull/2958) | [commits](https://github.com/coreruleset/coreruleset/pull/2958/commits) | karelorigin/add-dev | Not adding to Changelog since this is only about contributors |
| <ul><li>[x] </li></ul> | [#2955](https://github.com/coreruleset/coreruleset/pull/2955) | [commits](https://github.com/coreruleset/coreruleset/pull/2955/commits) | lifeforms/fix-920610-check-warning | Not relevant. |
| <ul><li>[x] </li></ul> | [#2952](https://github.com/coreruleset/coreruleset/pull/2952) | [commits](https://github.com/coreruleset/coreruleset/pull/2952/commits) | coreruleset/status_page_test_920100 |  |
| <ul><li>[x] </li></ul> | [#2907](https://github.com/coreruleset/coreruleset/pull/2907) | [commits](https://github.com/coreruleset/coreruleset/pull/2907/commits) | fzipi/add-cmdline-fixes-non-existing-vars |  |
| <ul><li>[x] </li></ul> | [#2904](https://github.com/coreruleset/coreruleset/pull/2904) | [commits](https://github.com/coreruleset/coreruleset/pull/2904/commits) | karelorigin/021AY4KL |  |
| <ul><li>[x] </li></ul> | [#2923](https://github.com/coreruleset/coreruleset/pull/2923) | [commits](https://github.com/coreruleset/coreruleset/pull/2923/commits) | 53cur3M3/i2854 |  |
| <ul><li>[x] </li></ul> | [#2925](https://github.com/coreruleset/coreruleset/pull/2925) | [commits](https://github.com/coreruleset/coreruleset/pull/2925/commits) | franbuehler/fix-loget-postgres |  |
| <ul><li>[x] </li></ul> | [#2931](https://github.com/coreruleset/coreruleset/pull/2931) | [commits](https://github.com/coreruleset/coreruleset/pull/2931/commits) | emphazer/fix-wrong-pl-setvar |  |
| <ul><li>[x] </li></ul> | [#2928](https://github.com/coreruleset/coreruleset/pull/2928) | [commits](https://github.com/coreruleset/coreruleset/pull/2928/commits) | emphazer/fix-pr-2922 | Not adding to CL, it just enforces what we stated in #2922 fixing an oversight right after the related PR got merged |
| <ul><li>[x] </li></ul> | [#2922](https://github.com/coreruleset/coreruleset/pull/2922) | [commits](https://github.com/coreruleset/coreruleset/pull/2922/commits) | M4tteoP/fix-BB-942101-Filename |  |
| <ul><li>[x] </li></ul> | [#2918](https://github.com/coreruleset/coreruleset/pull/2918) | [commits](https://github.com/coreruleset/coreruleset/pull/2918/commits) | lifeforms/fix-issue-2861 |  |
| <ul><li>[x] </li></ul> | [#2920](https://github.com/coreruleset/coreruleset/pull/2920) | [commits](https://github.com/coreruleset/coreruleset/pull/2920/commits) | 53cur3M3/i2854 | Not including. Only small cleanup of regex-assemble file |
| <ul><li>[x] </li></ul> | [#2919](https://github.com/coreruleset/coreruleset/pull/2919) | [commits](https://github.com/coreruleset/coreruleset/pull/2919/commits) | karelorigin/D5HAPIOH |  |
| <ul><li>[x] </li></ul> | [#2917](https://github.com/coreruleset/coreruleset/pull/2917) | [commits](https://github.com/coreruleset/coreruleset/pull/2917/commits) | karelorigin/0TECJUUS |  |
| <ul><li>[x] </li></ul> | [#2914](https://github.com/coreruleset/coreruleset/pull/2914) | [commits](https://github.com/coreruleset/coreruleset/pull/2914/commits) | theMiddleBlue/fix-bb-RQ1R4RCP |  |
| <ul><li>[x] </li></ul> | [#2895](https://github.com/coreruleset/coreruleset/pull/2895) | [commits](https://github.com/coreruleset/coreruleset/pull/2895/commits) | karelorigin/53Y730TG |  |
| <ul><li>[x] </li></ul> | [#2902](https://github.com/coreruleset/coreruleset/pull/2902) | [commits](https://github.com/coreruleset/coreruleset/pull/2902/commits) | emphazer/fix-issue-2882 |  |
| <ul><li>[x] </li></ul> | [#2915](https://github.com/coreruleset/coreruleset/pull/2915) | [commits](https://github.com/coreruleset/coreruleset/pull/2915/commits) | emphazer/fix-issue-2881 |  |
| <ul><li>[x] </li></ul> | [#2911](https://github.com/coreruleset/coreruleset/pull/2911) | [commits](https://github.com/coreruleset/coreruleset/pull/2911/commits) | 53cur3M3/7JN7QFXC |  |
| <ul><li>[x] </li></ul> | [#2880](https://github.com/coreruleset/coreruleset/pull/2880) | [commits](https://github.com/coreruleset/coreruleset/pull/2880/commits) | M4tteoP/932130-fix-url-maybe |  |
| <ul><li>[x] </li></ul> | [#2899](https://github.com/coreruleset/coreruleset/pull/2899) | [commits](https://github.com/coreruleset/coreruleset/pull/2899/commits) | coreruleset/new-test-for-932200 |  |
| <ul><li>[x] </li></ul> | [#2916](https://github.com/coreruleset/coreruleset/pull/2916) | [commits](https://github.com/coreruleset/coreruleset/pull/2916/commits) | franbuehler/fix-postgres |  |
| <ul><li>[x] </li></ul> | [#2893](https://github.com/coreruleset/coreruleset/pull/2893) | [commits](https://github.com/coreruleset/coreruleset/pull/2893/commits) | theMiddleBlue/fix-bb-681L2A1M |  |
| <ul><li>[x] </li></ul> | [#2905](https://github.com/coreruleset/coreruleset/pull/2905) | [commits](https://github.com/coreruleset/coreruleset/pull/2905/commits) | karelorigin/js-func-patch |  |
| <ul><li>[x] </li></ul> | [#2874](https://github.com/coreruleset/coreruleset/pull/2874) | [commits](https://github.com/coreruleset/coreruleset/pull/2874/commits) | franbuehler/fix-sqli-bypass-funct |  |
| <ul><li>[x] </li></ul> | [#2875](https://github.com/coreruleset/coreruleset/pull/2875) | [commits](https://github.com/coreruleset/coreruleset/pull/2875/commits) | franbuehler/fix-sqli-bypass-funct-2 |  |
| <ul><li>[x] </li></ul> | [#2872](https://github.com/coreruleset/coreruleset/pull/2872) | [commits](https://github.com/coreruleset/coreruleset/pull/2872/commits) | franbuehler/fix-942320-conv-data |  |
| <ul><li>[x] </li></ul> | [#2833](https://github.com/coreruleset/coreruleset/pull/2833) | [commits](https://github.com/coreruleset/coreruleset/pull/2833/commits) | coreruleset/remove_redundant_vars |  |
| <ul><li>[x] </li></ul> | [#2819](https://github.com/coreruleset/coreruleset/pull/2819) | [commits](https://github.com/coreruleset/coreruleset/pull/2819/commits) | franbuehler/fix-fp-time |  |
| <ul><li>[x] </li></ul> | [#2834](https://github.com/coreruleset/coreruleset/pull/2834) | [commits](https://github.com/coreruleset/coreruleset/pull/2834/commits) | fzipi/fix-go-ftw-organization-change | Not adding to the CL, not relevant. |
| <ul><li>[x] </li></ul> | [#2818](https://github.com/coreruleset/coreruleset/pull/2818) | [commits](https://github.com/coreruleset/coreruleset/pull/2818/commits) | franbuehler/fix-CVE-2021-40438 |  |
| <ul><li>[x] </li></ul> | [#2809](https://github.com/coreruleset/coreruleset/pull/2809) | [commits](https://github.com/coreruleset/coreruleset/pull/2809/commits) | fzipi/fix-OI91S27Z |  |
| <ul><li>[x] </li></ul> | [#2701](https://github.com/coreruleset/coreruleset/pull/2701) | [commits](https://github.com/coreruleset/coreruleset/pull/2701/commits) | fzipi/fix-941160 |  |
| <ul><li>[x] </li></ul> | [#2817](https://github.com/coreruleset/coreruleset/pull/2817) | [commits](https://github.com/coreruleset/coreruleset/pull/2817/commits) | franbuehler/fix-unicode |  |
| <ul><li>[x] </li></ul> | [#2821](https://github.com/coreruleset/coreruleset/pull/2821) | [commits](https://github.com/coreruleset/coreruleset/pull/2821/commits) | fzipi/be-less-verbose-tests | Not relevant: fixes deprecated ftw runs. |
| <ul><li>[x] </li></ul> | [#2798](https://github.com/coreruleset/coreruleset/pull/2798) | [commits](https://github.com/coreruleset/coreruleset/pull/2798/commits) | fzipi/fix-HOH7M88Q-IJ5N1CXB |  |
| <ul><li>[x] </li></ul> | [#2808](https://github.com/coreruleset/coreruleset/pull/2808) | [commits](https://github.com/coreruleset/coreruleset/pull/2808/commits) | franbuehler/fix-RKJU2TTV |  |
| <ul><li>[x] </li></ul> | [#2816](https://github.com/coreruleset/coreruleset/pull/2816) | [commits](https://github.com/coreruleset/coreruleset/pull/2816/commits) | franbuehler/fix-N9FKP2XQ |  |
| <ul><li>[x] </li></ul> | [#2796](https://github.com/coreruleset/coreruleset/pull/2796) | [commits](https://github.com/coreruleset/coreruleset/pull/2796/commits) | fzipi/2670-catch-alias-builtin |  |
| <ul><li>[x] </li></ul> | [#2801](https://github.com/coreruleset/coreruleset/pull/2801) | [commits](https://github.com/coreruleset/coreruleset/pull/2801/commits) | fzipi/update-932210-list |  |
| <ul><li>[x] </li></ul> | [#2813](https://github.com/coreruleset/coreruleset/pull/2813) | [commits](https://github.com/coreruleset/coreruleset/pull/2813/commits) | coreruleset/add_rule_id_backreferences |  |
| <ul><li>[x] </li></ul> | [#2810](https://github.com/coreruleset/coreruleset/pull/2810) | [commits](https://github.com/coreruleset/coreruleset/pull/2810/commits) | fzipi/iis-error-pages |  |
| <ul><li>[x] </li></ul> | [#2803](https://github.com/coreruleset/coreruleset/pull/2803) | [commits](https://github.com/coreruleset/coreruleset/pull/2803/commits) | fzipi/test-pipeline | Not relevant. |
| <ul><li>[x] </li></ul> | [#2805](https://github.com/coreruleset/coreruleset/pull/2805) | [commits](https://github.com/coreruleset/coreruleset/pull/2805/commits) | coreruleset/consistent_forward_slash_representation |  |
| <ul><li>[x] </li></ul> | [#2802](https://github.com/coreruleset/coreruleset/pull/2802) | [commits](https://github.com/coreruleset/coreruleset/pull/2802/commits) | airween/v4.0/devinitializetxvar |  |
| <ul><li>[x] </li></ul> | [#2677](https://github.com/coreruleset/coreruleset/pull/2677) | [commits](https://github.com/coreruleset/coreruleset/pull/2677/commits) | fzipi/update-932105-data-list |  |
| <ul><li>[x] </li></ul> | [#2806](https://github.com/coreruleset/coreruleset/pull/2806) | [commits](https://github.com/coreruleset/coreruleset/pull/2806/commits) | fzipi/show-logs-container-startup-ci | Not relevant. |
| <ul><li>[x] </li></ul> | [#2572](https://github.com/coreruleset/coreruleset/pull/2572) | [commits](https://github.com/coreruleset/coreruleset/pull/2572/commits) | karelorigin/931130-patch-9LB1ZNRE |  |
| <ul><li>[x] </li></ul> | [#2676](https://github.com/coreruleset/coreruleset/pull/2676) | [commits](https://github.com/coreruleset/coreruleset/pull/2676/commits) | fzipi/update-932100-data-list |  |
| <ul><li>[x] </li></ul> | [#2789](https://github.com/coreruleset/coreruleset/pull/2789) | [commits](https://github.com/coreruleset/coreruleset/pull/2789/commits) | fzipi/remove-user-agentt | Removes detection that never got to see the light. Ignored for changelog. |
| <ul><li>[x] </li></ul> | [#2781](https://github.com/coreruleset/coreruleset/pull/2781) | [commits](https://github.com/coreruleset/coreruleset/pull/2781/commits) | fzipi/fix-2779 |  |
| <ul><li>[x] </li></ul> | [#2786](https://github.com/coreruleset/coreruleset/pull/2786) | [commits](https://github.com/coreruleset/coreruleset/pull/2786/commits) | dune73/update-sponsors | Not adding to Changelog since this is about sponsors and has to be update for release anyways  |
| <ul><li>[x] </li></ul> | [#2785](https://github.com/coreruleset/coreruleset/pull/2785) | [commits](https://github.com/coreruleset/coreruleset/pull/2785/commits) | dune73/update-contributors | Not adding to Changelog since this is only about contributors |
| <ul><li>[x] </li></ul> | [#2784](https://github.com/coreruleset/coreruleset/pull/2784) | [commits](https://github.com/coreruleset/coreruleset/pull/2784/commits) | airween/v4.0/ctheadercheck |  |
| <ul><li>[x] </li></ul> | [#2782](https://github.com/coreruleset/coreruleset/pull/2782) | [commits](https://github.com/coreruleset/coreruleset/pull/2782/commits) | lifeforms/content-encoding-conf | Added PR #2782 to CHANGELOG |
| <ul><li>[x] </li></ul> | [#2780](https://github.com/coreruleset/coreruleset/pull/2780) | [commits](https://github.com/coreruleset/coreruleset/pull/2780/commits) | lifeforms/accept-charset-conf | Added PR #2780 to CHANGELOG  |
| <ul><li>[x] </li></ul> | [#2769](https://github.com/coreruleset/coreruleset/pull/2769) | [commits](https://github.com/coreruleset/coreruleset/pull/2769/commits) | fzipi/fix-3UWMWA6W |  |
| <ul><li>[x] </li></ul> | [#2761](https://github.com/coreruleset/coreruleset/pull/2761) | [commits](https://github.com/coreruleset/coreruleset/pull/2761/commits) | fzipi/implement-prefix-suffix-escapes | Not relevant anymore, PR for old perl regexp-assembly tool. |
| <ul><li>[x] </li></ul> | [#2770](https://github.com/coreruleset/coreruleset/pull/2770) | [commits](https://github.com/coreruleset/coreruleset/pull/2770/commits) | airween/v4.0/devmscpyparserversion | Internal change: bump of the msc_pyparser version. Skipping this change. |
| <ul><li>[x] </li></ul> | [#2768](https://github.com/coreruleset/coreruleset/pull/2768) | [commits](https://github.com/coreruleset/coreruleset/pull/2768/commits) | theMiddleBlue/v4.0/remove-text-plain | Added PR #2768 to CHANGELOG |
| <ul><li>[x] </li></ul> | [#2763](https://github.com/coreruleset/coreruleset/pull/2763) | [commits](https://github.com/coreruleset/coreruleset/pull/2763/commits) | airween/v4.0/ctheadercheck |  |
| <ul><li>[x] </li></ul> | [#2760](https://github.com/coreruleset/coreruleset/pull/2760) | [commits](https://github.com/coreruleset/coreruleset/pull/2760/commits) | dune73/fix-M4IXRHRZ |  |
| <ul><li>[x] </li></ul> | [#2754](https://github.com/coreruleset/coreruleset/pull/2754) | [commits](https://github.com/coreruleset/coreruleset/pull/2754/commits) | azurit/v4.0/Remove_sql_error_match |  |
| <ul><li>[x] </li></ul> | [#2758](https://github.com/coreruleset/coreruleset/pull/2758) | [commits](https://github.com/coreruleset/coreruleset/pull/2758/commits) | coreruleset/add_archive_extensions_comment |  |
| <ul><li>[x] </li></ul> | [#2581](https://github.com/coreruleset/coreruleset/pull/2581) | [commits](https://github.com/coreruleset/coreruleset/pull/2581/commits) | karelorigin/933211-patch-4HF1VE22 |  |
| <ul><li>[x] </li></ul> | [#2731](https://github.com/coreruleset/coreruleset/pull/2731) | [commits](https://github.com/coreruleset/coreruleset/pull/2731/commits) | coreruleset/add_more_php_wrappers |  |
| <ul><li>[x] </li></ul> | [#2747](https://github.com/coreruleset/coreruleset/pull/2747) | [commits](https://github.com/coreruleset/coreruleset/pull/2747/commits) | dune73/fixing-5UXE4RK0-and-Z05OZUCH |  |
| <ul><li>[x] </li></ul> | [#2718](https://github.com/coreruleset/coreruleset/pull/2718) | [commits](https://github.com/coreruleset/coreruleset/pull/2718/commits) | coreruleset/detect_sqlite_compileoption_get |  |
| <ul><li>[x] </li></ul> | [#2729](https://github.com/coreruleset/coreruleset/pull/2729) | [commits](https://github.com/coreruleset/coreruleset/pull/2729/commits) | franbuehler/crs-glob-sqli |  |
| <ul><li>[x] </li></ul> | [#2575](https://github.com/coreruleset/coreruleset/pull/2575) | [commits](https://github.com/coreruleset/coreruleset/pull/2575/commits) | rekter0/v4.0/dev |  |
| <ul><li>[x] </li></ul> | [#2723](https://github.com/coreruleset/coreruleset/pull/2723) | [commits](https://github.com/coreruleset/coreruleset/pull/2723/commits) | coreruleset/php_wrappers | Included twice, for detection of bzip2 and for additional tests |
| <ul><li>[x] </li></ul> | [#2728](https://github.com/coreruleset/coreruleset/pull/2728) | [commits](https://github.com/coreruleset/coreruleset/pull/2728/commits) | lifeforms/busybox-shell |  |
| <ul><li>[x] </li></ul> | [#2727](https://github.com/coreruleset/coreruleset/pull/2727) | [commits](https://github.com/coreruleset/coreruleset/pull/2727/commits) | coreruleset/add_url_file_931130 |  |
| <ul><li>[x] </li></ul> | [#2721](https://github.com/coreruleset/coreruleset/pull/2721) | [commits](https://github.com/coreruleset/coreruleset/pull/2721/commits) | coreruleset/detect_ksh |  |
| <ul><li>[x] </li></ul> | [#2712](https://github.com/coreruleset/coreruleset/pull/2712) | [commits](https://github.com/coreruleset/coreruleset/pull/2712/commits) | coreruleset/compression_commands |  |
| <ul><li>[x] </li></ul> | [#2663](https://github.com/coreruleset/coreruleset/pull/2663) | [commits](https://github.com/coreruleset/coreruleset/pull/2663/commits) | fzipi/update-php-errors-list | Included twice, for adding automation and for updating list |
| <ul><li>[x] </li></ul> | [#2715](https://github.com/coreruleset/coreruleset/pull/2715) | [commits](https://github.com/coreruleset/coreruleset/pull/2715/commits) | fzipi/fix-tests-yaml-string |  |
| <ul><li>[x] </li></ul> | [#2714](https://github.com/coreruleset/coreruleset/pull/2714) | [commits](https://github.com/coreruleset/coreruleset/pull/2714/commits) | coreruleset/add_new_sqlite_test |  |
| <ul><li>[x] </li></ul> | [#2702](https://github.com/coreruleset/coreruleset/pull/2702) | [commits](https://github.com/coreruleset/coreruleset/pull/2702/commits) | franbuehler/xss-js-4A9UJH6G |  |
| <ul><li>[x] </li></ul> | [#2706](https://github.com/coreruleset/coreruleset/pull/2706) | [commits](https://github.com/coreruleset/coreruleset/pull/2706/commits) | franbuehler/crs-sqli-isnot-test |  |
| <ul><li>[x] </li></ul> | [#2708](https://github.com/coreruleset/coreruleset/pull/2708) | [commits](https://github.com/coreruleset/coreruleset/pull/2708/commits) | franbuehler/crs-sqli-likely-test |  |
| <ul><li>[x] </li></ul> | [#2584](https://github.com/coreruleset/coreruleset/pull/2584) | [commits](https://github.com/coreruleset/coreruleset/pull/2584/commits) | terjanq/patch-collate-R5U7LYM2 |  |
| <ul><li>[x] </li></ul> | [#2711](https://github.com/coreruleset/coreruleset/pull/2711) | [commits](https://github.com/coreruleset/coreruleset/pull/2711/commits) | coreruleset/correct_mode_bits | Not including. Just a change to file mode of a rules file |
| <ul><li>[x] </li></ul> | [#2578](https://github.com/coreruleset/coreruleset/pull/2578) | [commits](https://github.com/coreruleset/coreruleset/pull/2578/commits) | rekter0/O3U9AUY4_ | Included twice, for improved detection and for new rule |
| <ul><li>[x] </li></ul> | [#2594](https://github.com/coreruleset/coreruleset/pull/2594) | [commits](https://github.com/coreruleset/coreruleset/pull/2594/commits) | s0md3v/1JVQZ8YO-patch |  |
| <ul><li>[x] </li></ul> | [#2700](https://github.com/coreruleset/coreruleset/pull/2700) | [commits](https://github.com/coreruleset/coreruleset/pull/2700/commits) | fzipi/update-links | Not relevant, outdated links in webpages. |
| <ul><li>[x] </li></ul> | [#2696](https://github.com/coreruleset/coreruleset/pull/2696) | [commits](https://github.com/coreruleset/coreruleset/pull/2696/commits) | fzipi/update-php-config-directives |  |
| <ul><li>[x] </li></ul> | [#2667](https://github.com/coreruleset/coreruleset/pull/2667) | [commits](https://github.com/coreruleset/coreruleset/pull/2667/commits) | fzipi/update-unix-shell-remaining |  |
| <ul><li>[x] </li></ul> | [#2687](https://github.com/coreruleset/coreruleset/pull/2687) | [commits](https://github.com/coreruleset/coreruleset/pull/2687/commits) | azurit/v4.0/dev |  |
| <ul><li>[x] </li></ul> | [#2590](https://github.com/coreruleset/coreruleset/pull/2590) | [commits](https://github.com/coreruleset/coreruleset/pull/2590/commits) | s0md3v/7ALPCT9B | Included twice, for fixing python command detection and for detectinb base64 evasion |
| <ul><li>[x] </li></ul> | [#2669](https://github.com/coreruleset/coreruleset/pull/2669) | [commits](https://github.com/coreruleset/coreruleset/pull/2669/commits) | fzipi/update-windows-powershell-commands | Included twice, for adding automation and for updating the list |
| <ul><li>[x] </li></ul> | [#2668](https://github.com/coreruleset/coreruleset/pull/2668) | [commits](https://github.com/coreruleset/coreruleset/pull/2668/commits) | fzipi/update-php-variables | Included twice, for documentation and for additional PHP variable entries |
| <ul><li>[x] </li></ul> | [#2557](https://github.com/coreruleset/coreruleset/pull/2557) | [commits](https://github.com/coreruleset/coreruleset/pull/2557/commits) | karelorigin/942340-patch-DV2UKLP4 |  |
| <ul><li>[x] </li></ul> | [#2587](https://github.com/coreruleset/coreruleset/pull/2587) | [commits](https://github.com/coreruleset/coreruleset/pull/2587/commits) | karelorigin/934140-UOOMX10R |  |
| <ul><li>[x] </li></ul> | [#2664](https://github.com/coreruleset/coreruleset/pull/2664) | [commits](https://github.com/coreruleset/coreruleset/pull/2664/commits) | fzipi/change-php-response-case-insensitive |  |
| <ul><li>[x] </li></ul> | [#2660](https://github.com/coreruleset/coreruleset/pull/2660) | [commits](https://github.com/coreruleset/coreruleset/pull/2660/commits) | fzipi/v4.0/dev-update-ssrf-lists |  |
| <ul><li>[x] </li></ul> | [#2596](https://github.com/coreruleset/coreruleset/pull/2596) | [commits](https://github.com/coreruleset/coreruleset/pull/2596/commits) | s0md3v/T8GVTLJO |  |
| <ul><li>[x] </li></ul> | [#2662](https://github.com/coreruleset/coreruleset/pull/2662) | [commits](https://github.com/coreruleset/coreruleset/pull/2662/commits) | fzipi/v4.0/dev-remove-usr-bin-unix-data | Included twice, for adding automation and for removing unnecessary prefixes |
| <ul><li>[x] </li></ul> | [#2583](https://github.com/coreruleset/coreruleset/pull/2583) | [commits](https://github.com/coreruleset/coreruleset/pull/2583/commits) | karelorigin/932151-VXH0CIJO |  |
| <ul><li>[x] </li></ul> | [#2656](https://github.com/coreruleset/coreruleset/pull/2656) | [commits](https://github.com/coreruleset/coreruleset/pull/2656/commits) | fzipi/fix-yamllint-error | Not including. Removes a rules file from lint checks |
| <ul><li>[x] </li></ul> | [#2555](https://github.com/coreruleset/coreruleset/pull/2555) | [commits](https://github.com/coreruleset/coreruleset/pull/2555/commits) | karelorigin/934110-patch-6SQKXAJC | Included twice, for detecting octal IP of AWS metadata endpoint and for improving SSRF detection by checking more than jest ARGS |
| <ul><li>[x] </li></ul> | [#2552](https://github.com/coreruleset/coreruleset/pull/2552) | [commits](https://github.com/coreruleset/coreruleset/pull/2552/commits) | wfinn/pidstat |  |
| <ul><li>[x] </li></ul> | [#2567](https://github.com/coreruleset/coreruleset/pull/2567) | [commits](https://github.com/coreruleset/coreruleset/pull/2567/commits) | theseion/xss-bypass-1-functions | Included twice, for detecting `document.domain` and for detecting base64 evasion |
| <ul><li>[x] </li></ul> | [#2609](https://github.com/coreruleset/coreruleset/pull/2609) | [commits](https://github.com/coreruleset/coreruleset/pull/2609/commits) | airween/v4.0/crs-checkrule-auditlogparts |  |
| <ul><li>[x] </li></ul> | [#2635](https://github.com/coreruleset/coreruleset/pull/2635) | [commits](https://github.com/coreruleset/coreruleset/pull/2635/commits) | fzipi/fix-yaml-long-lines | Not including. Removes a rules file from lint checks |
| <ul><li>[x] </li></ul> | [#2564](https://github.com/coreruleset/coreruleset/pull/2564) | [commits](https://github.com/coreruleset/coreruleset/pull/2564/commits) | theseion/make-941230-work-with-regexp-assemble | Not including. Fix for a previous bad commit |
| <ul><li>[x] </li></ul> | [#2599](https://github.com/coreruleset/coreruleset/pull/2599) | [commits](https://github.com/coreruleset/coreruleset/pull/2599/commits) | fzipi/move-protocols-include-data |  |
| <ul><li>[x] </li></ul> | [#2627](https://github.com/coreruleset/coreruleset/pull/2627) | [commits](https://github.com/coreruleset/coreruleset/pull/2627/commits) | oh2fih/oh2fih-npm-shrinkwrap |  |
| <ul><li>[x] </li></ul> | [#2524](https://github.com/coreruleset/coreruleset/pull/2524) | [commits](https://github.com/coreruleset/coreruleset/pull/2524/commits) | Zerorigin/v4.0/dev |  |
| <ul><li>[x] </li></ul> | [#2566](https://github.com/coreruleset/coreruleset/pull/2566) | [commits](https://github.com/coreruleset/coreruleset/pull/2566/commits) | theseion/deconstruct-magic-prefixes |  |
| <ul><li>[x] </li></ul> | [#2538](https://github.com/coreruleset/coreruleset/pull/2538) | [commits](https://github.com/coreruleset/coreruleset/pull/2538/commits) | theseion/fix-name-of-data-file-for-94415x | Not including. Just a fix to a bad previous commit, not of interest. |
| <ul><li>[x] </li></ul> | [#2624](https://github.com/coreruleset/coreruleset/pull/2624) | [commits](https://github.com/coreruleset/coreruleset/pull/2624/commits) | theseion/fix-concatenation | Not including. Pertains to fixes in the old Python version of regexp-assemble |
| <ul><li>[x] </li></ul> | [#2623](https://github.com/coreruleset/coreruleset/pull/2623) | [commits](https://github.com/coreruleset/coreruleset/pull/2623/commits) | theseion/fix-data-file-header | Not including. Just a fix to a bad previous commit, not of interest. |
| <ul><li>[x] </li></ul> | [#2603](https://github.com/coreruleset/coreruleset/pull/2603) | [commits](https://github.com/coreruleset/coreruleset/pull/2603/commits) | terjanq/patch-new-crazy-rule-942520 |  |
| <ul><li>[x] </li></ul> | [#1](https://github.com/coreruleset/coreruleset/pull/1) | [commits](https://github.com/coreruleset/coreruleset/pull/1/commits) | coreruleset/v4.0/dev | Not including. Not a merge from our repository |
| <ul><li>[x] </li></ul> | [#2589](https://github.com/coreruleset/coreruleset/pull/2589) | [commits](https://github.com/coreruleset/coreruleset/pull/2589/commits) | 0xInfection/powershell-fix | Included twice: in new functionality for new rule and fin fixes for improved detection of `powershell` |
| <ul><li>[x] </li></ul> | [#2588](https://github.com/coreruleset/coreruleset/pull/2588) | [commits](https://github.com/coreruleset/coreruleset/pull/2588/commits) | s0md3v/SO8TP6N6 |  |
| <ul><li>[x] </li></ul> | [#2586](https://github.com/coreruleset/coreruleset/pull/2586) | [commits](https://github.com/coreruleset/coreruleset/pull/2586/commits) | 0xInfection/ssh-id-files |  |
| <ul><li>[x] </li></ul> | [#2585](https://github.com/coreruleset/coreruleset/pull/2585) | [commits](https://github.com/coreruleset/coreruleset/pull/2585/commits) | terjanq/patch-php-33574D9R |  |
| <ul><li>[x] </li></ul> | [#2613](https://github.com/coreruleset/coreruleset/pull/2613) | [commits](https://github.com/coreruleset/coreruleset/pull/2613/commits) | coreruleset/revert-2568-patch-new-rule-942520 | Not including. Reverts #2568 in favor of #2603 |
| <ul><li>[x] </li></ul> | [#2579](https://github.com/coreruleset/coreruleset/pull/2579) | [commits](https://github.com/coreruleset/coreruleset/pull/2579/commits) | rekter0/T5BRTP27 |  |
| <ul><li>[x] </li></ul> | [#2577](https://github.com/coreruleset/coreruleset/pull/2577) | [commits](https://github.com/coreruleset/coreruleset/pull/2577/commits) | karelorigin/932330-EEXOE9Q1 |  |
| <ul><li>[x] </li></ul> | [#2576](https://github.com/coreruleset/coreruleset/pull/2576) | [commits](https://github.com/coreruleset/coreruleset/pull/2576/commits) | oct0pus7/941210-patch-183PG5SJ |  |
| <ul><li>[x] </li></ul> | [#2571](https://github.com/coreruleset/coreruleset/pull/2571) | [commits](https://github.com/coreruleset/coreruleset/pull/2571/commits) | terjanq/patch-WW45QEX6 |  |
| <ul><li>[x] </li></ul> | [#2570](https://github.com/coreruleset/coreruleset/pull/2570) | [commits](https://github.com/coreruleset/coreruleset/pull/2570/commits) | karelorigin/942151-patch-ELRK4163 |  |
| <ul><li>[x] </li></ul> | [#2569](https://github.com/coreruleset/coreruleset/pull/2569) | [commits](https://github.com/coreruleset/coreruleset/pull/2569/commits) | karelorigin/932150-BXV8FILT |  |
| <ul><li>[x] </li></ul> | [#2568](https://github.com/coreruleset/coreruleset/pull/2568) | [commits](https://github.com/coreruleset/coreruleset/pull/2568/commits) | terjanq/patch-new-rule-942520 | Not including. Was replaced with #2603 |
| <ul><li>[x] </li></ul> | [#2563](https://github.com/coreruleset/coreruleset/pull/2563) | [commits](https://github.com/coreruleset/coreruleset/pull/2563/commits) | gwen001/unixshell |  |
| <ul><li>[x] </li></ul> | [#2561](https://github.com/coreruleset/coreruleset/pull/2561) | [commits](https://github.com/coreruleset/coreruleset/pull/2561/commits) | gwen001/phpdirectives |  |
| <ul><li>[x] </li></ul> | [#2560](https://github.com/coreruleset/coreruleset/pull/2560) | [commits](https://github.com/coreruleset/coreruleset/pull/2560/commits) | gwen001/lfiosfiles |  |
| <ul><li>[x] </li></ul> | [#2556](https://github.com/coreruleset/coreruleset/pull/2556) | [commits](https://github.com/coreruleset/coreruleset/pull/2556/commits) | karelorigin/942120-patch-4L7DPMMR |  |
| <ul><li>[x] </li></ul> | [#2559](https://github.com/coreruleset/coreruleset/pull/2559) | [commits](https://github.com/coreruleset/coreruleset/pull/2559/commits) | terjanq/patch-942190-LNAYL9MM |  |
| <ul><li>[x] </li></ul> | [#2608](https://github.com/coreruleset/coreruleset/pull/2608) | [commits](https://github.com/coreruleset/coreruleset/pull/2608/commits) | coreruleset/fix-changes-markdown | Not including. Fixes to Mardown syntax in CHANGES.md only |
| <ul><li>[x] </li></ul> | [#2531](https://github.com/coreruleset/coreruleset/pull/2531) | [commits](https://github.com/coreruleset/coreruleset/pull/2531/commits) | swisspost/bugfix/auditlog-parts | Not adding to Changelog, since this is about audit log and we subsequently removed this |
| <ul><li>[x] </li></ul> | [#2605](https://github.com/coreruleset/coreruleset/pull/2605) | [commits](https://github.com/coreruleset/coreruleset/pull/2605/commits) | theseion/make-regexp-assemble-readme-man-page-compatible | Not including. File does no longer exist |
| <ul><li>[x] </li></ul> | [#2606](https://github.com/coreruleset/coreruleset/pull/2606) | [commits](https://github.com/coreruleset/coreruleset/pull/2606/commits) | coreruleset/v4.0/devconvert-changes-markdown |  |
| <ul><li>[x] </li></ul> | [#2601](https://github.com/coreruleset/coreruleset/pull/2601) | [commits](https://github.com/coreruleset/coreruleset/pull/2601/commits) | theseion/fix-use-of-path-object | Not including. Pertains to fixes in the old Python version of regexp-assemble |
| <ul><li>[x] </li></ul> | [#2600](https://github.com/coreruleset/coreruleset/pull/2600) | [commits](https://github.com/coreruleset/coreruleset/pull/2600/commits) | theseion/fix-use-of-path-object | Not including. Pertains to fixes in the old Python version of regexp-assemble |
| <ul><li>[x] </li></ul> | [#2553](https://github.com/coreruleset/coreruleset/pull/2553) | [commits](https://github.com/coreruleset/coreruleset/pull/2553/commits) | terjanq/fix-types | Not adding to Changelog, since this is about legacy regex-assembly |
| <ul><li>[x] </li></ul> | [#2558](https://github.com/coreruleset/coreruleset/pull/2558) | [commits](https://github.com/coreruleset/coreruleset/pull/2558/commits) | coreruleset/update_contribution_guidelines_4.0 |  |
| <ul><li>[x] </li></ul> | [#2534](https://github.com/coreruleset/coreruleset/pull/2534) | [commits](https://github.com/coreruleset/coreruleset/pull/2534/commits) | theseion/regexp-assemble-fixes | Not including. Pertains to fixes in the old Python version of regexp-assemble |
| <ul><li>[x] </li></ul> | [#2546](https://github.com/coreruleset/coreruleset/pull/2546) | [commits](https://github.com/coreruleset/coreruleset/pull/2546/commits) | studersi/v4.1/dev | Not including. Only moves Simon from list of contributors to list of developers |
| <ul><li>[x] </li></ul> | [#2541](https://github.com/coreruleset/coreruleset/pull/2541) | [commits](https://github.com/coreruleset/coreruleset/pull/2541/commits) | airween/v4.1/check-empty-op |  |
| <ul><li>[x] </li></ul> | [#2540](https://github.com/coreruleset/coreruleset/pull/2540) | [commits](https://github.com/coreruleset/coreruleset/pull/2540/commits) | airween/v4.1/fix-missing-rx-ops | Not including. This is a duplicate of another PR that was created for the v4.1 branch |
| <ul><li>[x] </li></ul> | [#2528](https://github.com/coreruleset/coreruleset/pull/2528) | [commits](https://github.com/coreruleset/coreruleset/pull/2528/commits) | theseion/fix-relative-paths-lookup-in-regexp-assemble | Not including. Fixes an issue in the old Python version of regexp-assemble |
| <ul><li>[x] </li></ul> | [#2519](https://github.com/coreruleset/coreruleset/pull/2519) | [commits](https://github.com/coreruleset/coreruleset/pull/2519/commits) | airween/v3.4/devspellfix |  |
| <ul><li>[x] </li></ul> | [#2515](https://github.com/coreruleset/coreruleset/pull/2515) | [commits](https://github.com/coreruleset/coreruleset/pull/2515/commits) | lifeforms/version-4.0.0-rc1 | Mentioned only for the addition of the plugin placeholder files. The PR also changes the CRS version to 4.0.0-RC1. |


This list was generated as follows (above is a random sample, below is the full list generator):

```
$ echo "| *Status*               | *PR*  | *Commits*                      | *Tree* |"; echo "|------------------------|-------|-----------------------------|-----------|"; git log | grep "Merge pull" | tr -d "#" | awk '{print "| <ul><li>[ ] </li></ul> | [#" $4 "](https://github.com/coreruleset/coreruleset/pull/" $4 ") | [commits](https://github.com/coreruleset/coreruleset/pull/" $4 "/commits) | " $6 " |  |"}'
```

### Count checked boxes above

```
$ echo -e "\n Changelog status (as of $(date))"; echo "------------------------------------------------------"; echo -n "  Checked PRs: "; curl https://github.com/coreruleset/coreruleset/wiki/CRSv4-Changelog-List/ -s | grep contains-task-list | grep checked | grep -v "Checked PRs" | wc -l; echo -n "Unchecked PRs: "; curl https://github.com/coreruleset/coreruleset/wiki/CRSv4-Changelog-List/ -s | grep contains-task-list | grep -v checked | wc -l

 Changelog status (as of Mon 16 Oct 18:22:10 BST 2023)
------------------------------------------------------
  Checked PRs: 243
Unchecked PRs: 39
```
