# Status Page

This works picks up from last year's plan on the status page: https://github.com/coreruleset/coreruleset/wiki/DevRetreat21StatusPage

Progress has been very slow, but we have the basic cloud service setup in place.

Repository: https://github.com/coreruleset/status-page.git

## Decisions taken in during the retreat

* We use go-ftw in "cloud" mode for the testing. "Cloud" mode means we do not look at the logs, but only at the status code.
* Start with CRS 4 coverage and will then expand to CRS 3.3. The reason is the limited test coverage, already at CRS 4 because we need to have tests that trigger only a single rule.
* We aim to get full coverage for CRS 4, probably not possible, but it's a goal. Best effort on 3.3.
* We only do paranoia level 1 for now

## Status of the test coverage

Around 2/3 of PL1 rules have a test that is not triggering any additional rules.

Script to determine test coverage: https://github.com/coreruleset/status-page/blob/main/tests/baseline/bin/baseline-test.sh

Issue tracking the writing of missing tests: https://github.com/coreruleset/coreruleset/issues/2953

### Script output

```
$ date
We 02 Nov 2022 18:36:34 CET
$ ./baseline-test.sh | tee /tmp/tmp
911100 ok  (911100-6)
913100 ok  (913100-1)
913110 ok  (913110-1)
913120 ok  (913120-1)
920100 ok  (920100-16)
920120 ok  (920120-1)
920160 NOK (no suitable log_contains test)
920170 ok  (920170-2)
920171 ok  (920171-2)
920180 ok  (920180-1)
920181 NOK (no suitable log_contains test)
920190 NOK (only tests hitting additional rules; test 920190-2 has only 2)
920210 ok  (920210-2)
920220 ok  (920220-1)
920240 ok  (920240-1)
920250 NOK (only tests hitting additional rules; test 920250-1 has only 1)
920260 NOK (only tests hitting additional rules; test 920260-1 has only 1)
920270 ok  (920270-1)
920280 ok  (920280-1)
920290 NOK (no suitable log_contains test)
920310 NOK (only tests hitting additional rules; test 920310-1 has only 1)
920311 NOK (only tests hitting additional rules; test 920311-1 has only 1)
920330 ok  (920330-1)
920340 NOK (only tests hitting additional rules; test 920340-1 has only 1)
920350 ok  (920350-1)
920360 NOK (only tests hitting additional rules; test 920360-1 has only 1)
920370 NOK (only tests hitting additional rules; test 920370-1 has only 1)
920380 NOK (only tests hitting additional rules; test 920380-1 has only 1)
920390 NOK (only tests hitting additional rules; test 920390-1 has only 1)
920400 NOK (no suitable log_contains test)
920410 NOK (ftw error)
920420 ok  (920420-2)
920430 ok  (920430-8)
920440 ok  (920440-1)
920450 ok  (920450-1)
920470 NOK (only tests hitting additional rules; test 920470-1 has only 1)
920480 ok  (920480-7)
920500 ok  (920500-1)
920520 ok  (920520-7)
920530 ok  (920530-2)
920540 ok  (920540-1)
920600 ok  (920600-1)
920610 NOK (no suitable log_contains test)
921110 NOK (only tests hitting additional rules; test 921110-1 has only 1)
921120 NOK (only tests hitting additional rules; test 921120-1 has only 1)
921130 ok  (921130-2)
921140 NOK (no suitable log_contains test)
921150 NOK (only tests hitting additional rules; test 921150-1 has only 1)
921160 ok  (921160-4)
921190 ok  (921190-1)
921200 ok  (921200-4)
921240 ok  (921240-1)
921421 NOK (only tests hitting additional rules; test 921421-1 has only 1)
922100 ok  (922100-1)
922110 ok  (922110-1)
922120 NOK (only tests hitting additional rules; test 922120-1 has only 1)
930100 NOK (only tests hitting additional rules; test 930100-1 has only 1)
930110 ok  (930110-1)
930120 ok  (930120-4)
930130 ok  (930130-1)
931100 ok  (931100-1)
931110 ok  (931110-1)
931120 ok  (931120-1)
932110 ok  (932110-1)
932115 ok  (932115: Windows shell command injection with 'sort': view=image.jpg%26sort < file.txt)
932120 ok  (932120-1)
932125 ok  (932125-1)
932130 ok  (932130-1)
932140 ok  (932140-1)
932150 ok  (932150-1)
932160 NOK (only tests hitting additional rules; test 932160-1 has only 1)
932170 ok  (932170-1)
932171 ok  (932171-2)
932175 NOK (only tests hitting additional rules; test 932175-1 has only 1)
932180 NOK (ftw error)
932230 ok  (932230-7)
932240 NOK (ftw error)
932330 ok  (932330-1)
933100 ok  (933100-1)
933110 ok  (933110-2)
933120 ok  (933120-1)
933130 ok  (933130-2)
933140 ok  (933140-1)
933150 ok  (933150-1)
933160 ok  (933160-2)
933170 ok  (933170-1)
933180 ok  (933180-3)
933200 ok  (933200-1)
933210 ok  (933210-4)
934100 ok  (934100-0)
934101 ok  (934101-3)
934110 ok  (934110-3)
934130 ok  (934130-2)
934150 NOK (only tests hitting additional rules; test 934150-1 has only 1)
934160 ok  (934160-2)
941100 ok  (941100-1)
941110 ok  (941110-5)
941130 NOK (only tests hitting additional rules; test 941130-1 has only 1)
941140 NOK (only tests hitting additional rules; test 941140-3 has only 4)
941160 ok  (941160-3)
941170 NOK (only tests hitting additional rules; test 941170-3 has only 1)
941180 ok  (941180-1)
941190 NOK (only tests hitting additional rules; test 941190-4 has only 2)
941200 NOK (only tests hitting additional rules; test 941200-3 has only 1)
941210 ok  (941210-3)
941220 ok  (941220-1)
941230 NOK (only tests hitting additional rules; test 941230-1 has only 2)
941240 NOK (only tests hitting additional rules; test 941240-1 has only 2)
941250 NOK (only tests hitting additional rules; test 941250-1 has only 3)
941260 NOK (only tests hitting additional rules; test 941260-1 has only 3)
941270 NOK (only tests hitting additional rules; test 941270-1 has only 2)
941280 NOK (only tests hitting additional rules; test 941280-1 has only 2)
941290 NOK (only tests hitting additional rules; test 941290-1 has only 2)
941300 NOK (only tests hitting additional rules; test 941300-1 has only 2)
941310 NOK (only tests hitting additional rules; test 941310-1 has only 1)
941350 ok  (941350-1)
941360 ok  (941360-1)
941370 ok  (941370-2)
941390 ok  (941390-1)
941400 NOK (only tests hitting additional rules; test 941400-1 has only 1)
942100 ok  (942100-2)
942140 ok  (942140-1)
942151 ok  (942151-4)
942160 ok  (942160-1)
942170 NOK (only tests hitting additional rules; test 942170-2 has only 2)
942190 ok  (942190-37)
942220 ok  (942220-1)
942230 ok  (942230-1)
942240 ok  (942240-10)
942250 ok  (942250-1)
942270 NOK (only tests hitting additional rules; test 942270-1 has only 1)
942280 ok  (942280-1)
942290 ok  (942290-1)
942320 ok  (942320-3)
942350 NOK (only tests hitting additional rules; test 942350-1 has only 1)
942360 ok  (942360-1)
942500 NOK (only tests hitting additional rules; test 942500-1 has only 1)
942540 ok  (942540-1)
943100 NOK (only tests hitting additional rules; test 943100-1 has only 5)
943110 ok  (943110-1)
943120 ok  (943120-1)
944100 NOK (only tests hitting additional rules; test 944100-1 has only 2)
944110 ok  (944110-1)
944120 ok  (944120-0)
944130 ok  (944130-0)
944140 ok  (944140-2)
944150 ok  (944150-1)
$ cat /tmp/tmp | col2 | sucspercent
                         Entry        Count Percent
---------------------------------------------------
                           NOK           50  34.01%
                            ok           97  65.99%
---------------------------------------------------
                         Total          147 100.00%
```

_Aliases from netnea.com -> .apache-modsec.alias package_
