## Retreat Info

See separate page at https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026

## Selected Topics

* Weeklong Project #1:
* Weeklong Project #2:
* Weeklong Project #3:
* Weeklong Project #4:

## Schedule

| Day | Time | Title | Description |
|:-:|:-:|-|-|
| Sunday 8th | | | Arrival |
| Saturday 14th | | | |
| Sunday 15th | | | Departure |

## Freeform list of topics we want to address

Vote with your name.

### Weeklong Projects

* 🏗️ **Project:** CRSLang v2 rollout. CRSLang has been under active ADR-driven design (last ADR batch merged April 2026). A weeklong push to close remaining design questions and start migrating a first batch of real rule files to v2 syntax would move it from "designed" to "shipping."
* 🏗️ **Project:** RCE/shell-evasion hardening. Several open false-negative reports point at the same gap: shell control structures evading RCE rules (#4789), command injection slipping through PL1-PL3 (#4790), and an undetected SSTI payload (#4732). Treating these as one themed project (rather than one-off fixes) would let us look for the underlying pattern instead of patching each report separately. The same rule family also has the opposite problem: natural-language false positives at PL1 in 932230/932236/932250 (#4356), where the `@` suffix in `unix-shell-evasion-prefix.ra` expands to `.*` and lets words like "time" or "watch" start a command match, plus the `builtin` false positive (#4788, #4791). Fixing the regex alone breaks the bug-bounty tests for 932230/932232, so the Unix rules need an overhaul rather than another patch. Several open PRs touch the same includes (#4737, #4657, #4811, #4759, #4757); triaging them together avoids conflicting changes to the same `.ra` files.
* 🏗️ **Project:** [SecLang spec ADR review with the Coraza and ModSecurity teams](Dev-Retreat-2026-SecLang-Spec-ADR-Review). The SecLang specification has 25 [ADRs](https://fzipi.github.io/seclang-spec/adr/) still in `proposed` status, covering the engine divergences CRS keeps running into: phase evaluation model, RE2-compatible regex dialect, JSON argument names, case-insensitive names, `skipAfter` scope and what is Core versus Extended. The project is to walk every ADR with both engine teams, record where Coraza and ModSecurity actually diverge from the spec, decide per gap whether the spec or the engine moves, and get the agreed ADRs to `accepted`. Overlaps with the JSON argument name handling project below (ADR 0020).
* 🏗️ **Project:** JSON argument name handling. Engines prefix JSON keys with `json.` in `ARGS_NAMES`, so any key that starts with an entry from `lfi-os-files.data` triggers 930120 (#4810). #4812 fixed only `profiledata`, and airween and azurit reported more real-world cases (for example an e-mail address containing `.boto`). The project is to agree on one approach across ModSecurity v2, libmodsecurity3 and Coraza, and to check which other rules targeting `ARGS_NAMES` with data files have the same problem.
* 🏗️ **Project:** SQL injection evasion. Several reports claim bypasses starting at PL1: `MEMBER OF` (#4817), `SELECT` statements (#4835), backtick payloads (#4733), single-pass percent-encoding (#4722) and comment-based evasions (#4363). The same rules also produce false positives (#4342 on 942190, #3914 on 942360, #3335 on 942440 with Punycode). PL1 SQLi detection relies mainly on libinjection (942100), so the core question is how far PL1 regexes should go beyond it. That is a paranoia-level policy decision, best made together before writing fixes.
* 🏗️ **Project:** Transformation and target audit. Many open reports come down to a rule not decoding something or not looking somewhere: 932239 missing `urlDecodeUni` (#3504), no IIS-specific decoding (#3919), HTML-encoded fullwidth characters (#3834), adding `REQUEST_HEADERS` to targets (#4401) and RCE in the User-Agent (#3558). Open PRs fix single rules one at a time (#4708, #4655, #4654). A systematic pass over each rule family's `t:` chain and target list would replace that piecemeal work.
* 🏗️ **Project:** [Case-insensitive matching migration](Dev-Retreat-2026-Case-Insensitive-Matching). Once the `(?i)` vs `t:lowercase` discussion below is settled: migrate the minority form (47 rules use `t:lowercase` only, 135 use `(?i)` only, one uses both), write the rule into CONTRIBUTING.md, fix `CLAUDE.md` which currently says the opposite, and add a crs-linter check so it does not drift back. The migration touches the compiled regex of dozens of rules in one PR, so it needs `crs-toolchain regex update` for every rule, the full go-ftw suite on both engines and the quantitative corpus. Pairs with the transformation and target audit above, since both walk every rule's `t:` chain.
* 🏗️ **Project:** False-positive measurement, round 2. The natural-language false positive effort (#4354) has not moved since February, and the weekly quantitative CI job (#4391) is blocked on go-ftw matching every case at PL4. Project Seaweed also proposed a benign-traffic baseline to decide whether high-FP rules such as 920273, 932350 and 931130 can move to a lower paranoia level. This continues the 2025 quantitative tests project.
* 🏗️ **Project:** Data Type Prediction for Lazy Rule Execution. Carried over from 2024/2025 (Woburn → Bern), still at the "design doc" stage per last year's notes. This would be the year to actually write the design doc, run performance estimations, and align with engine maintainers (Coraza has two half-baked PRs already: coraza#1194, coraza#1363).
* 🏗️ **Project:** Review coreruleset.org and coreruleset.org/documentation, update their content if it's necessary.


### Workshops / Discussions

* 💬 **Discussion:** GOVERNANCE.md (draft v0.2). The most important discussion of the retreat. The draft lays out CRS's roles/responsibilities and surfaces a concentration risk: 7 roles (rule maintainer/FP triage, security response, quality & tooling, release manager, sandbox maintainer, website, repo/CI/container infra) currently sit with one person. We need to agree, role by role, which of the `TBD` entries have a real (if informal) owner today, which are genuinely unowned, which concentrated roles are safe to leave as-is a while longer vs. need a second person cross-trained soonest (security response and release manager look like the highest-consequence single points of failure), and whether the group is ready to treat this as authoritative going forward (per the draft, it should be reviewed by `crs-leaders` first) rather than let it rot like most governance docs.
* 💬 **Discussion:** Roadmap 2026-2027. A recurring retreat topic (2024 had "Roadmap 2024-2025") — worth revisiting given CRSLang v2 is now well underway and several other multi-year efforts (data type prediction, RCE hardening) are converging this year.
* 💬 **Discussion:** Dev-on-Duty programme review. The Dev-on-Duty wiki page has seen active updates recently, and 2025's retreat already raised the question of whether it's still worth it given the decline in Stack Overflow-style questions. Worth a proper check-in: is it working, should it continue as-is, or does it need to change. (Note: GOVERNANCE.md treats this as the source of truth for the "Community & issue triage" role, so this ties directly into the governance discussion above.)
* 💬 **Discussion:** Release signing. #4751 proposes keyless Sigstore signing as a replacement for GPG, while #4750 adds build-provenance attestations alongside it. The release signing key also needs hardening. Decide whether to support one signing method or both, and what that means for packagers and the container images that verify releases today.
* 💬 **Discussion:** [`(?i)` vs `t:lowercase` for case-insensitive rules](Dev-Retreat-2026-Case-Insensitive-Matching). CRS uses both with no written rule for choosing, and contributors get contradictory guidance (#4846 asks to replace `t:lowercase` with `(?i)` in 921120/921130 for a `multiMatch` override use case; a review on #4433 the same day asked for the opposite). The two are not equivalent: `t:lowercase` is the only option for `@pm`/`@contains`/`@streq`, it lowercases `MATCHED_VAR` in alerts, it interacts with `multiMatch`, and RE2's `(?i)` applies Unicode case folding where PCRE2 and `t:lowercase` are ASCII only. Decide the standard for `@rx` rules and whether to enforce it with crs-linter; the migration itself is the project above.
* 💬 **Discussion:** Plugin API. Plugins can't easily modify existing CRS variables (#4286, open for a year). Agree on what the plugin interface should allow before more plugins work around it.
* 💬 **Discussion:** Rule retirement and performance. Review the retirement candidates (#3895), the 941170 performance regression compared to v3.3 (#4633), the `pmFromFile` threshold (#3229) and the 941210 review (#3267), and decide what moves to v5.
* 💬 **Discussion:** New attack classes. The access-control dimensions RFC (#4615) and pending detection requests for SAML (#3864), ESI (#4208), SOAP (#4731), XXE (#4767) and WordPress enumeration (#4765). Decide which belong in the rule set and which should be plugins, consistent with the September decision on plugin requests.
