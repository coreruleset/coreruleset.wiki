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
* Expand our test cases to obtain full coverage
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
