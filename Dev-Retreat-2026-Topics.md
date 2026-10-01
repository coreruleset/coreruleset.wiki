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
* 🏗️ **Project:** RCE/shell-evasion hardening. Several open false-negative reports point at the same gap: shell control structures evading RCE rules (#4789), command injection slipping through PL1-PL3 (#4790), and undetected SQLi/SSTI payloads (#4733, #4732). Treating these as one themed project (rather than one-off fixes) would let us look for the underlying pattern instead of patching each report separately.
* 🏗️ **Project:** Data Type Prediction for Lazy Rule Execution. Carried over from 2024/2025 (Woburn → Bern), still at the "design doc" stage per last year's notes. This would be the year to actually write the design doc, run performance estimations, and align with engine maintainers (Coraza has two half-baked PRs already: coraza#1194, coraza#1363).
* 🏗️ **Project:** Review coreruleset.org and coreruleset.org/documentation, update their content if it's necessary.


### Workshops / Discussions

* 💬 **Discussion:** GOVERNANCE.md (draft v0.2). The most important discussion of the retreat. The draft lays out CRS's roles/responsibilities and surfaces a concentration risk: 7 roles (rule maintainer/FP triage, security response, quality & tooling, release manager, sandbox maintainer, website, repo/CI/container infra) currently sit with one person. We need to agree, role by role, which of the `TBD` entries have a real (if informal) owner today, which are genuinely unowned, which concentrated roles are safe to leave as-is a while longer vs. need a second person cross-trained soonest (security response and release manager look like the highest-consequence single points of failure), and whether the group is ready to treat this as authoritative going forward (per the draft, it should be reviewed by `crs-leaders` first) rather than let it rot like most governance docs.
* 💬 **Discussion:** Roadmap 2026-2027. A recurring retreat topic (2024 had "Roadmap 2024-2025") — worth revisiting given CRSLang v2 is now well underway and several other multi-year efforts (data type prediction, RCE hardening) are converging this year.
* 💬 **Discussion:** Dev-on-Duty programme review. The Dev-on-Duty wiki page has seen active updates recently, and 2025's retreat already raised the question of whether it's still worth it given the decline in Stack Overflow-style questions. Worth a proper check-in: is it working, should it continue as-is, or does it need to change. (Note: GOVERNANCE.md treats this as the source of truth for the "Community & issue triage" role, so this ties directly into the governance discussion above.)
