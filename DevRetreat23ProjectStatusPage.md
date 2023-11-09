## Status Page

### Description / Goals

* See [discussion in 2021](https://github.com/coreruleset/coreruleset/wiki/DevRetreat21StatusPage)

### Participants

* fzipi
* redxanadu
* airween
* franbuehler
* dune73

### Links

* Previous work at dev retreat 2021: https://github.com/coreruleset/coreruleset/wiki/DevRetreat21StatusPage
* Status Page repo: https://github.com/coreruleset/status-page
* New issue with missing tests: https://github.com/coreruleset/coreruleset/issues/3351
* Old issue with missing tests: https://github.com/coreruleset/coreruleset/issues/2953

### Tasks

* [x] Do the math with regards to test coverage
* [x] Implement missing tests
* [x] Get pipeline / terraform up and running 
* [x] Get Azure setup up and running
* [ ] Define report JSON
* [x] Run tests
* [ ] Minimal display


## Report JSON

The report JSON is a concatenated JSON file that contains static items that we define by hand and the dynamic test run. That means we run the dynamic test and take the results and concatenate with a set of static entries where we assess the target platform ourselves from time to time. This means we get a single comprehensive json record for a platform on a given day. We can then archive this json record and track changes over time.

```
{ 
  "static-description": {
    "paranoia-levels": {
      "blocking-paranoia-level: "(full|limited|none)",
      "detection-paranoia-level: "(full|limited|none)"
    },
    "anomaly-scoring": {
      "dynamic-inbound-threshold: "(yes|no)",
      "dynamic-outbound-threshold: "(yes|no)"
    },
    "body": {
      "request-body-acccess": "(yes|no)",
      "response-body-acccess": "(yes|no)"
    },
    "rule-exclusions": {
      "exclude-rule-at-configtime": "(yes|partial|no)",
      "exclude-parameter-per-rule-at-configtime": "(yes|partial|no)",
      "exclude-rule-at-runtime": "(yes|partial|no)",
      "exclude-parameter-per-rule-at-runtime": "(yes|partial|no)",
      "exclude-tag-at-configtime": "(yes|partial|no)",
      "exclude-parameter-per-tag-at-configtime": "(yes|partial|no)",
      "exclude-tag-at-runtime": "(yes|partial|no)",
      "exclude-parameter-per-tag-at-runtime": "(yes|partial|no)",
    },
    "variables": {
      "tx_allowed_methods": "(yes|no)",
      "tx_allowed_request_content_type": "(yes|no)",
      "tx_allowed_http_versions": "(yes|no)",
      "tx_restricted_extensions": "(yes|no)",
      "tx_restricted_headers": "(yes|no)",
      "tx_allowed_request_content_type_charset": "(yes|no)",
      "tx_max_num_args": "(yes|no)",
      "tx_arg_name_length": "(yes|no)",
      "tx_arg_length": "(yes|no)",
      "tx_total_arg_length": "(yes|no)",
      "tx_max_file_size": "(yes|no)",
      "tx_combined_file_sizes": "(yes|no)"
    },
    "logging": {
      "alert-message": "(full|partial|none)",
      "debug": "(full|partial|none)"
    }
  },
  "live-tests": {
    "metadata": {
      "platform": "azure",
      "commit": "foo",
      "date": "2023-11-09 17:52:43",
      "success": 75,
      "fail": 44,
      "total": 119
    },
    "run": 119,
    "success": [
      "911100-5",
      "913100-1",
      "920120-1",
      "920170-2",
      ...
    ],
    "failed": [
      "920100-16",
      "920180-1",
      "920210-2",
      "920250-1",
      "920280-1",
      ...
    ],
    "skipped": [
      "911100-1",
      "911100-2",
      "911100-3", 
      ...     
    ],
    "ignored": [],
    "forced-pass": [],
    "forced-fail": [],
    "runtime": {
      "911100-5": 447333206,
      "913100-1": 408786126,
      "920100-16": 411696750,
      ...
    },
    "TotalTime": 51221818351
  }
}