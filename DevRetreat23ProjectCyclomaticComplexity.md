## Cyclomatic Complexity

**This project started on Monday, but came to a relative fast end, when it was discovered that Cyclomatic Complexity was a fixed term used in computer science and that it was not possible to do this with ModSec unless implementing it diligently for SecLang. A different approach would be based on the GSoC performance testing framework. So the project stopped.**

### Description / Goals

Incorporating the Cyclomatic Complexity score into all rules based on the number of variables, the type of operators used, the count of transformation functions, as well as the quantity of ctl, setvar operations, and chain occurrences.

### Participants

* n.n.

### Scoring by Entity
#### Variables

0 for only 1 simple variable
1 for looping over 2 or more variables
1 for each collections

Varibale Score Examples:

| Example                    | Score |
| ---                        | --- |
| REQUEST_URI                | 0 |
| ARGS                       | 1 |
| ARGS:foo                   | 1 |
| ARGS:foo\|ARGS:bar         | 3 |
| REQUEST_URI\|SERVER_NAME   | 1 |
| REQUEST_URI\|ARGS          | 2 |






#### Transformation functions

1 or more Transformation function: 1 score
if is there a collection on variable list, then add 1 to score for each trasnfromation function


| Example                                                           | Score |
| ---                                                               | --- |
| REQUEST_URI "@rx foo" "t:uppercase"                               | 1 |
| ARGS "@rx foo" "t:uppercase"                                      | 2 |
| REQUEST_URI\|SERVER_NAME "@rx foo" "t:uppercase"                  | 2 |
| ARGS\|REQUEST_URI "@rx foo" "t:lowercase"                         | 3 | 
| ARGS\|REQUEST_URI "@rx foo" "t:lowercase,t:cmdLine,t:hexDecode,"  | 3 | 

- 1 = base64Decode
- 1 = sqlHexDecode
- 1 = base64DecodeExt
- 1 = base64Encode
- 1 = cmdLine
- 1 = compressWhitespace
- 1 = cssDecode
- 1 = escapeSeqDecode
- 1 = hexDecode
- 1 = hexEncode
- 1 = htmlEntityDecode
- 1 = jsDecode
- 1 = length
- 1 = lowercase
- 1 = md5
- 1 = none
- 1 = normalisePath
- 1 = normalizePath
- 1 = normalisePathWin
- 1 = normalizePathWin
- 1 = parityEven7bit
- 1 = parityOdd7bit
- 1 = parityZero7bit
- 1 = removeNulls
- 1 = removeWhitespace
- 1 = replaceComments
- 1 = removeCommentsChar
- 1 = removeComments
- 1 = replaceNulls
- 1 = urlDecode
- 1 = uppercase
- 1 = urlDecodeUni
- 1 = urlEncode
- 1 = utf8toUnicode
- 1 = sha1
- 1 = trimLeft
- 1 = trimRight
- 1 = trim




Actions
- accuracy
- allow
- append
- auditlog
- block
- capture
- chain
- ctl
    - auditEngine
    - auditLogParts
    - debugLogLevel
    - forceRequestBodyVariable
    - requestBodyAccess
    - requestBodyLimit
    - requestBodyProcessor
    - responseBodyAccess
    - responseBodyLimit
    - ruleEngine
    - ruleRemoveById
    - ruleRemoveByMsg
    - ruleRemoveByTag
    - ruleRemoveTargetById
    - ruleRemoveTargetByMsg
    - ruleRemoveTargetByTag
    - hashEngine
    - hashEnforcement
- deny
- deprecatevar
- drop
- exec
- expirevar
- id
- initcol
- log
- logdata
- maturity
- msg
- multiMatch
- noauditlog
- nolog
- pass
- pause
- phase
- prepend
- proxy
- redirect
- rev
- sanitiseArg
- sanitiseMatched
- sanitiseMatchedBytes
- sanitiseRequestHeader
- sanitiseResponseHeader
- severity
- setuid
- setrsc
- setsid
- setenv
- setvar
- skip
- skipAfter
- status
- t
- tag
- ver
- xmlns
- Operators
- beginsWith
- contains
- containsWord
- detectSQLi
- detectXSS
- endsWith
- fuzzyHash
- eq
- ge
- geoLookup
- gsbLookup
- gt
- inspectFile
- ipMatch
- ipMatchF
- ipMatchFromFile
- le
- lt
- noMatch
- pm
- pmf
- pmFromFile
- rbl
- rsub
- rx
- streq
- strmatch
- unconditionalMatch
- validateByteRange
- validateDTD
- validateHash
- validateSchema
- validateUrlEncoding
- validateUtf8Encoding
- verifyCC
- verifyCPF
- verifySSN
- within


Macro Expansion

