# Title: Monthly Chat Agenda October 2024 (2024-10-07 and 2024-10-21)

This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2024-10-07, at 20:30 CET(/CEST). That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2024-10-21. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happend in the meantime since the chat last month

### Outside development

* CRS dev retreat is happening partially within the OWASP Project summit in Center Parcs. More information in the website https://owaspprojectsummit.org/
* ⚠️ We need to decide which discussions/projects are the ones to focus on the developer retreat, so go to the [2024 retreat topics](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2024-Topics) and add your 👍 to the topic you would like to work while there. Or propose yours! Deadline will be Oct 20th so we can have the agenda filled before our issues chat.

### Inside development

#### Rules

* FIXME: Please fill in

#### CRS Sandbox

* Ongoing work: I've teamed with my colleague RB (@nitrocode) to update the AWS setting for the Sandbox. He will also add his expertise on enhancing the setup (if this can be doneO.

#### Security

* FIXME: Please fill in

#### Plugins

* FIXME: Please fill in

#### Documentation and Public Relations

* FIXME: Please fill in

#### Project Administration and Sponsor relationships

* We invited sponsors to the CRS developer retreat in the UK

#### Tools

* FIXME: Please fill in

#### Testing incl. Seaweed and many future plans

* No news here.

#### Containers

* modsecurity nginx had the geoip/maxmind libraries fixed

#### CRS Status Page

* No news here.

## Project discussions and decisions

* Proposal: if we add your handle/name after the proposals here on this very list it is easy to know who will lead the discussion. Otherwise we start asking, while at the meeting "who add this here?".
* Proposal: move code utils out of the main repo, and any documentation to the docs. For tools, we cannot test them properly, and they are related but they could be siblings to other major tools like ftw or the toolchain. Other stuff should be in the docs.
* When should we / do we want to: retire old CRS rules/detections
  * We could have a full discussion/workshop about this at the dev retreat, if we need more time than 1 meeting (or if this is controversial).
  * This was briefly discussed at a previous meeting. The general consensus was that we want to actively retire old rules/detections.
  * After the original discussion: a [comment](https://owasp.slack.com/archives/CBKGH8A5P/p1722675011104349) from a Coraza developer re: a report that old vulnerabilities are much more actively exploited and problematic than new vulnerabilities.
  * Occasionally, there are other reports / conference talks etc. that share the experience that very old vulnerabilities (10-15+ years old) continue to be actively exploited and still cause real world problems. Consider also: legacy systems (plenty of these still in prod.), systems/devices that cannot be updated (lots of IoT endpoints, embedded devices, etc.).
  * The question here is: *Do we* definitely *want to start removing old detections? Is this wise?*
    * Possible ideas:
      * Metadata: tag old rules/detections (e.g. 'old-vuln', 'discovered-2011', etc.). Old detections are on by default, can easily disable if desired (if user doesn't care about old vulns. and wants maximum performance)
      * Plugin: move old rules/detections to an optional plugin. Old detections are off by default, can add old rules if desired (most users will not do this, so the detections are mostly lost).

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #FIXME

We merged FIXME PRs since the last monthly project chat.

### Open issues and PRs

* Issue [#3914](https://github.com/coreruleset/coreruleset/issues/3914) FP with rule 942360.
* As of Monday, we have FIXME open issues.
* As of Monday, we have FIXME open pull requests.

# Separate 2nd Meeting (Monday, 2024-10-21)

* FIXME: Agenda to be defined

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.