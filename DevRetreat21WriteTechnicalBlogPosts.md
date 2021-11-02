Project lead for this during the dev retreat: @theMiddle

Project lead for this after the dev retreat: @dune73



## Blog Posts

* ✅ Paranoia Levels
* Logs
   * Format / Parsing
   * Monitoring
   * Reporting
   * Dashboard
   * Logging Platforms
      * Splunk
      * Elastic
      * Logrhythm
      * Grader
      * Intellisense
      * Grafana / Loki
      * Telegraph
* rule-ctl.py Script
   * Bulk actions (add/remove/update: tags, transformation functions, setvar, rule variables, rule operator, rule actions, etc...)
   * Use cases
       * update one or more rules exclusion by adding a new `ctl:ruleRemoveTargetByTag=OWASP_CRS;ARGS:pwd` action
       * update one or more rules replacing the `block` action to `pass`
* Plugins
   * Example plugin
   * General
   * Trustworthy users
   * CRS <-> plugins
   * Decode plugin (individual plugins deserve a blog post)
   * Decode known encoded parameters and integrate this into the CRS as plugin
* Major updates -> how to perform
* Docker -> "How we did it"
* Architecture of the demo site / sandbox
* Architecture of the status page
* Various stuff
   * Honeypot
   * CAPEC reports
   * Regexp-Assemble
