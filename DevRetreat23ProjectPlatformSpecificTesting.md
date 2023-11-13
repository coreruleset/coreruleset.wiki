## Bringing the ModSecurity v3 + Nginx and Coraza Tests into our CI

### Description / Goals

* Bringing the ModSecurity v3 + Nginx tests up to the same level as the ModSecurity v2 + Apache tests
* Do the same with Coraza
* Enable both for the automated GitHub testing starting with CRSv4
* Adding a Coraza container option to our list of official containers
* Extend FTW to support platform specific tests

### Participants

* @airween
* @theMiddleBlue
* @M4tteoP
* @theseion

### nginx

### Nginx failed tests against v4.0/dev branch
```
⏭  skipped 5 tests
👎 62 test(s) failed to run: ["920100-4" "920100-8" "920100-14" "920100-16" "920260-3" "920270-4" "920430-8" "932200-13" "933110-3" "933110-13" "933110-14" "933110-20" "933110-21" "933110-22" "933110-24" "933110-25" "933110-26" "933110-27" "934131-5" "934131-7" "941180-7" "942131-3" "942131-5" "942131-7" "942550-26" "942550-28" "942550-30" "942550-32" "944100-11" "944100-12" "944100-15" "944100-16" "944110-11" "944110-12" "944110-15" "944110-16" "944120-6" "944120-7" "944120-23" "944120-24" "944120-40" "944120-41" "944120-57" "944120-58" "944120-74" "944120-75" "944120-91" "944120-92" "944120-108" "944120-109" "944120-125" "944120-126" "944140-3" "944140-8" "944210-6" "944210-7" "944210-23" "944210-24" "944210-40" "944210-41" "980170-1" "980170-2"]
Error: failed 62 tests
```

### Status end of retreat
We have analysed all the failing tests and documented each with appropriate overrides here: https://github.com/coreruleset/coreruleset/blob/afee93b9a780bb99c57198a8705005bb0b6e8dc4/tests/regression/nginx-overrides.yaml.

## Coraza

### Coraza failed tests agains v4.0/dev branch
```
⏭  skipped 5 tests
👎 12 test(s) failed to run: ["920100-4" "920100-5" "920100-8" "920100-16" "920270-4" "920290-1" "920290-4" "920430-8" "931131-1" "932200-13" "934131-5" "934131-7"]
Error: failed 12 tests
```

### Status end of retreat
We have an open PR that allows us to run our tests suite against `coraza-go` (https://github.com/coreruleset/coreruleset/pull/3377) and we have created the overrides configuration for `coraza-go` (https://github.com/coreruleset/coreruleset/blob/afee93b9a780bb99c57198a8705005bb0b6e8dc4/tests/regression/coraza-overrides.yaml).

We still need to investigate some of the failed tests and compare all failures against Coraza's own test runs (the see some different tests failing).

## httpd

`modsec2-apache` is our reference platform and we assume that tests work against `modsec2-apache`. However, 5 tests are currently disabled for httpd (globally in fact, because the `enabled` option applies to the test for all platforms). We have decided that we will also create an overrides configuration for `modsec2-apache` to handle the disabled tests. The `enabled` option will be deprecated.

## go-ftw / schemas

We are in the process of migrating the test schema to a new version that contains the modifications we have discussed during the retreat, such as `retry_once` (phase 5 race condition workaround), `isolated` (needed for status page project), etc. At the same time we are working on version 1 of the "overrides configuration" schema that we will use to configure runs for specific targets.