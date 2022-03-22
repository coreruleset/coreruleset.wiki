**FIXME: To be extended**

## Communication Methods

* Preferred: OWASP Slack, channel #coreruleset
  Invitation to OWASP Slack can be obtained from https://owasp.org/slack/invite
* 2nd priority: Mailing list at https://groups.google.com/a/owasp.org/g/modsecurity-core-rule-set-project

## Useful Resources

### GSoC Application page by OWASP with potential CRS projects

https://owasp.org/www-community/initiatives/gsoc/gsoc2022ideas

More info on these projects also below (to be expanded).

### Official Project Documentation

Since October 2021, we have been writing brand new technical documentation for the CRS project. It can be found [here](https://coreruleset.org/docs/).

Much of the content is awaiting review/rewriting, but the following documentation can be relied upon to be up to date, accurate, and has been rewritten and reviewed:

- [Paranoia levels](https://coreruleset.org/docs/configuring/paranoia_levels/)
- [False positives and tuning](https://coreruleset.org/docs/configuring/false_positives_tuning/)
- [The CRS plugin mechanism](https://coreruleset.org/docs/configuring/plugins/)
- [Using the CRS sandbox](https://coreruleset.org/docs/development/sandbox/)

### ModSecurity-specific Resources

For ModSecurity-specific documentation (the usual WAF / rule engine used with CRS), the [Reference Manual](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x)) is an invaluable resource.


### CRS Project Proposals

Listed on the [GSoC project page](https://owasp.org/www-community/initiatives/gsoc/gsoc2022ideas).

#### CRS #1: Machine Learning plugin integration

#### CRS #2: Transformations review

#### CRS #3: SecLanguage platforms performance analysis

#### CRS #4: WAF Performance Testing Framework

**Summary**

Create a performance testing framework i. e. something like regression tests but for performance, so we can see impact on performance of every pull request.

**Description**

A frequent problem when developing new rules is their performance impact. Experience shows you do not really know the performance of a rule until you have tried it out. If you want to test it against a variety of payloads it’s quite a lot of manual work and since we do not have a documented test procedure, it’s all a bit random.

So the idea is to design a facility (typically a docker container) that is being configured with a rule and then used to test this rule with a variety of payloads and returns a standard report about the performance of the rule. Bonus points if multiple engines are covered (ModSecurity 2, libModSecurity 3, Coraza, …)


**Expected Outcomes**

* Define a framework for testing performance for a generic WAF
* Implement the framework in a way that can be run in a pipeline for testing changes on configuratios/rules
* Write documentation on usage and techniques used to measure performance

**Skills required/preferred**

* Good writing skills
* Some performance testing knowledge would be useful
* Basic programming language skills to implement the proposed framework

**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi

**Questions**

_Can I know tasks involved in this project?_

Response: We have a very clear idea of what we need in terms or performance testing. But we do not really know how to get there. So listing the tasks / developing a concept together with coaches is part of this project.

We have a decent testing infrastructure in place that runs thousands of integration tests.However, we have zero performance tests. That is tests that tell us about the performance of an individual rule (on different engines).What we need is $SOMETHING that looks at a rule (in a pull request typically) and states this rule will perform as follows in different situations.

This breaks down to
* Design a few simple request scenarios (or simply different requests) that would be used as example requests
* Design a setup that is able to execute the test requests
* Build the setup and integrate it into existing test infrastructure (we can support you here of course)
* Implement a report that displays the results in a comprehensible format

If you have prior experience with performance testing, this might be a big plus. We discussed about Kong yesterday, but maybe it can be much simpler. Not sure. It's a new field for us, and we would be thrilled to find somebody interested to explore it for our project.


#### CRS #5: New plugin for <enter-your-cool-idea>

#### CRS #6: Automated WAF CVE testing and reporting

### Application Template

_Google wants us to pick the contributors we want to work with based on a formal application. Here is an adopted template based on the template by [OWASP](https://owasp.org/www-community/initiatives/gsoc/gsoc_sat)._


**You**

* Full Name
* Contact (email address, OWASP slack handle, github handle)
* Affiliation like University, current enrollment
* Short bio / background (link or attachment welcome)

**Previous Work**

* Examples of prior work, code or report written (ideally both and please show us your best side)
* If you have done previous work for open source projects, please list (also in what function)

**You and Us**

* Describe what you have done to make yourself familiar with CRS
* Have you contributed a pull request since you got in touch? Please list.
* Have you provided feedback to a pull request? Please list.

**Your project**

* Which proposed CRS project are you aiming to implement? Feel free to propose your own idea, though.
* Why did you chose this project?
* Please outline your plan (Our ideas have been laid down in a very superficial manner. We need you to connect the dots and come up with a believable concept. This will take some time to write.)
* What tools / languages etc. do you plan to use.
* Why do you think you are the right person to do / implement this?
* How much time do you plan to invest in the project before, during and after the Summer of Code? Please break it down into hours you can do per month.
* Please provide a rough and preliminary schedule for your implementation.

