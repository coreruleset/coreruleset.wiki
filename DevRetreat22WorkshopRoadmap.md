# 2022 Roadmap Discussion and Workshop

**Date and location**: 2022-10-30, CRS Dev Retreat, Villa Cagnola, Italy

**Participants**:<br>
* Andrea Menin, dev
* Andrew Howe, dev
* Christian Folini, Co-Lead
* Christoph Hansen, dev
* Ervin Hegedus, dev
* Felipe Zipitría, Co-Lead
* Franziska Bühler, dev
* Karel Knibbe, guest
* Max Leske, dev
* Paul Beckett, dev
* Walter Hop, Co-Lead
* Matteo Pace, guest

This was a lose 90min discussion stressing the following points:

## Review of last year's roadmap decisions / statements; interleaved with current status / plans

See https://github.com/coreruleset/coreruleset/wiki/DevRetreat21PlanningWorkshop

* We are still unsure about the future of ModSecurity. Our proposal to bring ModSecurity under the OWASP umbrella before the announced EOL by owner Trustwave was rejected. We are unwilling to fork, but we are confident somebody will keep the ModSecurity project running after EOL.
* The weaker ModSecurity becomes, the bigger the importance of Coraza. Coraza has moved to become an OWASP project and an NGINX port is in the making, yet nowhere near production level. 
* We still want to look beyond ModSecurity and namely ModSec's rule languge, but with the bug bounty findings and the big amound of work into CRS4, we did not take any actions in this regard.
* Confirmation: The intelligence of CRS is all in the rules. And the rules should become more independent from the rule language.
* Move away from PCRE is complete.
* Libinjection is still a major pain point, but we are reluctant to invest ourselves here. Also Libinjection has been handed over to a small team around ex Trustwave employee Felipe "Zimmerle" Costa. Little movement coming out of that team.
* If prioritizing our investment into external projects, it would rather be Coraza->NGINX than libinjection.
* Yet we no longer believe that we can replace libinjection with regex
* We confirm the decision to stay with OWASP. It is painful and a lot of things are very tedious, but so far it always worked in the end and it's a price we as a project are willing to pay to be part of a larger family and profit from the brand.
* OWASP has agreed to pay Christian for coordination, administration, etc. This is supposed to continue in 2023 (https://github.com/coreruleset/coreruleset/wiki/Paid-project-coordination). This is money CRS earns via sponsoring.
* We still do not want to do video meetings and continue to do chats.
* We did not explore GitHub projects so far, but we see a growing need.

## More about Coraza

* There is a big risk for memory leaks on Coraza->NGINX. Stabilizing this will be difficult and takes dedication.
* CRS sees a potential in paying for an interested party / dev to polish this port to production use.
* If that scheme is successful, we want to try the same approach to Coraza->Apache.

## Basic project organization

* CRS is growing beyond the rule set and we listed the various aspects / areas / subprojects.
* We want to avoid losing cohesion within the project because of people no longer identifying with the central goal.
* One way this might happen is if we create a 3-level organization (overall lead, subproject lead, dev). We want to avoid this.
* Instead, sub-projects are meant to organize themselves without a formal leader.
* The monthly meeting will evolve. Sub-projects are meant to report a brief status and open questions of general interest to this central monthly meeting.
* The monthly meeting will discuss open questions of general interests.
* The monthly meeting will usually not discuss status messages. But they are part of the agenda so everybody sees them.
* CRS rules / PR discussions will get less room in the meeting. So we only discuss those PRs that need to be discussed. The rest is handled outside the general meeting. 

**List of subprojects**

This list includes those devs that are interested in a certain area. They are asked to work together to report back to the monthly main project agenda from now on.

* Rules
  * Every CRS dev
* CRS Sandbox
  * theMiddle
  * fzipi
* CRS Bug Bounty and Security
  * FIXME: Not defined
* Plugins
  * azurit
  * dune73
  * lifeforms
  * theMiddle
  * theseion
* Documentation and Public Relations
  * RedXanadu
  * Alessandro
  * dune73
  * fzipi
  * theseion
* Project Administration and Sponsor relationships
  * dune73
  * lifeforms
  * fzipi
* Tools
  * **include**
    * ftw / go-ftw
    * msc_pyparser
    * github actions
    * crs-toolchain
    * ...
  * **participants**
    * airween
    * theseion
    * fzipi
    * karelorigin
* Testing incl. Seaweed and many future plans
  * fzipi
  * Matteo
  * 53cur3M3
* Containers
  * fzipi
  * theseion
  * franbuehler
  * 53cur3M3
* CRS Status Page
  * dune73
  * airween
  * fzipi
  * RedXanadu
  * franbuehler
