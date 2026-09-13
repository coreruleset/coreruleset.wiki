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

### Workshops / Discussions

* **Discussion:**
