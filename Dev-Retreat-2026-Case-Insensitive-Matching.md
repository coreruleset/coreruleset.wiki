# Standardize case-insensitive matching: `(?i)` vs `t:lowercase`

Decide whether CRS standardizes on the `(?i)` regex flag or on the `t:lowercase` transformation for case-insensitive `@rx` rules, then document it, enforce it with crs-linter and migrate the minority.

Trigger: [#4846](https://github.com/coreruleset/coreruleset/pull/4846) (touchweb-vincent) moves 921120 and 921130 from `t:lowercase` to `(?i)` via `##!+ i` in the `.ra` file. TouchWeb overrides transformations downstream (adding `t:urlDecodeUni` with `multiMatch`); with `t:lowercase` in the chain the case folding becomes one more step that `multiMatch` re-evaluates the operator after, and it changes what later transformations see. With `(?i)` the case handling lives in the pattern and survives any transformation override. The PR only touches the rules TouchWeb cares about and explicitly leaves the repo-wide standardization to someone else.

## Where we are

Counted on `main` on 2026-11-09 (836953c18; the 2026-10-08 count was 135 / 47 / 1 / 111):

| Form | Rules |
|-|-:|
| `(?i)` only | 137 |
| `t:lowercase` only | 44 |
| both (944110: `t:lowercase` on the first link, `(?i)` on the chained link) | 1 |
| `.ra` files with `##!+ i` | 116 |

CONTRIBUTING.md says nothing about the choice; its regex examples happen to use `(?i)`. The repo's `CLAUDE.md` says the opposite ("prefer `t:lowercase` instead of `(?i)`"). On the same day #4846 asked to swap `t:lowercase` for `(?i)`, a review on [#4433](https://github.com/coreruleset/coreruleset/pull/4433) asked for `t:lowercase` instead of `(?i)` in the new 921422 chain. Contributors get contradictory guidance and every PR relitigates it.

## What actually differs

* **Non-regex operators have no flag.** `@pm`, `@pmFromFile`, `@contains`, `@streq`, `@endsWith`, `@within` can only be made case-insensitive with `t:lowercase`, so any standard is "for `@rx`" and keeps `t:lowercase` for those.
* **Logging.** `t:lowercase` rewrites the value, so `MATCHED_VAR` and `logdata` show lowercased input. `(?i)` keeps the original casing in the alert, which is better evidence for whoever reads it.
* **`multiMatch` and overrides.** `multiMatch` re-runs the operator after every transformation; `t:lowercase` is one more run per variable, and its position relative to decoders matters. `(?i)` is independent of the transformation pipeline. No CRS rule combines `t:lowercase` with `multiMatch`, so this only concerns downstream overrides such as TouchWeb's, and the measured cost difference is nil (see below). The argument is about correctness of overrides, not performance.
* **Engine case folding (tested, see below).** On ModSecurity v2 and v3 both forms are ASCII-only. Coraza is broader than ModSecurity with *either* form, on different code points: `(?i)` folds U+212A KELVIN SIGN to `k` and U+017F LONG S to `s`; Coraza's `t:lowercase` (Go's Unicode lowercasing) maps U+212A to `k` and U+0130 `İ` to `i`. Neither standard keeps the engines aligned, so this is not an argument for either option.
* **Tooling.** crs-toolchain already models `(?i)` (`##!+ i`). Nothing in the toolchain emits `t:lowercase`, so `(?i)` is the form the tooling can own end to end.

## Options

1. **`(?i)` for `@rx`; `t:lowercase` only where the operator has no flag.** Migrate the 38 `@rx` rules (three of them need a matching change in the rule that reads their stored value, see below), document in CONTRIBUTING.md, add a crs-linter check that flags `t:lowercase` next to an `@rx` operator. This is what #4846 implicitly proposes.
2. **`t:lowercase` everywhere.** Strip `(?i)` from 138 rules and `##!+ i` from 116 `.ra` files. Larger diff, loses original casing in logs, no tooling story.
3. **Keep both, document when each applies.** Cheapest now; leaves the contradictory guidance in place.

## Outcome we want

* A decision recorded on this page and in CONTRIBUTING.md ("Writing Regular Expressions"), with the exception for non-regex operators spelled out.
* `CLAUDE.md` in the repo updated in the same PR so it stops advising the opposite.
* A crs-linter check enabled in `.github/workflows/lint.yaml`, otherwise this is a one-time cleanup rather than a standard.
* A migration PR regenerated with `crs-toolchain regex update` for every touched rule, full go-ftw suite on both engines, quantitative corpus run, release label agreed up front. Reviewers will not be able to read the compiled-regex diff, so the regeneration and the test suite are the review.
* #4846 and the 921422 chain in #4433 resolved consistently with the decision.

