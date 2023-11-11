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

See [static-description.json on GitHub](https://github.com/coreruleset/status-page/blob/main/azure/static-description.json).

### Explained

* "paranoia-levels"
  * "blocking-paranoia-level": "limited" -> PL is set to 2 and cannot be changed
  * "detection-paranoia-level": "none" -> not configurable
* "anomaly-scoring": 
  * "dynamic-inbound-threshold": "no" -> not configurable
  * "dynamic-outbound-threshold": "no" -> not configurable
* "body": 
  * "request-body-acccess": "yes"
  * "response-body-acccess": "no" -> not configurable
* "rule-exclusions": 
  * "exclude-rule-at-configtime": "yes"
  * "exclude-parameter-per-rule-at-configtime": "partial" -> Only Headers, Cookies and Args can be removed. REQUEST_BODY and REQUEST_FILENAME for example are not removable.
  * "exclude-rule-at-runtime": "no" -> own rules can be written, but a ruleRemoveById ctl action doesn't exist.
  * "exclude-parameter-per-rule-at-runtime": "no" -> own rules can be written, but a ruleRemoveTargetById ctl action doesn't exist.
  * "exclude-tag-at-configtime": "no" -> 
  * "exclude-parameter-per-tag-at-configtime": "no" -> Only Headers, Cookies and Args can be removed. No tags.
  * "exclude-tag-at-runtime": "no" -> own rules can be written, but a ruleRemoveByTag ctl action doesn't exist.
  * "exclude-parameter-per-tag-at-runtime": "no" -> own rules can be written, but a ruleRemoveTargetByTag ctl action doesn't exist.
* "variables": 
  * "tx_allowed_methods": "no" -> 
  * "tx_allowed_request_content_type": "no" -> no possibility to set variables. The whole rule has to be removed.
  * "tx_allowed_http_versions": "no" -> same here
  * "tx_restricted_extensions": "no" -> same here
  * "tx_restricted_headers": "no" -> same here
  * "tx_allowed_request_content_type_charset": "no" -> same here
  * "tx_max_num_args": "no" -> same here
  * "tx_arg_name_length": "no" -> same here
  * "tx_arg_length": "no" -> same here
  * "tx_total_arg_length": "no" -> same here
  * "tx_max_file_size": "no" -> same here
  * "tx_combined_file_sizes": "no" -> same here
* "logging": 
  * "alert-message": "full"
  * "debug": "none" -> not available

