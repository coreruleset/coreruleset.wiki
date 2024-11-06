## Retreat Info

See separate page at https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2024

## Selected Topics

* Weeklong Project #1: Quantitative Testing
* Weeklong Project #2: ReDOS
* Weeklong Project #3: 
* Weeklong Project #4: 

## Schedule

| Day | Time | Title | Description |
|:-:|:-:|-|-|
| Friday 1st | Afternoon, late | Discussion #1 | **Arrival** Roadmap 2024-2025. Include Status Page discussion, Lists updates and LTS releasing |
| Saturday 2th | Morning | Discussion #2 | [Discussion Quantitative Testing](https://github.com/coreruleset/coreruleset/wiki/Discussion-Quantitative-Testing) |
| Saturday 2th | Afternoon | Workshop #1 | [Implement Quantitative testing as a CI/CD action](https://github.com/coreruleset/coreruleset/actions/runs/11645130116). Use the results from the discussion to gather the numbers that we want to use as thresholds. |
| Sunday 3th | Morning | Social #1 | We Go to Bletchey Part! |
| Sunday 3th | Afternoon | Discussion #3 | We met with OWASP Director of Projects and we planned the next steps as a project |
| Monday 4th | Morning | Discussion #4 | Rethinking the meaning of "changing the PL". |
| Monday 4th | Afternoon | Workshop #2 | [ReDOS](https://github.com/coreruleset/coreruleset/wiki/ReDOS-working-session-2024): problems, what to do. |
| Tuesday 5th | Morning | Social #2 | Archery! |
| Tuesday 5th | Afternoon | Discussion #5 | [Updates on new CRS Language](https://github.com/coreruleset/coreruleset/wiki/Workshop:-Updates-on-new-CRS-Language) (Shared session with ModSecurity and/or Coraza) |
| Wednesday 6th | Morning | Workshop #3 | [Review rule's documentation](https://github.com/coreruleset/coreruleset/wiki/Rule-documentation-2024) |
| Wednesday 6th | Afternoon | Workshop / Discussion #9 | Inspect rule set performance |


## Freeform list of topics we want to address

Vote with your name.

### Weeklong Projects

* **Project:** (Could be a workshop, instead) Full walk-through of the Unix RCE rules (how they function, how they fit together, the pattern meanings, instructions/tips for their ongoing maintenance, etc. Currently we rely on 1 or 2 devs who just know how they work, and the rules are hard to understand at present.) We can then/also fully document them for future development and users.<br>
@theseion<br>
@m4tteoP<br>

* **Project:** 👉 Rethinking the meaning of "changing the PL". Example: Imagine for a moment that we have only two PLs. Then imagine that if we set the PL to 1, we would not disable the PL2 rules, but lower the anomaly score. We would basically be saying: run all the rules but be less confident, because at PL1 we don't know much about the traffic.<br>
@theseion<br>
@airween<br>

* **Project:** ✅ Implement Quantitative testing as a CI/CD action. Use the results from the discussion to gather the numbers that we want to use as thresholds.<br>
@fzipi<br>
@theseion<br>
@m4tteoP<br>
@dune73<br>
@franbuehler<br>

* **Project:** Implement ReDOS testing as a CI/CD action. Use the results from the discussion to see how to implement it. 👍

### Workshops / Discussions

* **Discussion:** ✅ 
 * [Roadmap 2024-2025](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Roadmap-2024%E2%80%902025). As usual, we look at what next for the project. @fzipi

* **Discussion:** 
  * We currently try to avoid new rules at all costs. The "cost" comes with complexity, maintenance overhead and an increased potential for ReDos and rule bypasses. Can we come up with a metric to make the decision easier? Is the cost for new rules really that high?<br>
@theseion<br>
@airween<br>
@dune73<br>
@franbuehler<br>

* **Discussion:** ✅ [Quantitative testing](https://github.com/coreruleset/coreruleset/wiki/Discussion-Quantitative-Testing)
  * We defined Quantitative testing as a new measure that we can use to compare between rule changes. Can we come up with a metric to make the decision on what is a reasonable threshold for saying something is "worse" or "better"?<br>
@fzipi<br>
@theseion<br>
@m4tteoP<br>
@dune73<br>
@franbuehler<br>

* **Discussion:** ✅ Status Page. What is the status of the status page? What are the next steps for this important project? 👍
@dune73 (+1 on the discussion at the retreat, I think doing it should no longer be a dev retreat topic)


* **Discussion / Ideas board:** Google Summer of Code (GSoC). Do we want to actively pursue this in 2025 or not? What ideas do we have to put forward?

* **Discussion**: 👉 **List updates**. We still need to process the list updates for the reponses. What's next? How do we keep up with this task?
@fzipi<br>

* **Workshop:** Github reviews
  * How to do reviews, add suggestions, tag people in an efficient way.<br>
@fzipi<br> ✅ Done

* **Workshop:** 👉 Updates on new CRS Language
  * I've been working on the rules language. I'll present the state of the art and next steps.<br>
@fzipi<br>
@airween<br>
(@marcstern also wants to participate)

* **Workshop:** Revisit response rules.
  * While this doesn't pretend to be a major overhaul, we need to find out if we are doing a good job on how we detect information disclosure and exposures.<br>
@fzipi<br>

* **Workshop:** Review regexes prone to ReDOS. Apply tooling to identify them and create tickets or solve. Identify how we want to see this in a ReDOS ci/cd action.<br>
@fzipi<br>

* **Workshop:** ✅ Review rule's documentation
  * Some rules don't have any reason why do they work as they work, eg. [900200](https://github.com/coreruleset/coreruleset/blob/main/crs-setup.conf.example#L462-L470). We should review and complete them.<br>
@airween<br>
@theseion<br>
@dune73<br>

* **Workshop:** Inspect rule set performance
  * CRS4 performs worse than CRS3, eg. with same request the process time is much higher. We should inspect the reason.<br>
@airween<br>
@theseion<br>
@m4tteoP<br>