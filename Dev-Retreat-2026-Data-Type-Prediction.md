# Data Type Prediction for Lazy Rule Execution

Most CRS rules run a regex against every value of every target variable, even when the value could
never match because of its shape: a purely numeric parameter cannot carry a `<script>` payload, a
boolean cannot carry a path traversal. The idea is to attach type metadata to values and type
filters to rules, so an engine can skip a rule when the value's type excludes it. This is the year
to turn a two-year-old agreement into a written design that all engines can implement the same way.

The idea was proposed at the 2024 retreat in Woburn, according to fzipi's comment on the first Coraza PR. No other trace of it exists in the
2024 wiki pages (a search for "type", "lazy" and "prediction" in `Dev-Retreat-2024` and
`Dev-Retreat-2024-Topics` finds nothing), and no CRS issue tracks it either; searches for "data
type" and "lazy" in coreruleset/coreruleset return only unrelated false-positive reports. It came
back in [Dev Retreat 2025 Topics](Dev-Retreat-2025-Topics), added by @M4tteoP, as a project with
four next steps: formalize a design document owned by CRS, run performance tests or estimations,
enrich CRS with the necessary tags, and facilitate discussion among engine developers. None of the
four has a recorded result. fzipi's reply on that PR (Nov 2024) said that
the agreement "was proposed here at the lodge" and still needed at least a wiki page.

Both Coraza attempts share one design, written by @jptosso: filters named `alphanumeric`, `uri`,
`domain`, `numeric`, `boolean` and `unicode`, each usable as positive or negative, attached with a
plain `tag` so that no new action is needed ("to maintain regression"). The example syntax is
`tag:'filter:uri,!alphanumeric,boolean,!numeric'`. The build plan was: extend collection values with
metadata, parse and validate the tag at rule load, match at transaction level, and support
transformations and `multiMatch`. The last point is the hard one, since a transformation can change
the type of a value (`t:urlDecodeUni` turns an opaque string into something with `<` in it), so it
is unclear which type the filter is evaluated against.

Meanwhile the engine side moved in a different direction.
[corazawaf/coraza#1534](https://github.com/corazawaf/coraza/pull/1534) (merged, @jptosso, Mar 2026)
adds a literal pre-filter to `@rx` so that most non-matching evaluations are skipped without running
the regex. It reuses #1363 as a base according to the closing comment, but it needs no CRS metadata.
Any estimate of what type filters would still save must be measured against that baseline.

## Outcome we want

* A design document owned by CRS (in the wiki or a CRS repository), covering the filter vocabulary,
  positive and negative semantics, and how filters interact with transformations and `multiMatch`.
* A performance estimation method that runs without an engine implementation: classify the values in
  sample traffic by type, count how many rule evaluations a filter would skip, and compare with the
  cost saved. The [rules-performance-tests](https://github.com/coreruleset/rules-performance-tests/)
  repository and the sample traffic from last year are the natural inputs. The target is a go/no-go
  number, not a benchmark suite.
* A decision on the metadata format in rules: tag syntax, whether it stays a `tag:` (current
  proposal) or becomes a dedicated action, how crs-linter validates it, and how engines that ignore
  it keep working unchanged.
* Alignment with engine maintainers (Coraza, ModSecurity v2 and v3) on semantics, so the same rule
  file behaves the same way everywhere. The output is a short list of what each engine commits to,
  or an explicit "not planned".

## Referenced pull requests

No CRS issues are referenced; the project has no tracking issue yet, and creating one is part of the outcome.

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [coraza#1194](https://github.com/corazawaf/coraza/pull/1194) | feat(transaction): data type prediction for lazy predictions | closed, not merged | jptosso | first implementation: metadata on collection values, `filter:` tag parsing, matching in `rule.go` and the transaction (about 25 files) |
| [coraza#1363](https://github.com/corazawaf/coraza/pull/1363) | feat: add Metadata analysis to rules and lazy parse | closed, not merged | soujanyanmbri | cleaned-up re-submission of the same design, with tests and a testing engine profile |
| [coraza#1534](https://github.com/corazawaf/coraza/pull/1534) | perf: optimize @rx operator with literal pre-filtering | merged | jptosso | related but independent speedup of `@rx`; no rule metadata |

## What happened to the two Coraza PRs

#1194 was opened in Nov 2024 right after Woburn. The review thread has three comments: @jcchavezs
asked where the CRS and ModSecurity agreement was documented, @fzipi answered that it was agreed at
the retreat and a wiki page was still needed, and @piyushroshan noted that negative filters were
still unimplemented. It was closed without merge on 24 May 2025, a day after #1363 was opened.

#1363 (opened 23 May 2025 by @soujanyanmbri, who says it was done "following discussions with
@piyushroshan and @jptosso") carries the same description and adds `value_metadata_test.go`,
`metadatafilter.go` and a profile in `testing/`. It collected only a Codecov report (90% patch
coverage, 96 commits behind main at the time) and no review at all, then sat for ten months.
@jptosso closed it on 12 Mar 2026 with the comment "Used as the base for #1534", so the code was
partly recycled for the `@rx` pre-filter. The visible reason for stalling is therefore that no one
owned the CRS side: there was no design document to review the Coraza code against, no tags in the
rules to exercise it, and no measured gain to justify the churn (the diff touches every collection
implementation). That is an inference from the threads, not a statement from the authors.

## Likely contentious

* **Is it still worth it after #1534.** If the literal pre-filter already skips most non-matching
  `@rx` evaluations, type filters may only pay off for the few rules where no literal can be
  extracted. The estimation step has to answer this first, before any tag is written.
* **Which type wins after a transformation.** A value classified as `numeric` before
  `t:urlDecodeUni` or `t:base64Decode` can be something else afterwards; evaluating the filter on
  the raw value is a bypass risk, re-classifying after each transformation costs what we wanted to
  save.
* **A false classification is a security bug.** A wrong `!numeric`, `alphanumeric` or `unicode`
  filter silently disables a detection. The vocabulary needs exact, testable definitions (is `1e5`
  numeric, is `true` boolean, is a bare `%41` alphanumeric), and the six names inherited from 2024
  may not be the right set.
* **Tag versus action, and the portability of the tag.** Using `tag:` keeps old engines working, but
  overloads a documentation field with behavior and makes the linter's `approved_tags` list a de
  facto specification.
* **Engine scope.** Whether ModSecurity v2 or v3 would implement anything is unknown, so CRS may end
  up with a feature that only Coraza honors.

## Notes from the retreat
