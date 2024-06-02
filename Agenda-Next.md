This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2024-05-06, at 20:30 CEST. That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2024-05-20. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happened in the meantime since the chat last month

### Outside development

* Blog posts that mention OWASP CRS  found by dev-on-duty, to be added for the next meeting (external references):

- https://twitter.com/20iUnlimited/status/1795804063444910383 (Link to https://www.20i.com/blog/modsec/): Rough overview, does not go into depth. Explains how to write a SecRule using an example.
- https://twitter.com/prod42net/status/1795272715131138419 - Link to https://dev.to/henri_sekeladi/whitelisting-specific-paths-on-modsecurity-3-with-owasp-rules-39d5 (rule exclusion example with a path)
- https://twitter.com/prod42net/status/1795272708898333151 -> Link to https://dev.to/henri_sekeladi/install-modsecurity-owasp-crs-for-nginx-webserver-on-centos-7-4fgo 
- https://twitter.com/prod42net/status/1795272706331406484 -> Link to https://dev.to/henri_sekeladi/install-nginx-with-modsecurity-3-owasp-crs-on-ubuntu-2204-5d6l (I think they use the bad NGINX by Ondrej PPA here -> should we say something? Also see https://owasp.slack.com/archives/CBKGH8A5P/p1706108836492279. Not entirely sure if I got this right)

### Inside development

#### Rules

* FIXME: Please fill in

#### CRS Sandbox

* A lot of work have been done to restore the Sandbox using the latest container versions
  - now it should be blocking using 403 back again
  - started the effort to bring back Coraza to the sandbox

#### Security

* FIXME: Please fill in

#### Plugins

* [Fake Bot Plugin](https://github.com/coreruleset/fake-bot-plugin)
  * marked as 'tested'
  * version 1.0.0 released
* [Google OAuth2 Plugin](https://github.com/coreruleset/google-oauth2-plugin)
  * version 1.0.0 released

#### Documentation and Public Relations

* New website is live!
  - still need to fix some cross postings

#### Project Administration and Sponsor relationships

* FIXME: Please fill in

#### Tools

* Nearly done with platform overrides

#### Testing incl. Seaweed and many future plans

* Seaweed was failing on older python versions
  - trying to catch up and use regular nuclei + simpler scripting (jq? yq?)

#### Containers

* New versions out with:
  - removed modsecurity setup override and now we use the default modsecurity.conf-recommended as base.
  - new variables have been introduced to support this change, now making everything in that file configurable with env vars.

#### CRS Status Page

* FIXME: Please fill in

## Project discussions and decisions

* [#3683](https://github.com/coreruleset/coreruleset/pull/3683) - introduction of new labels to automate changelog generation for release notes
* What will happen if we merge lfi-os-files.data and restricted-files.data into one file?
* https://github.com/coreruleset/coreruleset/issues/2127
* https://github.com/coreruleset/coreruleset/issues/3297
* https://github.com/coreruleset/coreruleset/issues/3239 Looks like we never got into the next steps needed here.

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #3688
* #3689
* #3691
* #3690
* #3663
* #3685
* #3686
* #3681
* #3682
* #3680
* #3674
* #3678
* #3671
* #3664
* #3677
* #3669
* #3667
* #3668
* #3665
* #3648
* #3649
* #3662
* #3660
* #3661
* #3657
* #3653
* #3651

We merged 27 PRs since the last monthly project chat.

## Open PRs

### Open PRs marked *DRAFT* or *work in progress* or *needs action*

* #2637
* #3292
* #3450
* #3687
* #3646
* #3645
* #3683
* #3638
* #3650

* As of Monday, we have FIXME open issues.
* As of Monday, we have FIXME open pull requests.

## Separate 2nd Meeting (Monday, 2024-05-20)

* https://github.com/coreruleset/coreruleset/issues/2500
* https://github.com/coreruleset/coreruleset/issues/2751

* https://github.com/coreruleset/coreruleset/issues/3721 (fp with `space(` -> question: extend rule to match `space(\d` - I (franbuehler) would say no, not so common fp!

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.
