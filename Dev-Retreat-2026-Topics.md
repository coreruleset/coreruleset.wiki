## Retreat Info

See separate page at https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026

> **PROPOSAL (draft, not final).** This agenda is a proposal for discussion. Project selection, committees and timing are decided together at the Sunday kickoff.

## Working model

AI-assisted retreat: humans decide, AI executes. Decisions are **committee-based, per topic**: each weeklong project has a small committee (2-3 people, formed in the Sunday vote) that rules on its decision questions and reviews what the AI produces. One member acts as **coordinator** (keeps the question list, records the outcome); the coordinator does not decide alone. AI agents do the analysis, drafting, regex-assembly, test writing, corpus runs and PR preparation in parallel across projects.

Rules of thumb:
* Decisions come first (Sunday/Monday), so the AI has direction for the rest of the week.
* Decisions are recorded as the committee's outcome (agreed / not agreed + reasoning), in the project's wiki page. Without consensus, the project's committee escalates to the leaders (Felipe, Max) at the next decision session.
* Nothing AI-generated is merged without a human reviewer who is not the author of the AI prompt or task.
* Every project ends the week with: merged PRs, or an issue with an owner. No "to be continued" without an owner.
* Check the sandbox/CI results (go-ftw on both engines, quantitative corpus) before a human review, not after.

CRSLang is not a bulk migration: the conversion batch is deliberately chosen to stress the model (chains with side effects, `ctl`, `multi_match`) so the gaps become new ADRs, not a surprise later. Moving every rule file to v2 is out of scope for the retreat.

## Selected Topics (proposal, to be confirmed by vote)

