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

See [static-description.json on GitHub](https://github.com/coreruleset/status-page/blob/azure/static-description.json).



```
{
"static-description": {
    "paranoia-levels": {
      "blocking-paranoia-level": "limited",
      "detection-paranoia-level": "none"
    },
    "anomaly-scoring": {
      "dynamic-inbound-threshold": "no",
      "dynamic-outbound-threshold": "no"
    },
    "body": {
      "request-body-acccess": "yes",
      "response-body-acccess": "no"
    },
    "rule-exclusions": {
      "exclude-rule-at-configtime": "yes",
      "exclude-parameter-per-rule-at-configtime": "partial",
      "exclude-rule-at-runtime": "no",
      "exclude-parameter-per-rule-at-runtime": "no",
      "exclude-tag-at-configtime": "no",
      "exclude-parameter-per-tag-at-configtime": "no",
      "exclude-tag-at-runtime": "no",
      "exclude-parameter-per-tag-at-runtime": "no"
    },
    "variables": {
      "tx_allowed_methods": "no",
      "tx_allowed_request_content_type": "no",
      "tx_allowed_http_versions": "no",
      "tx_restricted_extensions": "no",
      "tx_restricted_headers": "no",
      "tx_allowed_request_content_type_charset": "no",
      "tx_max_num_args": "no",
      "tx_arg_name_length": "no",
      "tx_arg_length": "no",
      "tx_total_arg_length": "no",
      "tx_max_file_size": "no",
      "tx_combined_file_sizes": "no"
    },
    "logging": {
      "alert-message": "full",
      "debug": "none"
    }
  }
}
