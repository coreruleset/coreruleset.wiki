Project lead for this during the dev retreat: @dune73 / @fzipi

Project lead for this after the dev retreat: No real leader, but @fzipi and @airween are working on this and @dune73 is also eager to contribute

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

The following is a list of possible criteria. In a 2nd step, we would then map these criteria on a score map.

1. CRS test suite coverage per-category
    1. How many of the CRS test suite's attack requests (positive tests) are blocked by the implementation as expected?
1. Paranoia levels
    1. It must be possible to set the paranoia level.
    1. It must be possible to set the executing paranoia level.
1. Anomaly scoring
    1. The implementation must allow the use of anomaly scoring mode.
    1. It must be possible to set both the inbound and outbound anomaly score thresholds.
1. Body handling
    1. The implementation must provide access to the request body for inspection by the CRS.
    1. The implementation must provide access to the response body for inspection by the CRS.
1. Rule exclusions
    1. It must be possible to exclude rules at configure time (e.g. `SecRuleRemoveById`).
    1. It must be possible to exclude specific parameters from rules at configure time (e.g. `SecRuleUpdateTargetById`).
    1. It must be possible to exclude rules at runtime (e.g. `ctl:ruleRemoveById`).
    1. It must be possible to exclude specific parameters from rules at runtime (e.g. `ctl:ruleRemoveTargetById`).
1. Setting variables (`crs-setup.conf`)
    1. It must be possible to define which HTTP methods are allowed (`tx.allowed_methods`).
    1. It must be possible to define which media types are allowed (`tx.allowed_request_content_type`).
    1. It must be possible to define which HTTP versions are allowed (`tx.allowed_http_versions`).
    1. It must be possible to define which file extensions are allowed (`tx.restricted_extensions`).
    1. It must be possible to define forbidden request headers (`tx.restricted_headers`).
    1. It must be possible to define which character encodings ("charsets") are permitted as part of the `Content-Type` header (`tx.allowed_request_content_type_charset`).
    1. It must be possible to define a maximum permitted number of request arguments (`tx.max_num_args`).
    1. It must be possible to define a maximum permitted length of an individual request argument name (`tx.arg_name_length`).
    1. It must be possible to define a maximum permitted length of an individual request argument (`tx.arg_length`).
    1. It must be possible to define a maximum permitted combined length of all request arguments (`tx.total_arg_length`).
    1. It must be possible to define a maximum permitted uploaded file size (`tx.max_file_size`).
    1. It must be possible to define a maximum permitted combined size of all uploaded files (`tx.combined_file_sizes`).
1. Logging
    1. The implementation must expose at least as much per-transaction logging information as a full error log entry from the reference ModSecurity with Apache platform.
    1. The implementation must provide access to audit logging functionality.
    1. The implementation must provide access to debug logging functionality.
