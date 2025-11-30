## Retreat Info

See separate page at https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Bern-2025

## Selected Topics

Weeklong projects: 1,2,3,5

Sunday:
- Felipe, Ervin, Agustin started working in project #2
- Max, Franziska, Michela working on reviewing Quantitative tests + performance.
Music theme: Medieval Irish Tavern.

Monday:
- We continue working on Day 1 work
- 10:45 we start with CRSLang show & tell + initial thoughts
Music theme: The Witcher 3.

Tuesday:
- Morning: finish workings from previous days
- Afternoon: discussions
Music theme: Medieval Irish Tavern.

Wednesday:
- Morning: workings in weeklong projects + visitors
- Afternoon: visitors
Music theme: Medieval Irish Tavern.

Thursday:
- Morning: discussions about Dev on Duty project
- Afternoon: free
Music theme:

## Freeform list of topics we want to address

### Weeklong Projects

* 🏗️ 1 **Project:** [New CRSLang design and updates + CRS self-documentation](Dev-Retreat-2025-CRSLang-Design)
* 🏗️ 2 **Project:** [Review new seclang-parser + Rewrite CRS linter](Dev-Retreat-2025-Seclang-Parser-Linter)
* 🏗️ 3 **Project:** [Standardised performance metrics](Dev-Retreat-2025-Standardised-performance-metrics) (including [Sample Traffic](Dev-Retreat-2025-Sample-Traffic)) - @fzipi (✅ Updated repository: https://github.com/coreruleset/rules-performance-tests/)
* 🏗️ 4 **Project:** Data Type Prediction for Lazy Rule Execution (added by @M4tteoP)
   * Why: Initially proposed and agreed to be an useful improvement in Woburn, during the Dev Retreat 2024. The goal is to introduce metadata-based filtering of input types (e.g. numeric, URI, boolean) so that rules (think about regexes) are only evaluated when the content matches (or doesn’t match) the predicted type. It is expected to be a performance improvement.\
Half-backed Coraza PRs for more context: [PR1](https://github.com/corazawaf/coraza/pull/1194), [PR2](https://github.com/corazawaf/coraza/pull/1363). 
   * What: next steps could be: 
     * Formalize a design document owned by CRS to guide aligned implementations across engines.
     * Conduct some performance tests/estimations.
     * Enrich the CRS with the necessary tags.
     * Facilitate discussions among engine developers about implementation details.
* 🏗️ 5 **Project:** [Review Quantitative tests](Dev-Retreat-2025-Quantitative-Tests-Fix): are they accurate? Why we never see increments in FPs?

### Workshops / Discussions

* 1 💬 **Discussion:** [LTS release + Post-mortem of agile releases](Dev-Retreat-2025-LTS-Release)
* 2 💬 **Discussion:** https://github.com/coreruleset/coreruleset/pull/4304#issuecomment-3441306062
* 3 💬 **Discussion:** [Dev-on-Duty programme](Dev Retreat 2025 ‐ Dev‐on‐Duty Program).\
Do the rota participants want to continue with this? With the unfortunate decline in Stack Overflow and friends, it seems like people don't ask us very many CRS questions any more. Are we looking in the right places?
* 4 ~💬 **Discussion:** How should we govern rule ID ranges?~ We will move this to waf.owasp.org
  * CRS has (outdated) docs
  * ModSecurity has docs
  * Multiple engines now
* 5 ~💬 **Discussion:**~ [LLMs and CRS](Dev-Retreat-2025-LLMs-and-CRS) (added by @M4tteoP)
  * Are CRS developers currently using LLMs? How could LLMs help improve project development or enhance the user experience by lowering the learning curve?
  * This could eventually evolve into a small project or workshop:
    * by testing the [modsec-crs-rule-explainer](https://github.com/etiennemunnich/modsec-crs-rule-explainer)
    * and/or implementing a RAG setup to experiment with the latest models (such as Claude Sonnet 4.5 or GPT-5).
  Decision: ✅ We are starting a small project to get basic description of what we want.
* 6 ~💬 **Discussion:**~ [Syntax highlighter for SecLang](https://github.com/louis-lau/vscode-secrule-language-plugin): do we want to host it in one of our GitHub orgs? Both Highlighting and docs have been generated with the help of GPT-5, so there might be a bunch of errors in there.
  Decision: We are not moving it to the organisation for now.


- 🛠️ **Workshop:** Other ModSecurity things (tons of them)
- 🛠️ **Workshop:** Write tests for ModSecurity (MRTS)
- 🛠️ **Workshop:** Regex assembly