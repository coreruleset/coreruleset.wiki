# Renaming the Project

Our long name "OWASP ModSecurity Core Rule Set" does not cover Coraza and all the non-ModSec WAFs. Additionally, Core Rule Set did not really catch on with our audience.

We discussed a new name on at least 4 occasions. We mostly agreed that ModSecurity should be removed and that "CRS" / "Core Rule Set" would be better. But half of the attendees wanted to adopt a completely new name. Among dozens of new names, "LASR" / "Layer 7 Application Security Rules" was seen as the best contender. Yet we did not manage to reconcile the two parties and we did not find a solution.

So we decided to go with the minimal version and team LASR promises to add the renaming discussion to the agenda next year. In the meantime, the following resolution found a majority.


**After much discussion, we are not able to settle on a completely new name.**

**We agree unanimously that we want to drop ModSecurity from the name and use CRS mainly.**

This is a minimal change that we communicate, but it will not lead to account and domain changes. Also the rules are not being touched.





Date: 2023-11-08<br/>

Participants: 9 Dev Retreat participants

This was a 120 minute group discussion.

## Discussion

```
Voting process

Step 1: Vote on completely new cool name
!! Regula
Firefly
Stormbird
Curated Rule Set
Frontrow
Open Security Rules (<-!-> Open-AppSec)
Application Security Rules
Frontline
Smart Rules
QASR Application Security Rules (QASR)
LASR (L7ASR)

Step 2: Vote on Core Rule Set variant name
OWASP Core Rule Set
OWASP WAF Core Rule Set
OWASP WAF Rule Set
OWASP CRS

Step 3: Final Vote:
- OWASP ModSecurity Core Rule Set
- CRS group
- <new cool name 1>
- <new cool name 2>
- <new cool name 3>
```


# Pros and cons

## LASR

|**Pros**             | **Cons**  |
|-----------------|----------------|
| Iconic acronym   | lasr.org not available |
| Communicates what we do | GitHub name not available |
| Has security in the name | Not the “coolest” name |
| No similar name with security context | Need to rename lots of things |
| New identity, independent of ModSecurity | Clash with other cyber products / projects using Laser name or metaphor |
| Vendors can not cheat by using "core rule set" and making users think they are using "Core Rule Set" | Big name change may delay release |
| | Will harm uptake / adoption of release |
| | Big name change is piling up big changes coming with ModSec, new release plan, new rule language, more then many can chew |
| | LASER has an aggressive connotation but we're a "defensive" project |

## CRS

|**Pros**             | **Cons**           |
|-----------------|----------------|
| Known in the community | Not very memorable |
| Need to rename only few things | Name clash with Christian Relief Services |
| We can concentrate on development again | crs.org not available |
| Option to play around with meaning | “Name change” probably not clear. As long as it’s CRS, it will be associated with ModSecurity (for some at least) |
|   | No clear meaning anymore (“core” of what?) |