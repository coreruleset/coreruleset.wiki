This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2024-02-05, at 20:30 CET. That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2024-02-19. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happend in the meantime since the chat last month

### Outside development

* The new OWASP ModSecurity project maintains a page with [weekly status updates](https://owasp.org/www-project-modsecurity/tab_news)
* OWASP ModSecurity has released version 3.0.12, a security fix for CVE-2024-1019. [Release Notes](https://owasp.org/www-project-modsecurity/tab_cves#cve-2024-1019-2024-01-30). All ModSecurity v3 users are advised to update to 3.0.12.
* CRS developer Andrea theMiddle Menin has left the project and [published a blog post](https://blog.sicuranext.com/modsecurity-path-confusion-bugs-bypass/) disclosing a bug affecting CRS users running CRS v4.0.0-RC1 and v4.0.0-RC2. Users running nightly are not affected. Users on the RC releases are advised to update to nightly. 

### Inside development

#### Rules

* Hard technical bugs with v4 are fixed, what remains is work on FPs (only major rule left is 932236, is being actively discussed) and non-critical bugs.

#### CRS Sandbox

* With Andrea theMiddle Menin pulling out of the project, the Sandbox is a bit in limbo. Development has stalled for several months anyways, but we need to re-organize that.

#### Security

* :wrench: Longstanding problem V3E has been fixed.
* Another decoding problem is on the table. Security implications, but CRS users on stable releases are not affected. We hear OWASP ModSecurity is planning for a solution.
* It has been brought to our attention that Andrea theMiddle Menin has reported security issues that he has reported to CRS before in bug bounty programs. The situation is a bit delicate but with his pulling out of the CRS project the situation is cleared up.

#### Plugins

* FP fixes for NextCloud

#### Documentation and Public Relations

* :memo: Blog post: [A new silver sponsor for CRS: Swiss Post](https://coreruleset.org/20240111/a-new-silver-sponsor-for-crs-swiss-post/)
* :memo: Blog post: [Welcome the newest addition to the OWASP family: ModSecurity!](https://coreruleset.org/20240115/welcome-the-newest-addition-to-the-owasp-family-modsecurity/)
* :mega: CRS got a [shout-out from the CISO of Swiss Post](https://digital-solutions.post.ch/en/e-government/blog/from-bug-bounty-programmes-to-open-source-solutions-and-quantum-computers-what-will-2024-look-like-for-cybersecurity) (the Swiss national post service).
* :pencil2: The CRS team assisted with the [write-up of the ModSecurity CVE, 2024-1019](https://owasp.org/www-project-modsecurity/tab_cves#cve-2024-1019-2024-01-30).

#### Project Administration and Sponsor relationships

* F5 / NGINX has stopped CRS sponsoring. This was expected since they focused more and more on the F5 WAF commercially.
* Sponsoring of United Security Providers from Switzerland has not been properly announced. But their logo is on the website.
* We need to fill 2-3 vacant sponsoring positions to make up for lost sponsoring

#### Tools

* improved generation of go-ftw schemas, now ready to implement logic for running nginx test suite

#### Testing incl. Seaweed and many future plans

* Quantitative testing for false positive on ARGS proves to be very, very helpful, with [lots of improvements](https://github.com/coreruleset/coreruleset/issues/3392#issuecomment-1927152671) made by the team.

#### Containers

* big cleanup of variables
* improvements to encryption (proper separation of frontend / proxy encryption)
* use non-priviledged nginx image
* remove the option to set the user at runtime (never worked properly and doesn't make much sense for containers)

#### CRS Status Page

* On hold until CRSv4 is out


## Project discussions and decisions

* GSoC 2024: Are we taking part again - the question is in fact open
* CRS v4 Release Plan
  - are plugins included in this plan? if yes, which ones?
* #3531 -> PR tries to solve natural language FP in 932236 at PL2 (#3511). BUT if we remove the start of string `^`, 8 tests are failing. Is the removing of `^` safe enough and do we want to adjust the tests (some of them BB)? @franbuehler could work on this from Saturday on again or someone else can take it if that's too late.

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #3528
* #3522
* #3518
* #3462
* #3520
* #3494
* #3519
* #3515
* #3517
* #3516
* #3514
* #3512
* #3506
* #3505
* #3500
* #3513
* #3488
* #3508
* #3507
* #3499
* #3501
* #3411
* #3477
* #3502
* #3473
* #3487
* #3495
* #3492
* #3491
* #3479

We merged 30 PRs since the last monthly project chat.

## Open PRs

### Open PRs marked *DRAFT* or *work in progress* or *needs action*

* #3531
* #3521
* #3489
* #3485
* #3450
* #3292
* #3431
* #3347
* #2637

* As of Monday, we have FIXME open issues.
* As of Monday, we have FIXME open pull requests.

## Separate 2nd Meeting (Monday, 2024-02-19)

* FIXME: Agenda to be defined

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.