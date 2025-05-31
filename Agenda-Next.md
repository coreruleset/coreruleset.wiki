This is the Agenda for the Monthly CRS Chat.

The chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, May 5th, 2025, at 20:30 CET (CEST during summer in the Northern Hemisphere). That's the 1st Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happened in the meantime since the chat last month

### Outside development

### Inside development

#### Rules

* FIXME: Please fill in

#### CRS Sandbox

#### Security

* FIXME: Please fill in

#### Plugins

* FIXME: Please fill in

#### Documentation and Public Relations

* New blog post by @michelamaria :clap: https://coreruleset.org/20250415/false-negatives-false-positives-how-the-crs-team-decide-when-to-add-or-modify-rules-and-when-we-decide-not-to-add-them/

#### Project Administration and Sponsor relationships

#### Tools

* Important bug fix to regex generation https://github.com/coreruleset/crs-toolchain/pull/222

#### Testing incl. Seaweed and many future plans

* No news here.

#### Containers

* FIXME: Please fill in

## Project discussions and decisions

* We got [this PR](https://github.com/coreruleset/coreruleset/pull/4145) for SSTI at PL2: `@rx \{\{.*\}\}`. A very similar rule [941380](https://github.com/coreruleset/coreruleset/blob/6a9bf20bd9aeb2e211a99d299dadd1a2afedcbef/rules/REQUEST-941-APPLICATION-ATTACK-XSS.conf#L1065C113-L1065C124) already exists at PL2: @rx `{{.*?}}`. Do we want to drop the rule 941380 and create this new rule in file 934-attack-generic instead of 941-xss? Or do we extend the existing rule 941380 with `t:removeWhiteSpace` and maybe other characteristics mentioned in the PR?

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