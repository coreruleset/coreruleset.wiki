## Recommended Rules Discussion (modsecurity.conf-recommended)

Date: 2021-10-29<br/>
Participants: 6 Dev Retreat participants

This was a 40 minute group discussion.

Discussing the problems with the existing recommended rules:

- JSON Content-Type
    - Current rule doesn't cover all possible JSON types
    - Trustwave didn't want to accept our modification to the JSON 20000x rule: they preferred to add a new rule, 200006
- 200004 - false positives!
    - Multipart unmatched boundary: remove the rule
- 200003 - multipart strict error
    - French-named file uploads can trigger this, due to single quotes filenames (-> French, Italian!) on some browsers triggering `MULTIPART_INVALID_QUOTING` which then also triggers the more general `MULTIPART_STRICT_ERROR`. So the idea would be to ignore `MULTIPART_STRICT_ERROR` and test the individual flags separately with the exception of `MULTIPART_INVALID_QUOTING`. This latter flag check could be enabled via a CRS variable. 
- 200005 - block on PCRE errors
    - In most installations, rule runs too early and never triggers if the recommended rules come before the CRS include directives. Few people understand this rule should be separated form the other 20000x rules and moved past any rule set.

### Our Plan

* Leave the present `modsecurity.conf-recommended` __file__ intact (i.e. don't tell people to remove it)
* Edit the rules via Rule Exclusions (-> remove and replace recommended rules)

Add our own rules (mostly in `crs-setup.conf`):

- 200001: Add our own, better JSON rule
- 200004: Remove it due to lots of false positives
- 200003: Replace it with a better construct
    - Maybe it can be broken up into separate rules: the false positive-prone parts could then be individually excluded
    - Maybe the false positive-prone parts could be broken off into their own rule
- 200005: Leave it intact and add new, second internal error (PCRE match limit error) detection rule in the 949xxx range/file as a scoring rule (Probably 949040; it is not really a detection rule and we want to make sure it really happens right before 949110)
    - Maybe add a new internal error detection rule to handle PCRE match limits with response bodies, maybe in PL 3/4
