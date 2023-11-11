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
