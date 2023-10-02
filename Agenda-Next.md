_Link to the agenda issue: https://github.com/coreruleset/coreruleset/issues/3280_

#  Monthly Chat Agenda October 2023 (2023-10-02 and 2023-10-16)

This is the Agenda for the two Monthly CRS Chats.

The general chat is going to happen on https://owasp.slack.com in the channel #coreruleset on Monday, 2023-10-02, at 20:30 CET. That's the 1st Monday of the month. A separate issue chat is happening at the same location, same time on Monday, 2023-10-16. That's the 3rd Monday of the month. Please note that we have a [CRS calendar](https://calendar.google.com/calendar/u/0/embed?src=c_glsll5etlmcb3it0k433fcl5rc@group.calendar.google.com) (maintained by @fzipi).

Archived previous meetings and their decision are [here](https://github.com/coreruleset/project-chat-archive/blob/master/README.md).

## What happend in the meantime since the chat last month

### Outside development

* [Bunkerweb](https://github.com/bunkerity/bunkerweb): Open Source WAF with CRS integration, based on NGINX but Coraza option exists
* Ingress-nginx maintainer Ricardo Katz stated they are looking to replace ModSec with Coraza and discussed some options (OWASP Slack, channel Coraza, Sep 18)
* JC from Coraza did a [presentation](https://speakerdeck.com/jcchavezs/securing-modern-apps-with-zero-trust-and-next-gen-web-application-firewall) at the Linux Foundation Open Source summit
* [Blog Post](https://coreruleset.org/20230921/crs-performance-framework-a-gsoc-2023-project/) covering the CRS performance framework (= CRS GSoC 2023 project)
* [Very poor blog post](https://www.openappsec.io/post/how-to-switch-to-a-modsecurity-waf-alternative-before-it-is-eol-in-march-2024) calling for replacing ModSecurity / CRS with some next gen AI commercial technology from Checkpoint (with a name that sounds like open source).


### Inside development

#### Rules

* :chart_with_downwards_trend: The performance boost "skip" rule in REQUEST-941-APPLICATION-ATTACK-XSS.conf was discovered to be broken in ModSecurity v3 (as v3 cannot exclude a rule range in a ctl action!). This has been observed to have a **big** performance impact. #3302 will resolve this.

#### CRS Sandbox

* FIXME: Please fill in

#### Security

* 2 new minor security reports, one about old ftw, one about DMARC von coreruleset.org

#### Plugins

* FIXME: Please fill in

#### Documentation and Public Relations

* FIXME: Please fill in

#### Project Administration and Sponsor relationships

* Jitendra Patros / @xhoenix has been promoted CRS dev
* A GOLD sponsor we expected to retain in 2023 is pulling out, at least for 2023 

#### Tools

* crs-toolchain 1.4.0 has been released

#### Testing incl. Seaweed and many future plans

* GSoC project providing a performance testing framework has been completed (see above)

#### Containers

* 3 new configurable env variables for Apache container:

```
SERVER_TOKENS: This directive was already set in apache/Dockerfile, but not configurable. It was always set to Prod. Default now is Full so that SERVER_SIGNATURE works.
SERVER_SIGNATURE: This new directive is configurable and allows to set server info in documents.
MODSEC_SERVER_SIGNATURE: When SERVER_TOKENS is set to full, the server response header can be changed. 
```

#### CRS Status Page

* On hold until CRS v4 is out


## Project discussions and decisions

* **Planning of CRS v4.0 RC2** (for the record: RC1 came out in March 2022 before the bug bounty, this is effectively moot, but we continue the numbering with RC2)
* **Handling SecCollectionTimeout.** Do we want to set SecCollectionTimeout in crs-setup.conf even if only CRS plugins are using it? Alternatives: Drop it, leave it but comment it out.
* **Rule exclusion plugins using rule ranges.** It has become common knowledge / resurfaced that ModSecurity v3 cannot handle ruleRemoveById ctl actions that feature rule ranges (!!), e.g. `ctl:ruleRemoveById=930100-930110` does not work.
  * How do we want to deal with this in rule exclusion plugins? _Can_ we even handle this in a graceful way? Or do we just say "sorry, you need to go and pester team ModSecurity to release v3.1 containing the fix"?
* **Regex patterns containing multi-byte characters.** We need to agree on a consistent way to reference multi-byte characters in regular expression patterns (and we can enforce this via `rules-check.py`.) Our current approach is not working as intended and causes false positives with non-Latin scripts (see #3284 for an example).
  * E.g. if we want to match using the pattern `[abc’]` (that last character is Unicode character U+2019, "RIGHT SINGLE QUOTATION MARK"):
    * Approach 1: `SecRule ARGS "@rx (*UTF8)[abc\x{2019}]"`
      * Probably PCRE-specific? Coraza and other engines might hate it. Without the UTF8 'verb' it isn't possible to use `\x{2019}` (limited to max of `\x{ff}`).
    * Approach 2: `SecRule ARGS "@rx [abc]|%u2019" ... t:none,t:utf8toUnicode...`
      * The portable option. We could agree to always use `t:utf8toUnicode` for any rules that need to match Unicode characters above `\xFF`.
      * Coraza people: `t:utf8toUnicode` _should_ have been implemented ([looks like it has been](https://coraza.io/docs/seclang/transformations/#utf8tounicode)), but verify that it has.

## Rules development, key project numbers

### PRs that have been merged since the last meeting

* #3322
* #3316
* #3320
* #3319
* #3317
* #3315
* #3314
* #3313
* #3308
* #3276
* #3309
* #3298
* #3303
* #3307
* #3305
* #3300
* #3301
* #3282
* #3293
* #3296
* #3295
* #3273
* #3290

We merged 23 PRs since the last monthly project chat.

## Open PRs

### Open PRs marked *DRAFT* or *work in progress* or *needs action*

* #3318
* #3201
* #3302
* #3292
* #2637

# Separate 2nd Meeting (Monday, 2023-10-16)

* FIXME: Agenda to be defined

## How to get to our slack and join the meeting?

If you are not yet on the OWASP Slack, here is your invite: https://owasp.org/slack/invite .

Everybody is welcome to join our community chat.