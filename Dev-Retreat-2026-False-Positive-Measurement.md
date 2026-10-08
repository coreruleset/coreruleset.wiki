# False-positive measurement, round 2

This project continues the [2025 quantitative tests project](Dev-Retreat-2025-Quantitative-Tests-Fix), which found that the go-ftw quantitative job always reported zero false positives because it compared `main` against `main`. That bug is fixed, so the job now reports something, but it only measures one corner of the problem. The goal for the retreat is to make the measurement trustworthy at every paranoia level, clear the natural-language false positives it exposes, and use the numbers to decide which noisy rules deserve a different paranoia level.

The corpus is the Leipzig news-sentence set used since 2025. The tracking issue is [#4354](https://github.com/coreruleset/coreruleset/issues/4354), a continuation of round 1 ([#3392](https://github.com/coreruleset/coreruleset/issues/3392), after the 2023 retreat). Its table of rule hits was refreshed on 2026-10-07 against `178d58a0`: PL1 is nearly clean (one hit each for 933160, 942100, 942230 and 942360), while PL2 is dominated by 942200 (199 hits, up from 121 after [#4476](https://github.com/coreruleset/coreruleset/pull/4476)), 932236 (71), 942131 (52) and 942440 (20). So the issue is still labelled in progress, but its sub-issue list still has two unfilled `#XXXX` placeholders.

The CI side already does more than the bullet assumes. `.github/workflows/quantitative.yaml` on `main` runs one matrix entry (`eng`, 2023, 10K) with go-ftw 2.5.0 across all four paranoia levels, compares the PR against `main`, and posts cumulative per-PL totals, newly firing rules, rules that stopped firing and per-rule deltas. go-ftw's own regression detection decides pass/fail; on a regression the `quantitative-testing-approval` environment requires a reviewer to approve. What it does not do: run a corpus larger than 10K, run other languages, or place payloads anywhere but `ARGS`. The weekly 1M-sample PL4 job in [#4391](https://github.com/coreruleset/coreruleset/pull/4391) is still a draft because, as M4tteoP found in January, PL4 matches every one of the 1M cases, so go-ftw needs work before the trend graph means anything.

Draft measurements by fzipi on clean `main` (commit `8bfd6991`, same corpus, one `ftw quantitative` run per level, posted on [#4660](https://github.com/coreruleset/coreruleset/issues/4660)) show why PL4 saturates:

| PL | FP hits | corpus | aggregate ratio |
|-|-:|-:|-:|
| 1 | 84 | 10,000 | 0.84 % |
| 2 | 717 | 10,000 | 7.17 % |
| 3 | 4,606 | 10,000 | 46.06 % |
| 4 | 17,210 | 10,000 | 172.1 % |

That draft draws three findings. First, `falsePositives` counts rule hits, not flagged sentences (84 + 633 + 3,889 + 12,604 = 17,210), so a ratio above 100 % is normal and the figure is not a per-sentence rate. Second, the thresholds proposed in #4660 (5 % at PL2, 10 % at PL3) would fail on clean `main`, so any ceiling has to be anchored to measured baselines. Third, the aggregate is dominated by a few strict rules: 920273 (10,000 hits, essentially every sentence), 920272 (3,489) and 942432 (2,604). The draft therefore recommends gating on per-rule new-versus-old deltas, extending the matrix to PL2 and PL3, and not gating the PL4 aggregate. #4660 was closed on 2026-09-04 after maintainers agreed that reporting absolute counts per paranoia level (now done, see [#4772](https://github.com/coreruleset/coreruleset/pull/4772)) catches a regression like 942200's, even without ratio thresholds.

The benign-traffic idea comes from [Project Seaweed](https://github.com/coreruleset/project-seaweed), the CVE-replay tool (originally GSoC 2022). It now has a `false-positives` command that replays the CRS regression suite as benign traffic, and its issue #164 explains the motivation: a block rate without a false-positive rate cannot tell better detection from more blocking. The specific proposal to move 920273 (currently PL4), 932350 (PL3) and 931130 (PL2) to a lower paranoia level could not be located in any issue; treat it as unverified until its author confirms the source and the data behind it.

The go-ftw side matters as much as the rules. Placement of the payload (go-ftw#673, with a pull request open as go-ftw#674) decides whether rules that target `REQUEST_FILENAME` or headers are measured at all, and the Coraza discrepancy in go-ftw#392 decides whether the same gate can be trusted on both engines. Both are open, so part of the week may be spent in the go-ftw repository, not in the rules.

## Outcome we want

* The per-rule, per-PL regression signal the PR job already emits turned into a written policy: which deltas block, which only need an approval, and whether a larger corpus or a second language is added to the matrix.
* The go-ftw payload-placement change (go-ftw#674) reviewed, and its effect on the numbers recorded.
* go-ftw quantitative runs give numbers that match the reference ModSecurity setup, so the weekly PL4 job in #4391 can leave draft.
* The PL2 natural-language false positives in #4354 are triaged, with 942200 and 932236 first, and the open sub-issues have real numbers.
* One written baseline per paranoia level (hits per rule, not only totals) that later PRs are compared against, refreshed when the baseline shifts.
* A decision, backed by corpus and benign-traffic data, on whether 920273, 932350 and 931130 move paranoia level, stay, or get narrower regexes.

## Issues and pull requests

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [#4354](https://github.com/coreruleset/coreruleset/issues/4354) | Quantitative testing: Round 2 of testing and squashing natural language false positives | open | RedXanadu | tracking issue and per-rule hit table, latest refresh 2026-10-07 |
| [#4391](https://github.com/coreruleset/coreruleset/pull/4391) | feat(ci): Weekly quantitative tests | open (draft) | M4tteoP | weekly 1M PL4 run with a trend page; parked because PL4 matches every case |
| [#4660](https://github.com/coreruleset/coreruleset/issues/4660) | Test for false positives above PL-1 using the corpus | closed | EsadCetiner | asked for ratio thresholds after the 942200 regression; closed once per-PL counts were reported |
| [#4772](https://github.com/coreruleset/coreruleset/pull/4772) | fix(ci): don't gate quant comment update | merged | M4tteoP | stops the manual-approval gate from blocking the PR comment |
| [#4476](https://github.com/coreruleset/coreruleset/pull/4476) | fix(942200): FP against comma and single quote in French addresses | merged | theseion | its 942200 change later made that rule fire widely above PL1 (per #4660) |
| [#4356](https://github.com/coreruleset/coreruleset/issues/4356) | Natural language FPs with rule 932250 PL1 | closed | RedXanadu | the one sub-issue of #4354 already checked off |
| [#3392](https://github.com/coreruleset/coreruleset/issues/3392) | Quantitative testing: Round 1 of testing and squashing natural language false positives | closed | RedXanadu | the 2023 retreat predecessor of #4354 |
| [go-ftw#392](https://github.com/coreruleset/go-ftw/issues/392) | quantitative: ftw + Coraza with libInjection reports incorrect numbers | open | RedXanadu | Coraza numbers differ from ModSecurity; traced to a `SecUnicodeMapFile` difference |
| [go-ftw#673](https://github.com/coreruleset/go-ftw/issues/673) | quantitative: support placing the corpus payload in the URL path and/or a header | open | fzipi | corpus only ever lands in ARGS, so rules on `REQUEST_FILENAME` or headers are untested |
| [go-ftw#674](https://github.com/coreruleset/go-ftw/pull/674) | feat(quantitative): add --placement flag for path and header payloads | open | fzipi | implements #673 |
| [project-seaweed#164](https://github.com/coreruleset/project-seaweed/issues/164) | Measure the false positive rate | closed | fzipi | benign-traffic FP rate next to the block rate |

The table lists the issues and pull requests the project touches directly. Round 1 and the 2025 retreat page give the history, and the go-ftw and Seaweed rows are the places where measurement tooling lives.

## Likely contentious

* **Gate shape.** An aggregate ratio gate is useless at PL3 and PL4; the PR job now reports per-rule deltas at every PL. Whether a delta blocks on an absolute number, a percentage, or only when a new rule appears is not settled.
* **Moving rules between paranoia levels.** Lowering 920273 from PL4 would make a rule that fires on every natural-language sentence run at far lower levels. Moving any rule changes what users who tuned against the current levels get. This is a policy change and needs the data first.
* **Corpus representativeness.** News sentences go through `ARGS` only. They say little about URL paths, headers or JSON, and Seaweed's regression-suite replay is a different kind of benign traffic. How far to trust either is open.
* **Engine parity.** Coraza and ModSecurity disagree on the corpus numbers (go-ftw#392), so a gate that is right for one engine can be wrong for the other.
* **Who approves new false positives.** Since 2025 the job pauses for a manual approval instead of failing. With per-rule gates there will be more pauses, so who may approve and for what reason may need writing down.
* **Stale baseline.** The 8bfd6991 numbers are one draft run on one commit. Any ceiling built from them has to be re-measured first.

## Notes from the retreat
