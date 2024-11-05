### Discussion

@airween
@matte4p
@dune73
@fzipi
@azurit
@redxanadu

- We presented back the new go-ftw version with quantitative tests.
- There was a discussion about how to optimize the execution, and when to run it in the pipeline.

## Working session

1. We start by getting the numbers of the script version
1. Compare the results of the run with the new compiled version
1. Try to find differences, and if the numbers are around the same
1. Once we have the numbers, we identify possible fixes for the go-ftw engine.

## Numbers are good, what now

1. We need to setup a base number for false positives. Run 10K, 100K, 300K and 1M and set the expected numbers. Numbers might be per-language.
1. Publish the number, it will probably be defined by version?


## Preliminary Results

New gist with script ftw-quantitative-wrapper.sh that wraps the quantitative testing functionality for the 12 most widely used languages plus Hungarian and Slovak.

https://gist.github.com/dune73/2a93fb9a9a53ecb02994e5e73eeb82ed

<pre>
Language Source     Year Sample Ratio (#FPs/sample-size)

ara-ae   web        2017    10K 0.0701
ara      news       2022    10K 0.0534
ara      wikipedia  2021    10K 0.0547
ben-bd   web        2017    10K 0.0118
ben      news       2020    10K 0.0010
ben      wikipedia  2021    10K 0.0160
cmn      wikipedia  2021    10K 0.0173
deu-com  web        2021    10K 0.0190
deu      news       2023    10K 0.0039
deu      wikipedia  2021    10K 0.0128
eng      news       2023    10K 0.0406
eng-uk   web-public 2018    10K 0.0201
eng      wikipedia  2016    10K 0.0275
fra-ch   web        2020    10K 0.0262
fra      news       2023    10K 0.0404
fra      wikipedia  2021    10K 0.0156
hin-in   web        2015    10K 0.0198
hin      news       2022    10K 0.0242
hin      wikipedia  2021    10K 0.0410
hun-hu   web        2019    10K 0.0106
hun      news       2023    10K 0.0034
hun      wikipedia  2021    10K 0.0159
ind-com  web        2018    10K 0.0139
ind      news       2022    10K 0.0100
ind      wikipedia  2021    10K 0.0171
ita-ch   web        2020    10K 0.0241
ita      news       2023    10K 0.0392
ita      wikipedia  2021    10K 0.0139
por      news       2022    10K 0.0618
por-pt   web        2015    10K 0.0305
por      wikipedia  2021    10K 0.0185
rus      news       2022    10K 0.0349
rus      web        2002    10K 0.0070
rus      wikipedia  2021    10K 0.0072
slk      news       2020    10K 0.0172
slk-sk   web        2016    10K 0.0176
slk      wikipedia  2021    10K 0.0121
spa      news       2023    10K 0.0441
spa      web        2016    10K 0.0174
spa      wikipedia  2021    10K 0.0196
urd      newscrawl  2016    10K 0.0190
urd      wikipedia  2021    10K 0.0198
</pre>

Details about rules affected in the gist above.

Many of the higher ratios might be caused by an encoding problem either in the rules 920220 / 920221 or the ftw routines. Team is investigating.

## Matches by rule across all findings

```
921130 1 HTTP Response Splitting Attack
930120 1 OS File Access Attempt
932160 1 Remote Command Execution: Unix Shell Code Found
933100 1 PHP Injection Attack: PHP Open Tag Found
933210 1 PHP Injection Attack: Variable Function Call Found
941100 1 XSS Attack Detected via libinjection
941160 1 NoScript XSS InjectionChecker: HTML Injection
941170 1 NoScript XSS InjectionChecker: Attribute Injection
941390 1 Javascript method detected
942140 1 SQL Injection Attack: Common DB Names Detected
942230 1 Detects conditional SQL injection attempts
932230 2 Remote Command Execution: Unix Command Injection (2-3 chars)
932130 4 Remote Command Execution: Unix Shell Expression Found
932260 4 Remote Command Execution: Direct Unix Command Execution
941130 4 XSS Filter - Category 3: Attribute Vector
942190 4 Detects MSSQL code execution and information gathering attempts
942540 4 SQL Authentication bypass (split query)
932250 5 Remote Command Execution: Direct Unix Command Execution
932370 5 Remote Command Execution: Windows Command Injection
942360 8 Detects concatenated basic SQL injection and SQLLFI attempts
941310 12 US-ASCII Malformed Encoding XSS Filter - Attack Detected (Issue 3933)
930110 13 Path Traversal Attack (/../) or (/.../) (ModSec issue 3294, Coraza issue 1193)
932235 13 Remote Command Execution: Unix Command Injection (command without evasion) (Issue 3932)
933160 15 PHP Injection Attack: High-Risk PHP Function Call Found (Issue 3931)
932380 16 Remote Command Execution: Windows Command Injection (Issue 3930)
942151 18 SQL Injection Attack: SQL function name detected (Issue 3929)
932125 25 Remote Command Execution: Windows Powershell Alias Command Injection  (Issue 3928)
942100 2039 SQL Injection Attack Detected via libinjection (This is very hard in terms of FPs, but the project decided before we do not want to get involved here) 
920220 3850 URL Encoding Abuse Attack Attempt (Issue 3926)
920221 3850 URL Encoding Abuse Attack Attempt (Issue 3926)
```