## Before the retreat

All four items are done (2026-11-09, `main` at 836953c18).

### Unicode folding (done)

Scratch rules matching exactly `k`, `s` or `i` (one `(?i)`, one `t:lowercase` each) were tested with go-ftw on modsec2-apache, modsec3-nginx and coraza-caddy, and the Coraza results were confirmed in its audit log.

| Input | ModSecurity v2 / v3, `(?i)` | ModSecurity v2 / v3, `t:lowercase` | Coraza, `(?i)` | Coraza, `t:lowercase` |
|-|-|-|-|-|
| U+212A KELVIN SIGN vs `k` | no | no | match | match |
| U+017F LONG S vs `s` | no | no | match | no |
| U+0130 `İ` vs `i` | no | no | no | match |

A Go check over every code point (`unicode.SimpleFold` and `strings.ToLower`) shows these three are the only non-ASCII characters that reach ASCII through either route. Both forms make Coraza broader than ModSecurity, so engine folding does not favour either option.

### `multiMatch` cost (done)

No CRS rule combines `t:lowercase` with `multiMatch` today. To model a downstream override, the regexes of 941320 (the largest `t:lowercase` regex) and 944100 were run after `t:urlDecodeUni,t:htmlEntityDecode` in four variants: `t:lowercase` or `(?i)`, with or without `multiMatch`. Each variant inspected its own argument holding 60–100 KB of mixed-case text that never matches. Median added time over a control argument, 40 shuffled rounds:

| Engine | Control | Added by any variant |
|-|-:|-|
| ModSecurity v2 | 137–160 ms | ≤ 1.6 ms |
| ModSecurity v3 | 27–41 ms | ≤ 0.6 ms |
| Coraza | 0.5–0.9 s | noisy; `multiMatch` adds about 25 ms on 941320, the same with `t:lowercase` and `(?i)` |

There is no measurable difference between `t:lowercase` and `(?i)` on any engine, so performance is not an argument either way.

### The `t:lowercase` rules (done)

47 SecRule statements in 45 rule IDs use `t:lowercase`: 38 on `@rx`, 9 on other operators.

* **Stay as they are (non-regex operators):** `@within` in 920420, 920440, the 920480 chain and 922100; `@streq` in the 920650 chain and 921250; `@contains` in 941181 and 955300. The ninth, `t:lowercase,t:length` before `@gt` in 920520, is being removed in [#4942](https://github.com/coreruleset/coreruleset/pull/4942): the step is a no-op on ModSecurity, but on Coraza it shrinks the length of non-ASCII input (40 KELVIN SIGN characters, 120 bytes, measured as 40), so an oversized `Accept-Encoding` header went unflagged.
* **`@rx`, need a matching change elsewhere:** 901370 builds `tx.allowed_request_content_type` from its capture, which 920420 compares against a lowercased request value; 920450 and 920451 store the matched header name, which a chained `@within` (without `t:lowercase`) compares against a lowercase list. Switching these to `(?i)` keeps the original casing in the stored value and breaks the comparison.
* **`@rx`, straightforward migration candidates (35):** 901360, 920460, 920470, 920480, 920521, 920530, 920600, 920650, 921110, 921160, 921240, 921421, 921422, 922110, 922120, 922130, 922150, 932200, 932205, 932206, 932207, 933110, 933111, 933220, 941240, 941310, 941320, 943110, 943120, 944100, 944110, 944120, 944140, 944240, 944250. 920480 and 922150 also store their match, but every reader of it applies `t:lowercase` again. 932200 and 932205 pass their match to chained regexes, which would then see the original casing; those regexes only use `/`, `\s` and character ranges that cover both cases, so they are unaffected.

### crs-linter hook point (done)

The hook exists. crs-linter 1.3.0 already ships `lowercase_ignorecase` (`crs_linter/rules/lowercase_ignorecase.py`, 52 lines), which receives each SecRule's operator and parsed actions. A "`t:lowercase` next to `@rx`" check is a new `Rule` subclass of about 20 lines in the same directory, picked up by the linter automatically. The three exceptions above can use the existing per-rule exemption comment, `#crs-linter:ignore:<check-name>`. Note that `lowercase_ignorecase` only fires when the regex *starts* with `(?i)`, so an inline flag later in the pattern is not caught today.

## Notes from the retreat

