## Status Page Azure Static Description

### Description / Goals

* See [Project Status Page 2023](https://github.com/coreruleset/coreruleset/wiki/DevRetreat23ProjectStatusPage/)

This site explains the values set in the static-description.yaml for Azure.

### More Info

* [Supported versions: 3.2, 3.1, 3.0, or 2.2.9](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-crs-rulegroups-rules)
* [Anomaly Scoring supported](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-crs-rulegroups-rules?tabs=drs21#tuning-of-managed-rule-sets) -> Action per rule can be changed: Log, Block, Anomaly Scoring
* [Anomaly Score Threshold is set to 5 and cannot be changed](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-crs-rulegroups-rules?tabs=drs21#anomaly-scoring).
* Standard Paranoia Level (not configurable) is 2. Tested by @franbuehler


## Report JSON


```
{ 
  "static-description": {
    "metadata": {
      "platform": "<name>",
      "supported-crs-version": "<string>"
    }
    "paranoia-levels": {
      "blocking-paranoia-level": "(full|limited|none)",
      "detection-paranoia-level": "(full|limited|none)"
    },
    "anomaly-scoring": {
      "dynamic-inbound-threshold": "(yes|no)",
      "dynamic-outbound-threshold": "(yes|no)"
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
      "exclude-parameter-per-tag-at-runtime": "(yes|partial|no)"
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
}
