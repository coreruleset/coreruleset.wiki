# FP probability scores

The idea is to add a "false positive score" to each rule.
Use cases:
- check score changes in PRs to detect performance deteriorations, possible breaking changes
- give users some guidance on how rule changes will impact them when upgrading CRS versions
- give indication during analysis as to how likely it is that a hit could be an FP
- base paranoia level on FP score instead of the current gut feel

Notes:
- 930 (+) rules to start (ARGS, REQUEST_BODY)
- unclear what scoring system to use:
  - percentage
  - 1K/M, 5K/M, 50K/M
- where to add the meta data
  - tag -> processing overhead
  - maturity -> not enough room for the information we want to store
  - "SecLang" meta data