## Retreat Info

See separate page at https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2023

## Selected Topics

* Big Project #1: **FIXME**
* Big Project #2: **Status Page**
* Big Project #3: **Quantitative Testing**
* Big Project #4: **FIXME**
* Workshop / Discussion #1: Sunday afternoon, late: **ModSec EOL, Coraza, Sponsoring and everything (preparation of roadmap discussion)** 
* Workshop / Discussion #2: Monday afternoon, early: **Roadmap discussion**
* Workshop / Discussion #3: Monday afternoon, late: **Project renaming**
* Workshop / Discussion #4: Wednesday afternoon, early: **CRS toolchain update**
* Workshop / Discussion #5: Wednesday afternoon, late: **FIXME**
* Workshop / Discussion #6: Thursday afternoon, early: **Develop plan for stale issues**
* Workshop / Discussion #7: Thursday afternoon, late: **FIXME**
* Workshop / Discussion #8: Saturday afternoon, early: **Develop Guide on how to do plugin releases**
* Workshop / Discussion #9: Saturday afternoon, late: **Google Summer of Code Brainstorming**


## Freeform list of topics we want to address

### Ideas adopted above

#### Weeklong Projects

* **Project:** CRS Status Page 👍 @airween, @dune73
  * Finish writing the tests, including for any new rules added since last year! (Issue: #2953)
  * Website, branding?

* **Project:** Quantitative approach to false positives by testing rules (transformations + operator (regex, parallel match, etc.)) against large bodies of examples of natural language, e.g. Wikipedia, Reddit, news articles (example corpora: https://wortschatz.uni-leipzig.de/en/download), tangible results before we bring out CRSv4 - 👍 @theseion, @airween, @dune73


#### Workshops / Discussions

* **Discussion:** ModSecurity EOL in July 2024: Status and plans 👍 @airween

* **Discussion:** Roadmap discussion 👍 @dune73

* **Discussion(?):** Come up with a plan to address old and stale issues (see [monthly meeting Aug 2023](https://github.com/coreruleset/coreruleset/issues/3252#issuecomment-1668414215))

* **Discussion(?):** Policy or at least advice and guide when and how to do plugin releases (see [monthly meeting Aug 2023](https://github.com/coreruleset/coreruleset/issues/3252#issuecomment-1668414215)) - 👍 @theseion, @airween

* **Discussion / ideas board(?):** Google Summer of Code: Potential project ideas etc. so we're slightly more ready for GSoC 2024

* **Workshop:** crs-toolchain update: 
  * What are the new features and how do you use them? 👍 @airween
  * Review/walkthrough of constructs like 'unix-shell-upto3' etc. so we all understand what they mean and how they work, for when writing and updating rules etc.


### Ideas not adopted above

#### Weeklong Projects

* **Project:** Bringing the ModSecurity v3 + Nginx tests up to the same level as the ModSecurity v2 + Apache tests, so we can enable them for the automated GitHub testing. - 👍 @theseion, @airween

* **Project:** One parser to rule them all. Having one parser where we can join our efforts and can be used from multiple programming languages can be done. 👍 @airween

* **Project:** Adding a Coraza container option to https://github.com/coreruleset/modsecurity-crs-docker - 👍 @theseion

* **Project:** Incorporating the Cyclomatic Complexity score into all rules based on the number of variables, the type of operators used, the count of transformation functions, as well as the quantity of ctl, setvar operations, and chain occurrences. 👍 @airween

* **Project:** Sandbox GitHub bot: adding a sandbox feature that creates a backend based on a PR just by adding a specific tag on GitHub

* **Project:** Sandbox on Lambda: replacing OpenResty as the Sandbox front-end with an AWS Lambda function

#### Workshops / Discussions

* **Workshop:** Walkthrough of all the GitHub Lang / GitHub Workflow / Actions we use on the CRS repo. Plus discussion of how can we document these for the knowledge/awareness of all CRS devs? 👍 @airween

* **Discussion(?):** Review Project organization into sub-projects 👍 @airween

* **Discussion:** Projects - we earmark a certain amount of our annual budget to fund a few projects. What projects do we want to fund over the next year?

* **Discussion:** Performance boosts by disabling many rules by tag. More tags = more overhead (more regex execution)? Is this an acceptably small performance hit? How should we use tags: should we document "users must not re-use CRS tags because CRS may disable entire tag categories"? Should we limit that certain tags must only be used within certain files, and enforce this with the linter? - 👍 @theseion, @airween

* **Workshop**: Try out the GSoC performance testing framework - 👍 @theseion, @airween

* **Workshop:** ‘Unix command’ rule set walkthrough (e.g. explanation of 932230, 932231, 932232, 932235… and friends and how they work, how they're linked, and how can we improve the documentation to better explain them to users?)

* **Discussion:** Engine optimized rules - [chat](https://owasp.slack.com/archives/G01K88J8SDB/p1691653403755649) 👍 @airween

* **Discussion:** Moving rules with FPs from PL1 to PL2 has made it challenging to smoothly transition to PL2 in production with version 4.0. We need to find a solution.

* **Discussion:** Should we add an "FP probability score" to all rules? - 👍 @theseion, @airween
