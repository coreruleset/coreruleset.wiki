# CRSLang v2 rollout

CRSLang is the project's attempt at a modern, portable rule language to replace hand-edited SecLang. The design has been worked out as a series of architecture decision records (ADRs) in the [coreruleset/crslang](https://github.com/coreruleset/crslang) repository, and the last batch of those ADRs was merged in April 2026. A week together would let us settle the contested questions, turn "proposed" into "decided", and start converting a first batch of real rule files so v2 has something concrete to ship.

## Background

Last year's retreat ([Dev Retreat 2025: CRSLang design](Dev-Retreat-2025-CRSLang-Design)) agreed on the shape of the format: YAML based, bi-directional with SecLang, and portable. It also decided on one file per rule, grouped by purpose (SQLi, PHP, XSS and so on) with a `group` attribute and a shared `description.yaml`, `.ra` files next to the rule they belong to, and `.data` files stored top-level in a `/data` directory.

Two questions were left open: whether to add more levels or keys to the YAML structure, and whether logical expressions should be explicit or implicit (defaulting to `and` as SecLang does). The "TBF" section of that page was never filled in.

Since then, the v1 tool (a translator between SecLang `.conf` and structured YAML) gained a WebAssembly build and a `translator` package, and a one-rule-per-file directory layout was proposed in [crslang#60](https://github.com/coreruleset/crslang/pull/60).

The big change came on 2026-04-26, when [crslang#70](https://github.com/coreruleset/crslang/pull/70) and [crslang#71](https://github.com/coreruleset/crslang/pull/71) merged an evolution plan (`docs/README.md`), sixteen ADRs and a `docs/TODO.md` of topics not yet covered.

The plan splits the work into phases 0 to 5, from foundational decisions (language base, scope, multi-target compilation, ruleset initialization) through typed fields, boolean algebra replacing chains, function composition, a text syntax and parser, and rule management directives.

Merged is not the same as ratified: the plan's own status section says that every ADR is still `Status: Proposed` and that no decisions have been ratified. The most contested one is the language base ([ADR-0009](https://github.com/coreruleset/crslang/blob/main/docs/adr/0009-language-base-evaluation.md): custom parser, HCL, CEL or Expr), which shapes how phases 2 to 4 are written down.

Follow-up discussion is already open in [crslang#72](https://github.com/coreruleset/crslang/pull/72), which proposes changes such as a rule metadata section, better phase inference, and removing `ctl` from the IR.

No issue or PR in coreruleset/coreruleset tracks CRSLang; the work lives in its own repository.

## Outcome we want

* every ADR in phases 0 and 1 moved from Proposed to Accepted, Rejected or Superseded, starting with ADR-0009 (language base), since the rest depends on it
* the open questions from the 2025 retreat (extra YAML levels, explicit versus implicit `and`) answered, or explicitly absorbed into ADR-0003 and ADR-0009
* the rule directory layout from 2025 (and [crslang#60](https://github.com/coreruleset/crslang/pull/60)) reconciled with ADR-0013 and ADR-0014 into one documented layout
* a first batch of real CRS rule files, chosen with the group, converted to v2 syntax and checked to compile back to equivalent SecLang, with the gaps found written down as new ADRs or TODO items
* a short list of what remains before v2 can be called shipping, with owners

## Checklist

ADRs in `docs/adr` of coreruleset/crslang (all dated 2026-04-13 to 2026-04-25 in the file headers, all Proposed), followed by the open PRs in that repository.

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| ADR-0001 | Typed Field Namespace | Proposed | n/a | one typed namespace replacing the split between variables and collections |
| ADR-0002 | Pipeline Operator for Composition | Proposed | n/a | `\|>` style composition, only if ADR-0009 picks a custom parser |
| ADR-0003 | Boolean Algebra Replacing Chains | Proposed | n/a | explicit and/or/not instead of `chain` |
| ADR-0004 | Structured Action Model | Proposed | n/a | actions as structured effects, status as a parameter |
| ADR-0005 | Parser Strategy | Proposed | n/a | how the text syntax is parsed, implementation of the ADR-0009 decision |
| ADR-0006 | Rule Management Directives | Proposed | n/a | removing and updating rules by ID or tag |
| ADR-0007 | Phase Inference from Field Types | Proposed | n/a | derive the phase from the fields used instead of declaring it |
| ADR-0008 | Separation of Configuration Directives from Rule Language | Proposed | n/a | `Sec*` configuration stays out of the rule language |
| ADR-0009 | Language Base Evaluation: HCL, CEL, Expr, or Custom Parser | Proposed | n/a | the most contested decision; gates phases 2 to 4 |
| ADR-0010 | Multi-Target Compilation Model | Proposed | n/a | one CRSLang source compiled to several engines |
| ADR-0011 | First-Class Scoring Model | Proposed | n/a | scoring as a language concept instead of `tx.*` variables |
| ADR-0012 | Ruleset Initialization and Deployment Configuration | Proposed | n/a | ruleset constants versus deployment `config` |
| ADR-0013 | Documentation Model for Rules, Groups, and Rulesets | Proposed | n/a | structured documentation at rule, group and ruleset level |
| ADR-0014 | Imports and Modularity | Proposed | n/a | explicit imports for multi-file rulesets |
| ADR-0015 | Macros and Named Compositions | Proposed | n/a | reusable parameterized expressions |
| ADR-0016 | External Data Sources | Proposed | n/a | lists, IP sets and regex-assembly files referenced from rules |
| [crslang#60](https://github.com/coreruleset/crslang/pull/60) | feat: new dir structure for rules | Open | Agustindeleon | one file per rule with `ruleset.yaml` and per-group `group.yaml` (opened 2026-02-22) |
| [crslang#64](https://github.com/coreruleset/crslang/pull/64) | feat: add schema validator to crslang | Open | meirdev | JSON Schema validation of CRSLang YAML (opened 2026-03-01, 2 comments) |
| [crslang#68](https://github.com/coreruleset/crslang/pull/68) | fix: add setvar quotes | Open | Agustindeleon | quote `setvar` assignments and add a CI check of the SecLang output in Apache |
| [crslang#72](https://github.com/coreruleset/crslang/pull/72) | chore: update IR docs | Open | Agustindeleon | discussion points on metadata, phase inference, `multi_match`, `backends`, removing `ctl` |
| [crslang#70](https://github.com/coreruleset/crslang/pull/70) | docs: add CRSLang v2 evolution plan and ADRs | Merged | fzipi | the plan and ADRs 0001 to 0012 (merged 2026-04-26) |
| [crslang#71](https://github.com/coreruleset/crslang/pull/71) | docs: add ADRs 0013-0016, TODO.md, and consistency cleanups | Merged | fzipi | the last ADR batch (merged 2026-04-26) |

## Likely contentious

* **Language base.** ADR-0009 weighs a custom parser against HCL, CEL and Expr. ADR-0002 (pipeline operator) and ADR-0015 (macros) are only fully meaningful for one answer or the other, so this has to be settled first.
* **Mixing pipelines and boolean algebra.** [crslang#72](https://github.com/coreruleset/crslang/pull/72) argues the two syntaxes are each promising but confusing together, and suggests a `let` operator to separate conditions.
* **Phase inference.** ADR-0007 infers the phase from the fields used; #72 asks for a rule (latest target wins, with an override) and against ambiguous short names such as `request`.
* **Backward compatibility.** v1 YAML is meant to stay loadable with deprecation warnings from phase 2 on, but how long that lasts and what happens to existing v1 consumers is not decided.
* **What goes into the first converted batch.** Rules relying on chains with side effects, `ctl`, or `multi_match` will stress the model most; picking only easy rules would hide the real gaps.

## Notes from the retreat
