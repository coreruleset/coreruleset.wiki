# Title: Monthly Chat Agenda August 2025 (2025-08-04)

This is the Agenda for the Monthly CRS Chat.

The chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2025-08-04, at 19:30 UTC. That's the 1st Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happened in the meantime since the chat last month

### Outside development

* A new project was proposed to OWASP called "WAFControl (OWC)", which might be tightly coupled with CRS! 🎉 

This is an excerpt of the proposal:
> While OWASP provides powerful tools like CRS and ModSecurity, there is currently no
official or widely adopted platform for visually managing and tuning WAF behavior in
an integrated, secure, and user-friendly way. Existing solutions are often CLI-based,
fragmented, or lack modern features. OWASP WAFControl fills this gap by offering a
complete web-based GUI that automates CRS installation, enables visual rule editing and
toggling, manages ModSecurity directives, and displays real-time attack data—without
requiring deep technical expertise.
What sets WAFControl apart is its roadmap for innovation: future versions will introduce
enhanced rule customization (beyond CRS), AI-assisted rule recommendations, integrated
system monitoring, alerting capabilities, and deeper analytics. It aims to become the first
fully open-source platform that combines ModSecurity rule management, operational
observability, and security intelligence in one unified dashboard—all accessible to both
DevSecOps professionals and less technical users.

### Inside development

#### Rules

* FIXME: Please fill in

#### CRS Sandbox

* FIXME: Please fill in

#### Security

* FIXME: Please fill in

#### Plugins

* We are in the process of moving all plugin tests to the new format (@EsadCetiner)

#### Documentation and Public Relations

* FIXME: Please fill in

#### Project Administration and Sponsor relationships

* FIXME: Please fill in

#### Tools

* Refactoring and improvements to toolchain

#### Testing incl. Seaweed and many future plans

* No news here.

#### Containers

* We are working on relasing an updated container version for older v3.x versions.

## Project discussions and decisions

* Should we add support for 3rd party WordPress plugins, can we test/maintain support for these plugins, or should we add support purely on a best effort basis with no guarantee that 3rd party plugins will work? https://github.com/coreruleset/wordpress-rule-exclusions-plugin/issues/80

* How should we approach exotic rules that only benefit a tiny number of CRS users? As plugins? High paranoia level?
  (Context: Do we want a PL 1 rule (enabled for all CRS users) that may be of use to a tiny number of users who run web-based LaTeX compilers? See: #4210) https://github.com/coreruleset/coreruleset/pull/4221

* We could add a section to the Website and / or GitHub readme where we reference "friendly" projects, e.g., ModSecurity, Coraza, Etienne's AI rule explainer, Ervin's rule UI, etc.

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #FIXME

We merged FIXME PRs since the last monthly project chat.

### Open issues and PRs

* As of Monday, we have FIXME open issues.
* As of Monday, we have FIXME open pull requests.

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.