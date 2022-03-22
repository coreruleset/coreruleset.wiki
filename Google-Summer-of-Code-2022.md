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

**Summary**

* Enhance / finish / develop / integrate the machine learning plugin, including the documentation and showcase project for people to reproduce.

**Description**

There have been a few diploma or master thesis working with ModSecurity / CRS and machine learning. Most of the students really struggled to understand ModSecurity and were hardly able to concentrate on the more interesting ML research. The idea of this project is to finish / polish the existing proposal (existing as pull request [2067](https://github.com/coreruleset/coreruleset/pull/2067) for a ML framework for CRS, so that future students have an easier time getting started with ML and ModSecurity / CRS.

**Expected Outcomes*** 

* Move the approach to the new plugin framework
* Review the current approach and see if the information sent works for all cases.
* Define the configuration vars needed for the plugin to work
* Write tests to test that the plugin works with a mocked ML server/service that will receive the parameters
* Document all changes and usage, ideally in form of a step by step intro with a real ML proof of concept

**Skills required/preferred**

* Good writing skills
* Basic knowledge of programming languages


**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi


#### CRS #2: Transformations review


**Summary**

Systematic review of transformations, develop a guideline how to transform which parameters and in which order, implement the necessary changes.


**Description**

This is one for the nerds, or for somebody who is not afraid to dig into the hairy details of language encodings and their implementation. The ModSecurity SecLang rule language that CRS uses comes with a few dozen of transformation that can help to simplify payloads that make it easier to detect attacks. Think of removing white space or perform base64 decoding. CRS uses this, but we have to admit in an not overly systematic way. So what we would need is somebody who looks at the various options, looks at frequent attacks and tells us which transformations / decodings should be used and in which situation, so we can follow this guideline in a systematic way.


**Expected Outcomes**

* A written guideline on how to transform which parameters
  * include the corresponding attacks if needed
  * and the precise order for all combinations based on the attack
* After discussion and approval, implement the necessary changes in the CRS

**Skills required/preferred**

* Good writing skills
* Basic knowledge about text conversion functions and Web encodings

**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi

**Questions**

_Is this an encryption project?_

Somebody with an interest in encoding is something CRS really needs. However, this project idea has nothing to do with Cryptography. Crypto is handled on the transport layer and we do not even see it. The moment the WAF gets the application traffic into its hands, it's already decrypted. However, it can be encoded, and we need to make sure we apply the right decoding. And this is relatively tricky since we do not have any functionality to test the encoding. So we can not know how the parameters look like, we just need to pre-define the decodings we are going to apply beforehand.

We're already doing this, but not in a consistent and certainly not in a successful way.So this idea indeed means to look at existing attacks, make the right conclusions based on the transformation (= decoding) options we have, write a guide for various parts of the requests (URIs have to be handled differently from POST forms parameters, I guess) and then execute the pull requests to put this into practice.

If you are interested in encoding, this can be fun. For everybody else: Very boring work.




#### CRS #3: SecLanguage platforms performance analysis

**Summary**

Systematic performance analysis on various SecLanguage platforms: Costs of operators, transformations and variables (depending on size of payload / varname+value and number of variables)


**Description**

This is a research project aiming to do a written report about the performance of the essential part of the SecRule language on various implementations, namely ModSecurity 2, libModSecurity 3, Coraza. The ModSecurity Handbook does not really go into enough detail of the performance impact of those constructs that CRS uses as its work horses. So we kind of depend on a gut feeling and a proper base and guideline would be very beneficial.

Without exaggerating too much, you need to keep in mind that CRS is running on millions of servers, some of them with hundreds of millions of requests per day (or more). If you now imagine that we could save some CPU cycles when we optimize the rules, then there is a big, big potential to good. Also for the planet in resource consumption.

**Expected Outcomes**

* Define a framework for testing performance for SecLanguage platforms
* Implement the framework so it can be used for testing
* Write documentation on usage and techniques used to measure performance for the various constructs

**Skills required/preferred**

* Good writing skills
* Performance testing knowledge
* Basic programming language skills to implement the proposed framework

**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi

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


**Summary** 

Write a new CRS plugin.

**Description**

We have recently added plugin functionality to CRS. The Plugin Registry has a decent overview of existing plugins and this blog post does a good job describing a very cool plugin for inspiration.

Think about writing another cool plugin to complement the repository.

**Expected Outcomes**

* Expose your need for a new plugin that complements existing work in the CRS
* Create the plugin and document it

**Skills required/preferred**

* Good writing skills
* Knowledge about the problem your are trying to solve with this plugin ;)

**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi


#### CRS #6: Automated WAF CVE testing and reporting

**Summary**

Setup automatic workflow to scan existing CVE PoC repository and run PoCs against sandbox

**Description**

This takes threat intelligence and threat analysis to the next level. The idea is to hook up on the Trickest GitHub Repo with Proof of Concept exploits of CVEs, extract them automatically, run them against our sandbox and report; namely if we do not catch the exploit.

If you manage to pull this off, this would be real milestone for the WAF / security industry. On top, this looks like a lot of fun.


**Expected Outcomes**

* Define and implemente a process for automating extraction of web attacks from CVE exploits
* Scaffolding for testing against existing WAF testing implementations
* Once the test is executed, write reports on the result
* Reports in SARIF format or equivalent are a plus
* Automation should be the primary focus (e.g. CI/CD)

**Skills required/preferred**

* Knowledge of Programming Languages (e.g Python)
* Knowledge of testing frameworks (e.g. pytest or similar)
* Knowledge on pipelines execution (e.g. Github Actions or similar)
* Basic knowledge on CVE and the ecosystem around it


**Mentors**

The CRS team will assign a mentor to contributors. In the meantime, the following two CRS project leaders will be your contacts:

* Christian Folini / @dune73
* Felipe Zipitría / @fzipi

CRS has also established contact with the maintainers of the Trickest repository. They are eager to support this project / integration.

**Questions**

_What is the role of the sandbox in this?_

We are only interested in detecting / blocking the attack. We are in no position to judge whether it would work, how to patch the applications etc. But our role as a WAF is to detect malicious payloads. We're pretty good, but not perfect. Assessing the bleeding edge trickiest PoC would allow us to learn where we have to adjust our rule set (usually we cover all the new stuff as well) and it would also help us with marketing: "Look this is a new CVE and we're already protecting you. Chances are the new CVE of tomorrow will also be blocked by CRS!"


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

