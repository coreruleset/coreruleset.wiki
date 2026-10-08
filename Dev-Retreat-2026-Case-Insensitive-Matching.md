# Standardize case-insensitive matching: `(?i)` vs `t:lowercase`

Decide whether CRS standardizes on the `(?i)` regex flag or on the `t:lowercase` transformation for case-insensitive `@rx` rules, then document it, enforce it with crs-linter and migrate the minority.

Trigger: [#4846](https://github.com/coreruleset/coreruleset/pull/4846) (touchweb-vincent) moves 921120 and 921130 from `t:lowercase` to `(?i)` via `##!+ i` in the `.ra` file. TouchWeb overrides transformations downstream (adding `t:urlDecodeUni` with `multiMatch`); with `t:lowercase` in the chain the case folding becomes one more step that `multiMatch` re-evaluates the operator after, and it changes what later transformations see. With `(?i)` the case handling lives in the pattern and survives any transformation override. The PR only touches the rules TouchWeb cares about and explicitly leaves the repo-wide standardization to someone else.

## Where we are

Counted on `main` on 2026-10-08:

| Form | Rules |
|-|-:|
| `(?i)` only | 135 |
| `t:lowercase` only | 47 |
| both (944110) | 1 |
| `.ra` files with `##!+ i` | 111 |

CONTRIBUTING.md says nothing about the choice; its regex examples happen to use `(?i)`. The repo's `CLAUDE.md` says the opposite ("prefer `t:lowercase` instead of `(?i)`"). On the same day #4846 asked to swap `t:lowercase` for `(?i)`, a review on [#4433](https://github.com/coreruleset/coreruleset/pull/4433) asked for `t:lowercase` instead of `(?i)` in the new 921422 chain. Contributors get contradictory guidance and every PR relitigates it.

## What actually differs

* **Non-regex operators have no flag.** `@pm`, `@pmFromFile`, `@contains`, `@streq`, `@endsWith`, `@within` can only be made case-insensitive with `t:lowercase`, so any standard is "for `@rx`" and keeps `t:lowercase` for those.
* **Logging.** `t:lowercase` rewrites the value, so `MATCHED_VAR` and `logdata` show lowercased input. `(?i)` keeps the original casing in the alert, which is better evidence for whoever reads it.
* **`multiMatch` and overrides.** `multiMatch` re-runs the operator after every transformation; `t:lowercase` is one more run per variable, and its position relative to decoders matters. `(?i)` is independent of the transformation pipeline.
* **Engine case folding (needs a test before it is used as an argument).** PCRE2 without UTF mode folds ASCII only, and ModSecurity's `t:lowercase` is a byte-wise `tolower`. RE2 and Go `regexp` apply Unicode simple case folding under `(?i)`, so `(?i)k` also matches U+212A KELVIN SIGN and `(?i)s` matches U+017F LONG S. A `(?i)` standard would make Coraza slightly broader than ModSecurity on a handful of code points; a `t:lowercase` standard keeps the engines aligned, but only for ASCII.
* **Tooling.** crs-toolchain already models `(?i)` (`##!+ i`). Nothing in the toolchain emits `t:lowercase`, so `(?i)` is the form the tooling can own end to end.

## Options

1. **`(?i)` for `@rx`; `t:lowercase` only where the operator has no flag.** Migrate the 47 rules, document in CONTRIBUTING.md, add a crs-linter check that flags `t:lowercase` next to an `@rx` operator. This is what #4846 implicitly proposes.
2. **`t:lowercase` everywhere.** Strip `(?i)` from 135 rules and `##!+ i` from 111 `.ra` files. Larger diff, loses original casing in logs, no tooling story.
3. **Keep both, document when each applies.** Cheapest now; leaves the contradictory guidance in place.

## Outcome we want

* A decision recorded on this page and in CONTRIBUTING.md ("Writing Regular Expressions"), with the exception for non-regex operators spelled out.
* `CLAUDE.md` in the repo updated in the same PR so it stops advising the opposite.
* A crs-linter check enabled in `.github/workflows/lint.yaml`, otherwise this is a one-time cleanup rather than a standard.
* A migration PR regenerated with `crs-toolchain regex update` for every touched rule, full go-ftw suite on both engines, quantitative corpus run, release label agreed up front. Reviewers will not be able to read the compiled-regex diff, so the regeneration and the test suite are the review.
* #4846 and the 921422 chain in #4433 resolved consistently with the decision.

## Before the retreat

* Verify the Unicode folding claim with a go-ftw test on modsec2-apache, modsec3-nginx and Coraza (`(?i)k` against U+212A, `(?i)s` against U+017F).
* Measure whether `t:lowercase` plus `multiMatch` has a visible cost on a large-payload rule, so the performance argument is evidence rather than folklore.
* List the 47 `t:lowercase`-only rules and split them into `@rx` rules (migration candidates) and non-regex operators (stay as they are).
* Check whether crs-linter has a hook point for "transformation X next to operator Y" so the enforcement task is sized correctly.

## Notes from the retreat

