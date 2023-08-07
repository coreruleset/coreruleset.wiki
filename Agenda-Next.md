## Title:  Monthly Chat Agenda August 2023 (2023-08-07 and 2023-08-21)

---

This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2023-08-07, at 20:30 CET. That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2023-08-21. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happened in the meantime since the chat last month

### Outside development

* :lady_beetle: Trustwave announced a [DoS vulnerability in ModSecurity v3](https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/modsecurity-v3-dos-vulnerability-in-four-transformations-cve-2023-38285/) (CVE-2023-38285) affecting several transitions.
  * ModSecurity [v3.0.10 released](https://github.com/SpiderLabs/ModSecurity/releases/tag/v3.0.10) to fix the problem.
  * We released a [blog post](https://coreruleset.org/20230802/libmodsecurity3-cve-2023-38285-affecting-crs-users/) advising our users to update if on the ModSec 3 release line. 
* The CRS dev retreat 2023 subscription is on: https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2023

### Inside development

#### Rules

* **New CRS release!** :tada: [v3.3.5 released](https://github.com/coreruleset/coreruleset/releases/tag/v3.3.5) (fix for CVE-2023-38199, PL scoring fix, tidying via linter, _big_ quality of life improvements with testing)
* Wordlist updates are very close to being finished. 2-3 PRs and we're done

#### CRS Sandbox

* Sandbox died unexpectedly. @theMiddle stated he is working on monitoring of availability.

#### Security

* [CVE-2023-38199 – Multiple Content-Type Headers](https://coreruleset.org/20230717/cve-2023-38199-multiple-content-type-headers/) required a [CRS 3.3.5 release](https://coreruleset.org/20230724/crs-version-3-3-5-released/) to fix (security issue reference C9K).
* As mentioned above, libmodsecurity3, aka ModSecurity v3, issue in CVE-2023-38285 ([see our blog post for a full write-up](https://coreruleset.org/20230802/libmodsecurity3-cve-2023-38285-affecting-crs-users/))

#### Plugins

* Nextcloud rule exclusion plugin continues to be improved
* :scroll: Do we need a policy or guidelines for when / how to create plugin releases? -> Added to open discussions below

#### Documentation and Public Relations

* _Three_ blog posts in the last month! :fire:
  * [CVE-2023-38199 – Multiple Content-Type Headers](https://coreruleset.org/20230717/cve-2023-38199-multiple-content-type-headers/)
  * [CRS version 3.3.5 released](https://coreruleset.org/20230724/crs-version-3-3-5-released/)
  * [libmodsecurity3 CVE-2023-38285 affecting CRS users](https://coreruleset.org/20230802/libmodsecurity3-cve-2023-38285-affecting-crs-users/)

#### Project Administration and Sponsor relationships

* Summer 2023 sponsoring newsletter went out. See shared drive

#### Tools

* Released Docker images for 3.3.5
* PRs open for fixing `autocomplete_headers` and excessive logging in go-ftw v0.6.1

#### Testing incl. Seaweed and many future plans

* GSoC project with a performance testing framework is coming along nicely
* Seaweed etc on hold until CRS v4 is out

#### Containers

* FIXME: Please fill in

#### CRS Status Page

* On hold until CRS v4 is out

## Project discussions and decisions

* :sunrise_over_mountains: Do we want to formally sunset support for the CRS 3.2.x release line?
  * We still [formally support 3.2.x](https://github.com/coreruleset/coreruleset/blob/v4.0/dev/SECURITY.md) but we elected *not* to do a 3.2.x release for the recent fix release.
  * We need to either formally sunset 3.2.x or we need to actually support it! Currently, to say that we support it is misleading.
* :monocle_face: It's time to have the agreed [six-month review](https://github.com/coreruleset/coreruleset/issues/3037#issuecomment-1369168374) of https://github.com/coreruleset/coreruleset/pull/2948 (disabling auto-closure of inactive issues).
  * We currently have **109** open issues.
  * December 2022 (closest stats I could find to the January decision to disable auto-closure), we had 109 open issues, so the situation has not noticeably improved or deteriorated, by the numbers.
* @theseion: finally opened draft PR for last rule update task. Tests still need to be fixed and some cleanup is necessary, but I'd like some feedback at this stage (https://github.com/coreruleset/coreruleset/pull/3276).
* Do we need a policy or guidelines for when / how to create plugin releases?
* [PR 3273 : PHP function names](https://github.com/coreruleset/coreruleset/pull/3273) - Several decisions need to be taken in order to finish this wordlist update PR
* [Issue 3272 : 942140](https://github.com/coreruleset/coreruleset/issues/3272) - Adjust PL pf 942140
* @m4tteoP: [Issue 3266](https://github.com/coreruleset/coreruleset/issues/3266) - Different `multiline` behaviours

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #FIXME

We merged FIXME PRs since the last monthly project chat.

### Open issues and PRs

* As of Monday, we have 105 open issues.
* As of Monday, we have 11 open pull requests.

# Separate 2nd Meeting (Monday, 2023-08-21)

* https://github.com/coreruleset/coreruleset/issues/3272

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.