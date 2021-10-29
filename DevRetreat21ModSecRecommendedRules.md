## Recommended Rules Discussion (modsecurity.conf-recommended)

Date: 2021-10-29<br/>
Participants: 6 Dev Retreat participants

This was a 40 minute group discussion.

Discussing the problems with the existing recommended rules:

- JSON Content-Type
    - Current rule doesn't cover all possible JSON types
    - Trustwave didn't want to accept our modification to the JSON 20000x rule: they preferred to add a new rule, 200006
- 200004 - false positives!
    - Multipart unmatched boundary
- 200003 - multipart strict error
    - French-named file uploads can trigger this, due to quotes in French language filenames on some browsers
- 200005 - block on PCRE errors
    - Rule runs too early and never triggers if the recommended rules come before the CRS include directives

### Our Plan

Leave the present `modsecurity.conf-recommended` file intact (i.e. don't tell people to remove it)

Add our own rules, probably in `crs-setup.conf`:

- 200001: Add our own, better JSON rule
- 200004: Remove it due to lots of false positives
- 200003: Replace it with a better construct
    - Maybe it can be broken up into separate rules: the false positive-prone parts could then be individually excluded
    - Maybe the false positive-prone parts could be broken off into their own rule
- 200005: Leave it intact and add new, second internal error (PCRE match limit) detection rule in the 949xxx range/file
    - Maybe add a new internal error detection rule to handle PCRE match limits with response bodies, maybe in PL 3/4