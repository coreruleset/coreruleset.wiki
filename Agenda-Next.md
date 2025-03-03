# Title: Monthly Chat Agenda April 2025 (2025-04-07)

This is the Agenda for the Monthly CRS Chat.

The chat is going to happen on https://owasp.slack.com in the channel #coreruleset on the first Monday of the month (usually), at 20:30 CET (CEST during summer in the Northern Hemisphere). Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happened in the meantime since the chat last month

### Outside development

* FIXME: Please fill in

### Inside development

#### Rules

* FIXME: Please fill in

#### CRS Sandbox

* No news here.

#### Security

* FIXME: Please fill in

#### Plugins

* FIXME: Please fill in

#### Documentation and Public Relations

* We are planning to have an Open WAF day, May 28th 2025 in Barcelona, where [OWASP will hold the AppSec EU 2025](https://owasp.glueup.com/event/owasp-global-appsec-eu-2025-123983/). More details to come.

#### Project Administration and Sponsor relationships

* FIXME: Please fill in

#### Tools

* FIXME: Please fill in

#### Containers

* FIXME: Please fill in

## Project discussions and decisions

* Re-visiting this discussion: How does CRS want to approach `modsecurity.conf-recommended` in the future? The situation is clearly different, now, in 2025.
  * In the past, there was friction with the engine's previous owner (e.g. CRS advocated for enabling rule 200006 (allow JSON subtypes) by default, but we were told 'no'.)
  * We previously discussed the idea that one day CRS could handle everything from `modsecurity.conf-recommended` directly within CRS, so that all config would be in one place and CRS could control which "default" rules to enable/disable.
  * There is also now the potential to work with team ModSecurity to come up with a solution (e.g. keep `modsecurity.conf-recommended` but change the defaults to be more sensible/CRS-friendly).
  * **Why re-open this discussion now?** It follows on from issue 9EA-241022. We removed several default allowed content types (including some "+json" subtypes). The open question remaining was: do we want to enable 'recommended' rule 200006 by default and retire rule 200001? And, more broadly, how do we want to work with/around `modsecurity.conf-recommended` going forwards?
* FIXME: Please fill in

## Rules development, key project numbers

### PRs that have been merged since the last meeting

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.