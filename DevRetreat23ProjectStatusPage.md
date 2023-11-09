## Status Page

### Description / Goals

* See discussion in 2021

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
  "tests": {
    "successful": integer
    "failed": integer
  },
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
  }
       Setting variables (crs-setup.conf)
        It must be possible to define which HTTP methods are allowed (tx.allowed_methods).
        It must be possible to define which media types are allowed (tx.allowed_request_content_type).
        It must be possible to define which HTTP versions are allowed (tx.allowed_http_versions).
        It must be possible to define which file extensions are allowed (tx.restricted_extensions).
        It must be possible to define forbidden request headers (tx.restricted_headers).
        It must be possible to define which character encodings ("charsets") are permitted as part of the Content-Type header (tx.allowed_request_content_type_charset).
        It must be possible to define a maximum permitted number of request arguments (tx.max_num_args).
        It must be possible to define a maximum permitted length of an individual request argument name (tx.arg_name_length).
        It must be possible to define a maximum permitted length of an individual request argument (tx.arg_length).
        It must be possible to define a maximum permitted combined length of all request arguments (tx.total_arg_length).
        It must be possible to define a maximum permitted uploaded file size (tx.max_file_size).
        It must be possible to define a maximum permitted combined size of all uploaded files (tx.combined_file_sizes).
    Logging
        The implementation must expose at least as much per-transaction logging information as a full error log entry from the reference ModSecurity with Apache platform.
        The implementation must provide access to audit logging functionality.
        The implementation must provide access to debug logging functionality.



```

 