| # | Weeklong project | Committee | Human decision needed | AI does |
|:-:|-|-|-|-|
| 1 | CRSLang v2: ADR ratification, then a stress-test conversion batch | TBD | Per ADR: Accepted, Rejected or Superseded, **ADR-0009 (language base) first** since phases 2-4 depend on it; open 2025 questions (extra YAML levels, explicit vs implicit `and`); backward compatibility with v1 YAML; which rules go in the first batch | Pre-write a pros/cons and impact summary per ADR, update ADRs with the decisions and draft the superseding ones, reconcile the directory layout (crslang#60 vs ADR-0013/0014), convert the chosen batch and verify it compiles back to equivalent SecLang |
| 2 | RCE/shell-evasion hardening (#4789, #4790, #4732, #4356, #4788) | TBD | Overhaul approach for the Unix rules; PL placement | Triage the 5 open PRs on the same includes, rebuild `.ra` files, bug-bounty and FTW tests |
| 3 | SecLang spec ADR review (25 ADRs) | TBD | Per ADR: does the spec or the engine move? (with engine teams on Wed) | Pre-fill the divergence table per engine, draft follow-up issues |
| 4 | JSON argument name handling (#4810) | TBD | One approach across ModSecurity v2, libmodsecurity3 and Coraza | Test the rule list against all three engines, draft the fix |
| 5 | False-positive measurement round 2 (#4354, #4391) | TBD | Benign-traffic baseline; which rules (920273, 932350, 931130) can drop a PL | Run the quantitative corpus, fix the go-ftw PL4 blocker |
| 6 | SQLi evasion (#4817, #4835, #4733, #4722, #4363) | TBD | How far PL1 regexes should go beyond libinjection (policy) | Reproduce each bypass and FP, draft regex candidates per decision |
| 7 | Transformation and target audit, then case-insensitive migration | TBD | Standard for `(?i)` vs `t:lowercase`; baseline `t:` chains per family | Walk every rule's `t:` chain, migrate the 47 rules, add the crs-linter check |
| 8 | PHP error leakage cleanup (#4858) | TBD | Whether PL1 requires error framing and bare fragments move to PL2 | Fix the generator, regenerate `php-errors.data`, lint check, FP baseline |
| 9 | Engine error checks and CRS-owned engine config | TBD | Scoring vs blocking; how much of the recommended config CRS owns | Add the 949/959 check, test on both ModSecurity engines |
| 10 | Website and documentation review | TBD | What is out of date and what gets deleted | Diff docs against current rules, list gaps from the 2021 plan, draft fixes |
| 11 | Data type prediction for lazy rule execution | TBD | Go/no-go given coraza#1534 | Write the design doc, run performance estimates |

Decision-only topics (no AI work, humans in the room) are the discussions in the schedule below.

## Rhythm

Andrew's split is the base: breakfast 07:30-09:30, work starts at 09:30, lunch 13:00, dinner 19:00. Social activities fit in a two-hour afternoon slot (Tue, Thu) or after the afternoon block (Fri). Work continues in the evening after dinner, on the projects, for whoever wants to.

| Day | Social | Dinner (19:00) |
|-|-|-|
| Sun 8 | - | Hotel |
| Mon 9 | - | 7Bone Burger Co. (6) |
| Tue 10 | 14:00-16:00 SeaCity Museum & city art gallery | Mamacitas (7) |
| Wed 11 | - (visitors) | Piecaramba! (7) |
| Thu 12 | 14:00-16:00 Southampton Old Town guided tour; evening: The Hobbit Pub | Kohinoor of Kerala (8) |
| Fri 13 | 16:00-19:00 Escape room | Hokkaido (8) |
| Sat 14 | - | Hotel |
| Sun 15 | - | - |

Rain is forecast all week, so the outdoor parts have indoor fallbacks.

## Schedule

| Day | Time | Title | Description |
|:-:|:-:|-|-|
| Sunday 8th | Afternoon, late | Arrival | Dinner at the hotel, 19:00 |
| Sunday 8th | After dinner | Kickoff | Vote on projects, form committees per project, set the AI workflow and review rules |
| Monday 9th | 09:30 | Decision session #1 | Decisions that unblock AI work: **CRSLang ADR-0009 (language base)**, `(?i)` vs `t:lowercase`, SQLi PL1 policy, RCE overhaul approach, JSON arg names approach |
| Monday 9th | 10:45 | Weeklong projects | All projects start. CRSLang show & tell, then the ADR-0009 decision |
| Monday 9th | 14:00-16:00 | Discussion #1 | Release signing: ✅ cosign trial 🔏 (#4751, attestations #4750, key hardening) |
| Monday 9th | 16:00-17:00 | Discussion #2 | Plugin API (#4286), rule retirement/performance (#3895, #4633, #3229, #3267) |
| Monday 9th | 17:00-19:00 | Weeklong projects | Review checkpoint at 17:00 |
| Monday 9th | Evening | Projects | Optional project work after dinner (7Bone Burger Co.) |
| Tuesday 10th | 09:30 | Standup + weeklong projects | Review Monday's AI output, answer open questions. |
| Tuesday 10th | 14:00-16:00 | **Social #1** | SeaCity Museum & city art gallery |
| Tuesday 10th | 16:00-19:00 | Weeklong projects | Review checkpoint at 16:00. Franziska joins |
| Tuesday 10th | Evening | Projects | Dinner at Mamacitas, optional project work afterwards |
| Wednesday 11th | 09:30 | Standup + visitor prep | Shortlist of results to show guests |
| Wednesday 11th | 13:00 | Lunch with visitors | **Arrival of guests:** sponsor companies, OWASP HQ, engine maintainers (Coraza, ModSecurity) |
| Wednesday 11th | 14:00-16:00 | Visitors #1 | State of CRS: what each project is doing and how AI is used, sponsorship and funding, Q&A with companies and OWASP HQ |
| Wednesday 11th | 16:00-19:00 | Visitors #2 | SecLang spec ADR review with the engine teams, HTTP/3 Host header discussion |
| Wednesday 11th | Evening | Dinner | Piecaramba!. Christian joins late at night |
| Thursday 12th | 09:30-13:00 | Discussion #3 | **GOVERNANCE.md (draft v0.2)**: role by role, owners, single points of failure. Christian and all leaders present |
| Thursday 12th | 14:00-16:00 | **Social #2** | Southampton Old Town guided tour |
| Thursday 12th | 16:00-19:00 | Discussion #4 | **Roadmap 2026-2027** and access control dimensions (#4615) |
| Thursday 12th | Evening | **Social #3** | Dinner at Kohinoor of Kerala, then The Hobbit Pub |
| Friday 13th | 09:30 | Discussion #5 | **[CRSLang](Dev-Retreat-2026-CRSLang-v2-Rollout)**: what the ADR decisions and the stress-test batch showed, the gaps found, what remains before v2 ships and who owns it, and v5 as the move to CRSLang (roadmap item 2) |
| Friday 13th | 14:00-16:00 | Decision session #2 | Late review of AI output on all projects, rule on open questions, kill what isn't working |
| Friday 13th | 16:00-19:00 | **Social #4** | Escape room |
| Friday 13th | Evening | Projects | Dinner at Hokkaido, optional project work afterwards. Last evening with Christian |
| Saturday 14th | 09:30 | Final review + merge | Last human review of AI-prepared PRs. Christian leaves this morning |
| Saturday 14th | 14:00 | Wrap-up | Results per project, issues with owners for anything unmerged, Dev Retreat 2027 planning. Ervin leaves late afternoon |
| Saturday 14th | Evening | Dinner | Hotel |
| Sunday 15th | Morning | Departure | Breakfast, the end |

## Freeform list of topics we want to address

Vote with your name.

### Weeklong Projects

* 🏗️ **Project:** [CRSLang v2 rollout](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-CRSLang-v2-Rollout). CRSLang has been under active ADR-driven design (last ADR batch merged April 2026). A weeklong push to close remaining design questions and start migrating a first batch of real rule files to v2 syntax would move it from "designed" to "shipping."
* 🏗️ **Project:** [RCE/shell-evasion hardening](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-RCE-Hardening). Several open false-negative reports point at the same gap: shell control structures evading RCE rules (#4789), command injection slipping through PL1-PL3 (#4790), and an undetected SSTI payload (#4732). Treating these as one themed project (rather than one-off fixes) would let us look for the underlying pattern instead of patching each report separately. The same rule family also has the opposite problem: natural-language false positives at PL1 in 932230/932236/932250 (#4356), where the `@` suffix in `unix-shell-evasion-prefix.ra` expands to `.*` and lets words like "time" or "watch" start a command match, plus the `builtin` false positive (#4788, #4791). Fixing the regex alone breaks the bug-bounty tests for 932230/932232, so the Unix rules need an overhaul rather than another patch. Several open PRs touch the same includes (#4737, #4657, #4811, #4759, #4757); triaging them together avoids conflicting changes to the same `.ra` files.
* 🏗️ **Project:** [SecLang spec ADR review with the Coraza and ModSecurity teams](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-SecLang-Spec-ADR-Review). The SecLang specification has 25 [ADRs](https://fzipi.github.io/seclang-spec/adr/) still in `proposed` status, covering the engine divergences CRS keeps running into: phase evaluation model, RE2-compatible regex dialect, JSON argument names, case-insensitive names, `skipAfter` scope and what is Core versus Extended. The project is to walk every ADR with both engine teams, record where Coraza and ModSecurity actually diverge from the spec, decide per gap whether the spec or the engine moves, and get the agreed ADRs to `accepted`. Overlaps with the JSON argument name handling project below (ADR 0020).
* 🏗️ **Project:** [JSON argument name handling](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-JSON-Argument-Names). Engines prefix JSON keys with `json.` in `ARGS_NAMES`, so any key that starts with an entry from `lfi-os-files.data` triggers 930120 (#4810). #4812 fixed only `profiledata`, and airween and azurit reported more real-world cases (for example an e-mail address containing `.boto`). The project is to agree on one approach across ModSecurity v2, libmodsecurity3 and Coraza, and to check which other rules targeting `ARGS_NAMES` with data files have the same problem.
* 🏗️ **Project:** [SQL injection evasion](Dev-Retreat-2026-SQLi-Evasion). Several reports claim bypasses starting at PL1: `MEMBER OF` (#4817), `SELECT` statements (#4835), backtick payloads (#4733), single-pass percent-encoding (#4722) and comment-based evasions (#4363). The same rules also produce false positives (#4342 on 942190, #3914 on 942360, #3335 on 942440 with Punycode). PL1 SQLi detection relies mainly on libinjection (942100), so the core question is how far PL1 regexes should go beyond it. That is a paranoia-level policy decision, best made together before writing fixes.  
  * Votes: Franziska (1st choice)
* 🏗️ **Project:** [Transformation and target audit](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Transformation-Target-Audit). Many open reports come down to a rule not decoding something or not looking somewhere: 932239 missing `urlDecodeUni` (#3504), no IIS-specific decoding (#3919), HTML-encoded fullwidth characters (#3834), adding `REQUEST_HEADERS` to targets (#4401) and RCE in the User-Agent (#3558). Open PRs fix single rules one at a time (#4708, #4655, #4654). A systematic pass over each rule family's `t:` chain and target list would replace that piecemeal work.
* 🏗️ **Project:** [Case-insensitive matching migration](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Case-Insensitive-Matching). Once the `(?i)` vs `t:lowercase` discussion below is settled: migrate the minority form (47 rules use `t:lowercase` only, 135 use `(?i)` only, one uses both), write the rule into CONTRIBUTING.md, fix `CLAUDE.md` which currently says the opposite, and add a crs-linter check so it does not drift back. The migration touches the compiled regex of dozens of rules in one PR, so it needs `crs-toolchain regex update` for every rule, the full go-ftw suite on both engines and the quantitative corpus. Pairs with the transformation and target audit above, since both walk every rule's `t:` chain.  
  * Votes: Franziska
* 🏗️ **Project:** PHP error leakage data file cleanup (#4858). `php-errors.data` (953100) and its PL2 remnant keep producing the same false positive: a short English fragment of a PHP error message matching page text (#1182, #3304, #3399, #4267, #4856), fixed one entry at a time. The file has 1,830 entries, 248 cut off at a format argument, 146 short entries made only of common English words, 101 redundant under `@pm`. The project is to fix the generator (keep text on both sides of the format argument, replace the `must be ...` tails with their `Argument #N (...)` framing, enforce a minimum specificity with a lint check), decide whether PL1 should require error framing with the bare fragments moving to PL2, and give 953100 a false-positive baseline by reflecting the quantitative corpus through the backend. Pairs with the false-positive measurement project below.
* 🏗️ **Project:** [False-positive measurement, round 2](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-False-Positive-Measurement). The natural-language false positive effort (#4354) has not moved since February, and the weekly quantitative CI job (#4391) is blocked on go-ftw matching every case at PL4. Project Seaweed also proposed a benign-traffic baseline to decide whether high-FP rules such as 920273, 932350 and 931130 can move to a lower paranoia level. This continues the 2025 quantitative tests project.
* 🏗️ **Project:** [Data Type Prediction for Lazy Rule Execution](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Data-Type-Prediction). Carried over from 2024/2025 (Woburn → Bern), still at the "design doc" stage per last year's notes. This would be the year to actually write the design doc, run performance estimations, and align with engine maintainers (Coraza has two half-baked PRs already: coraza#1194, coraza#1363).
* 🏗️ **Project:** [Review coreruleset.org and its documentation](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Website-Documentation-Review), update their content if necessary.
* 🏗️ **Project:** [Engine error checks and a CRS-owned engine configuration](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Engine-Error-Checks). CRS has no engine config of its own and tells users to load `modsecurity.conf-recommended` first. Its rule 200005 (`TX:/^MSC_/`, phase 2) therefore runs before every CRS phase 2 rule, so a regex match-limit or regex error in a CRS phase 2 rule is never acted on, and nothing checks phases 3 and 4 (owasp-modsecurity/ModSecurity#3415, #2390, 2021 retreat). It matters more now: since ModSecurity #3700, #3709 and #3711, a negated `!@rx` no longer matches on a regex error, and the `TX:MSC_*` flag is the only signal left. The project is to add a check after the CRS detection rules (949/959), decide between scoring and blocking, test it on both ModSecurity engines, and decide how much of the recommended config (200003, 200004, JSON processors, engine-specific rule IDs) CRS should own.

### Workshops / Discussions

* 💬 **Discussion:** GOVERNANCE.md (draft v0.2). The most important discussion of the retreat. The draft lays out CRS's roles/responsibilities and surfaces a concentration risk: 7 roles (rule maintainer/FP triage, security response, quality & tooling, release manager, sandbox maintainer, website, repo/CI/container infra) currently sit with one person. We need to agree, role by role, which of the `TBD` entries have a real (if informal) owner today, which are genuinely unowned, which concentrated roles are safe to leave as-is a while longer vs. need a second person cross-trained soonest (security response and release manager look like the highest-consequence single points of failure), and whether the group is ready to treat this as authoritative going forward (per the draft, it should be reviewed by `crs-leaders` first) rather than let it rot like most governance docs.  
  * Votes: Franziska
* 💬 **Discussion:** [Roadmap 2026-2027](Dev-Retreat-Roadmap-2026‐2027). A recurring retreat topic (2024 had "Roadmap 2024-2025") — worth revisiting given CRSLang v2 is now well underway and several other multi-year efforts (data type prediction, RCE hardening) are converging this year.
* 💬 **Discussion:** [CRSLang](Dev-Retreat-2026-CRSLang-v2-Rollout). Friday morning, after a week of the CRSLang project: review which ADRs were accepted and what the stress-test conversion batch exposed, agree on what remains before v2 can ship and who owns each item, and settle whether v5 is the release where CRSLang becomes the source of the rule set ([Roadmap 2026-2027](Dev-Retreat-Roadmap-2026‐2027), item 2).
* 💬 **Discussion:** Dev-on-Duty programme review. The Dev-on-Duty wiki page has seen active updates recently, and 2025's retreat already raised the question of whether it's still worth it given the decline in Stack Overflow-style questions. Worth a proper check-in: is it working, should it continue as-is, or does it need to change. (Note: GOVERNANCE.md treats this as the source of truth for the "Community & issue triage" role, so this ties directly into the governance discussion above.).  
  * Votes: Franziska
* 💬 **Discussion:** Release signing. **✅ Decision (at the retreat): we will give cosign signing a try! 🔏🚀** #4751 proposes keyless Sigstore signing (cosign) as a replacement for GPG, while #4750 adds build-provenance attestations alongside it. Next, plan the trial: whether cosign runs alongside GPG or replaces it, what packagers and the container images that verify releases today need to change, and what success looks like. The release signing key also needs hardening.
* 💬 **Discussion:** [`(?i)` vs `t:lowercase` for case-insensitive rules](Dev-Retreat-2026-Case-Insensitive-Matching). CRS uses both with no written rule for choosing, and contributors get contradictory guidance (#4846 asks to replace `t:lowercase` with `(?i)` in 921120/921130 for a `multiMatch` override use case; a review on #4433 the same day asked for the opposite). The two are not equivalent: `t:lowercase` is the only option for `@pm`/`@contains`/`@streq`, it lowercases `MATCHED_VAR` in alerts, it interacts with `multiMatch`, and RE2's `(?i)` applies Unicode case folding where PCRE2 and `t:lowercase` are ASCII only. Decide the standard for `@rx` rules and whether to enforce it with crs-linter; the migration itself is the project above.
* 💬 **Discussion:** Plugin API. Plugins can't easily modify existing CRS variables (#4286, open for a year). Agree on what the plugin interface should allow before more plugins work around it.
* 💬 **Discussion:** Rule retirement and performance. Review the retirement candidates (#3895), the 941170 performance regression compared to v3.3 (#4633), the `pmFromFile` threshold (#3229) and the 941210 review (#3267), and decide what moves to v5.
* 💬 **Discussion:** New attack classes. Pending detection requests for SAML (#3864), ESI (#4208), SOAP (#4731), XXE (#4767) and WordPress enumeration (#4765). Decide which belong in the rule set and which should be plugins, consistent with the September decision on plugin requests.
* 💬 **Discussion:** Access control dimensions (#4615). CRS decides with two dimensions, paranoia level and severity, summed into one anomaly score against one threshold. The rules already carry data that is logged but never used for decisions: 8 per-category scores (`tx.rce_score`, `tx.sql_injection_score`, ...), platform and language tags, and CAPEC tags. The RFC proposes using that data through per-category thresholds (for example, block on any RCE signal but tolerate some protocol noise) and platform profiles that change score weight instead of disabling rules. It also proposes a new confidence dimension that separates how likely a match is to be real from how severe the attack would be. Decide which of these are worth pursuing for v5, in what order, and whether per-category thresholds can ship first since the data is already there.
* 💬 **Discussion:** HTTP/3 requests don't contain a Host header, multiple CRS rules such as `920280`, `931130`, and `943110` depend on the host header and the absence of the header results in these rules falsely firing. Custom rules may also make use of the Host header to scope rules. Should the engine inject the Host header into the request, or should the CRS rules be updated to no longer require the Host header? See: https://github.com/owasp-modsecurity/ModSecurity/issues/3316, https://github.com/owasp-modsecurity/ModSecurity-nginx/pull/364