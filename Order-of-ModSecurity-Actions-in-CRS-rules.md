This is the recommended order of ModSecurity actions:

```
id
phase
allow | block | deny | drop | pass | proxy | redirect
status
capture
t:xxx
log
nolog
auditlog
noauditlog
msg
logdata
tag
sanitiseArg
sanitiseRequestHeader
sanitiseMatched
sanitiseMatchedBytes
ctl
ver
severity
multiMatch
initcol
setenv
setvar
expirevar
chain
skip
skipAfter
```

The cleanup of the rules is happening for 3.2-dev and tied to issue 1532: https://github.com/coreruleset/coreruleset/issues/1532