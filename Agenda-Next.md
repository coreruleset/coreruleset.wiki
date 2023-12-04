This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2023-12-04, at 20:30 CET. That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2023-12-18. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happend in the meantime since the chat last month

### Outside development

* [OpenCRE](https://www.opencre.org/) got in touch with us. They are interested in our CAPEC tagging.
* [modsecurity-cli](https://github.com/AvalZ/modsecurity-cli) to test rules on the fly if you do not want to use the crs sandbox
* ModSecurity community is getting nervous: [Blog Post 1 with some traction (in Spanish)](https://blog.elhacker.net/2023/11/alternativas-final-proyecto-modsecurity-waf.html), [Blog Post 2 by OpenAppSec continuing FUD campaign](https://www.openappsec.io/post/transitioning-from-modsecurity-waf-to-open-appsec-at-it-creation-netherlands)
* [New ModSec + CRS installation guide from Fedora](https://www.linuxcapable.com/install-modsecurity-owasp-core-rule-set-with-nginx-on-fedora-linux/)


### Inside development

#### Rules

* Additional tests implemented. We have 80% coverage for PL1 with isolated tests now (see status page)

#### CRS Sandbox

* We fixed one problem with the sandbox where the filesystem got full from executions. Cleaning up and adding more disk solved the problem.

#### Security

* Project is discussing a security finding. Fix is unclear so far.

#### Plugins

* A couple of fixes to WP and NextCloud

#### Documentation and Public Relations

* Blog: https://coreruleset.org/20231130/meet-the-crs-team-felipe-the-team-player-on-the-other-side-of-the-atlantic/
* Blog: https://coreruleset.org/20231128/discussions-excursions-and-hard-work-crs-developer-retreat-2023-days-2-7/
* Blog: https://coreruleset.org/20231109/meet-the-crs-team-andrew-the-technical-writer-who-loves-eurovision-and-doom-ii/
* Blog: https://coreruleset.org/20231105/universe-domination-plans-in-budapest-the-crs-developer-retreat-2023-day-1/
* Blog: https://coreruleset.org/20231026/crs-version-4-0-0-release-candidate-2-available/

A blog post to counter Open-AppSec's FUD campaign is in the making.

#### Project Administration and Sponsor relationships

* Swiss Post signed up as sponsor
* OWASP changed the payment provider for reimbursements. So far all looks OK for us.

#### Tools

* Proposal for changelog update automation (https://github.com/coreruleset/coreruleset/pull/3400)

#### Testing incl. Seaweed and many future plans

* ModSecurity3 and Coraza are getting better test coverage with the goal to integrate them into the CI/CD pipeline. Additional deviations of ModSecurity3 identified.
* Quantitative testing made big progress during dev retreat: First overview of open problems in https://github.com/coreruleset/coreruleset/issues/3392

#### Containers

* No changes since last meeting.

#### CRS Status Page

* 80% coverage for PL1 with isolated tests accomplished 
* We have a fully automated PoC for Azure and a manual setup for Cloudflare. Details in https://github.com/coreruleset/coreruleset/wiki/DevRetreat23ProjectStatusPage


## Project discussions and decisions

* Course of action around security issue V3E (issue documented in private security tracker repo, technical details discussed in private dev channel, discussion about course of action during chat)
* Discuss improvement of security process (Vulnerability Disclosure Process? Establishing a Security Team?)
* Define threshold for FPs for CRSv4 (see #3392)
* Backport of fixes in 3.3.5 to 3.2.4.
 

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #3391
* #3388
* #3380
* #3379
* #3302
* #3373
* #3374
* #3372
* #3370
* #3360
* #3365
* #3361
* #3362
* #3366
* #3367
* #3363
* #3357
* #3358
* #3352
* #3356
* #3350

We merged 21 PRs since the last monthly project chat.

## Open PRs

### Open PRs marked *DRAFT* or *work in progress* or *needs action*

* #3395
* #3394
* #3400
* #3378
* #3201
* #3347
* #3292
* #2637

## Separate 2nd Meeting (Monday, 2023-12-18)

* coreruleset/secrules_parsing#43
* FIXME: Agenda to be defined

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.
