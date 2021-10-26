## Discussing how to avoid future CVEs after CVE-2021-35368

Date: 2021-10-26<br/>
Participants: 10 Dev Retreat participants

This was a 70 minute group discussion.

The following ways to avoid future CVEs were discussed:

* **Rule exclusion packages moving to plugins.** The plan was still to move all rule exclusion packages out of the main Core Rule Set and into separate plugins in separate repositories. This would mean that any future vulnerabilities found in rule exclusion packages would automatically _not_ affect all CRS users.
* **Disallow certain constructs, e.g. `ctl:requestBodyAccess=Off`.**
* **Checklist for reviewing every rule.** It was agreed that a checklist should be created containing a series of points to check against when reviewing rules. This could include things like n
* **Bug bounty program.**