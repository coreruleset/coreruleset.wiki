Project lead for this during the dev retreat: @dune73 / @fzipi

## Goal of Project

Develop a site with a live representation of the quality of various CRS integrations including native CRS deployments and big integrators like CDNs and cloud providers in a simple scoring system (A to F).

## Architecture

```
+-----------+            +-------------------+
|           |            |                   |
|  DISPLAY  +<-----------+    TEST RUNNER    |
|           |            |                   |
+-----------+            +-------+--+--+-----+
                                 |  |  |
                                 |  |  |
                      +----------+  |  +---------+
                      |             |            |
                      |             |            |
                +-----v----+   +----v----+  +----v----+
                |   WAF    |   |   WAF   |  |   WAF   |
                |CLOUDFLARE|   |  AZURE  |  | APACHE  |
                +----+-----+   +----+----+  +----+----+
                     |              |            |
                     |              |            |
                     +---------------------------+
                                    |
                                    v
                          +-------------------+
                          |                   |
                          +      BACKEND      |
                          |                   |
                          +-------------------+

```

## Essential Tasks for Minimal Viable Product

* Define the criteria to get a certain score
  * Paranoia Levels
  * Anomaly Scoring
  * All 4 types of rule exclusions
* Create the single backend on AWS (OWASP Account)
* Create the test-runner based on go-ftw plus extensions
* Expand our test cases to obtain full coverage: [#2256](https://github.com/coreruleset/coreruleset/issues/2256).
* Display the results
* Setup the WAFs (Proxies) with the first vendor(s)
* Setup the WAFs (Proxies) with the naked Apache / NGINX / Coraza
* Automate everything

## Beyond the Minimal Viable Product

* Complete the vendor list and support them all
* Perfect test cases with tests that can trigger every rule individually. 1 test for every rule that triggers only that rule (this has to include a way to filter our tests so we get a dynamic subset)
* Additional exploit tests are actually issues for CRS and not the focus of the status page
* Optimize the reporting for balanced view:
  * OWASP Top 10
  * CAPEC
  * Enterprise perspective

## Criteria Proposal

* Paranoia levels
  1. It must be possible to set the paranoia level.
  2. It must be possible to set the executing paranoia level.
* Anomaly scoring
  1. The implementation must allow the use of anomaly scoring mode.
  2. It must be possible to set both the inbound and outbound anomaly score thresholds.
* Body handling
  1. The implementation must provide access to the request body for inspection by the CRS.
  2. The implementation must provide access to the response body for inspection by the CRS.
* Rule exclusions
  1. It must be possible to exclude rules at configure time (e.g. `SecRuleRemoveById`).
  2. It must be possible to exclude specific parameters from rules at configure time (e.g. `SecRuleUpdateTargetById`).
  3. It must be possible to exclude rules at runtime (e.g. `ctl:ruleRemoveById`).
  4. It must be possible to exclude specific parameters from rules at runtime (e.g. `ctl:ruleRemoveTargetById`).
* Setting variables (`crs-setup.conf`)
  1. It must be possible to define which HTTP methods are allowed.
  2. It must be possible to define which media types (`Content-Type` header values) are allowed.
  3. It must be possible to define which file extensions are allowed.
  4. It must be possible to define the maximum number of request arguments that are permitted.
* Logging
  1. The implementation must expose at least as much per-transaction logging information as a full error log entry from the reference ModSecurity with Apache platform.
  2. The implementation must provide access to audit logging functionality.
  3. The implementation must provide access to debug logging functionality.