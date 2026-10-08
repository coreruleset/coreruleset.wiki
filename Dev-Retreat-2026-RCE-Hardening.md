# RCE/shell-evasion hardening

The Unix RCE rules (REQUEST-932) are the source of most open false-negative evasion reports and, at the same time, of a long tail of natural-language and token false positives. This project treats them as one body of work: decide what the Unix word rules should require in order to match, instead of patching each report on its own. The week is meant to produce a design we agree on and as many of its small, mechanical pieces as fit.

Three recent false-negative reports share a theme: shell syntax that is not "a command word right after a separator". [#4789](https://github.com/coreruleset/coreruleset/issues/4789) shows `;while true; do ls; break; done` passing, [#4790](https://github.com/coreruleset/coreruleset/issues/4790) shows `;$0 -c whoami`, and [#4732](https://github.com/coreruleset/coreruleset/issues/4732) is a Velocity SSTI payload (`#set($str=$class.inspect("java.lang.Boolean").type)`) that nothing detects; the SSTI one is in a different rule family and is the odd one out here.

On #4789 the maintainers already narrowed the question: loop keywords alone are too common to match, and the reported `;...;ls` payload evades because `ls` is excluded from the PL1 word list, not because of the loop. The real gap is a non-excluded command reachable only through `do`.

On #4790 the claim that `$0 -c` always works was disputed in the thread (it depends on how the shell was started), and a maintainer pointed out that the reported query string has nothing in common with a shell command.

The opposite problem sits in the same rules. [#4356](https://github.com/coreruleset/coreruleset/issues/4356) (natural-language false positives at PL1) was fixed by [#4837](https://github.com/coreruleset/coreruleset/pull/4837), merged on 2026-10-07.

It replaced the `.*` that the `@` suffix gave the `command`, `env`, `eval`, `time` and `watch` prefixes with an explicit `-option [argument]` loop, because changing `@` globally breaks the bug-bounty tests for 932230 and 932232 (about 29 failures when tried).

Its description reports the English-corpus false positives at PL2 for 932230 going from 2577 to 0 and 932250 from 2601 to 24. The `builtin` report ([#4788](https://github.com/coreruleset/coreruleset/issues/4788), fix in [#4791](https://github.com/coreruleset/coreruleset/pull/4791)) is a different mechanism (substring match) and both are still open.

Several open PRs touch the same `.ra` includes and need to be triaged together so they do not conflict.

## Starting point

A private draft proposal exists, published as a [gist for discussion](https://gist.github.com/fzipi/de678f1601c46011e82465a91337dd69). It is a draft, not a decision; everything below is its content, to be challenged at the retreat. It was measured on `main` plus #4837.

Its main findings: with #4837 in, PL1 is close to zero on the news-prose corpus, and the remaining volume is PL2/PL3, dominated by 932236 (7,462 hits per 1M English sentences, 27,135 German, 94,617 Spanish), which matches any value that begins with a command-like word (`last`, `file`, `make`, and two-letter words such as `la`).

Most false positives users actually file are not prose at all but paths, User-Agent strings, tokens and JSON, which the quantitative gate does not contain.

The big auto-generated PL1 exclusion list turns out to gate only the start-of-value rules; with a required shell prefix, 932235 stays at a low false-positive rate even with the full word list.

The draft also finds that only the rules built on the `cmdline unix` processor have per-letter anti-evasion (`w'g'et`, `w\get`), while the 4-letters-and-up rules do not, so the generic PL2 rule 932240 is load-bearing.

The proposed direction is to restructure the Unix word rules around evidence while keeping rule IDs, delivered as a sequence of small PRs: first mechanical fixes (932200 currency, 932271 tilde digits, 932236 separator and short words, `(?i)` on 932301/932321, missing tests and `.ra` sources), then a measurement phase with non-prose corpora (URL paths, User-Agents, tokens, JSON), then letting "shell-shaped argument" rather than a dictionary list decide the paranoia level, then the gaps (control-flow syntax for #4789/#4790). It asks for five decisions before the structural phase, listed under "Likely contentious".

## Outcome we want

* a shared answer on whether the Unix word rules are restructured (argument shape and context) or only tuned in place, recorded before any large regex change is written
* a short triage of the open PRs below: merge, rework or close, in an order that avoids conflicting edits to the same `.ra` files
* a decision on the control-structure and `$0 -c` reports (#4789, #4790): a bounded rule, a documented non-goal, or a PL3-only detection
* a plan for the missing measurement (non-prose false-positive corpora) so structural changes can be judged
* the first mechanical fixes from the draft opened as PRs, each with a before/after quantitative delta

## Issues and PRs

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [#4789](https://github.com/coreruleset/coreruleset/issues/4789) | Shell control structures might help evading RCE rules | Open | HackingRepo | `;while true; do ls; break; done` evades; maintainers say loop keywords alone are too common, a gated rule is possible |
| [#4790](https://github.com/coreruleset/coreruleset/issues/4790) | Command Injection Possible in some cases it depends from PL1 to PL3 | Open | HackingRepo | `;$0 -c whoami` not detected; reproducibility depends on the shell, thread disputes the severity |
| [#4732](https://github.com/coreruleset/coreruleset/issues/4732) | One SSTI payload left undetected from PL1 to PL3 | Open | HackingRepo | Velocity `#set($str=$class.inspect("java.lang.Boolean").type)`; only a source link was added, no triage yet |
| [#4356](https://github.com/coreruleset/coreruleset/issues/4356) | Natural language FPs with rule 932250 PL1 | Closed | RedXanadu | quantitative-testing FP report; closed 2026-10-07 when #4837 merged |
| [#4837](https://github.com/coreruleset/coreruleset/pull/4837) | fix(unix): match prefix options explicitly instead of `.*` | Merged | fzipi | the five wrapper prefixes take an explicit option loop instead of `.*` (12 rules regenerated) |
| [#4788](https://github.com/coreruleset/coreruleset/issues/4788) | False Positive at PL1 with the word "builtin" | Open | HackingRepo | `builtin-dark-template` in a request value triggers an RCE rule at PL1 |
| [#4791](https://github.com/coreruleset/coreruleset/pull/4791) | fix(unix): substring false positives with `builtin` command | Open | EsadCetiner | fix for #4788; quantitative run reported no new false positives |
| [#4737](https://github.com/coreruleset/coreruleset/pull/4737) | feat(unix): update command list for no argument commands | Open | EsadCetiner | adds about 40 commands to the no-argument list (932340) and 10 to `unix-shell.data` |
| [#4657](https://github.com/coreruleset/coreruleset/pull/4657) | feat: update unix shell builtins | Open (draft) | Xhoenix | updates shell builtins and rule 932161; review asked for PL1 English-word exclusions |
| [#4811](https://github.com/coreruleset/coreruleset/pull/4811) | feat: update `unix-shell-4andup.ra` | Open (draft) | Xhoenix | adds `hollywood` and `xcowsay`; reviewer asks whether they are an attack risk at all, quantitative run flagged new FPs |
| [#4759](https://github.com/coreruleset/coreruleset/pull/4759) | fix(932238): substring false positive with `dnf` and `who` | Open | EsadCetiner | adds `@` to `dnf` and `who`; also adds backtick-as-argument detection to other rules |
| [#4757](https://github.com/coreruleset/coreruleset/pull/4757) | fix(932120): enforce boundary to reduce substring false positives | Open | EsadCetiner | moves 932120 from `@pm` to `@rx` with a boundary; closes #3384 |
| [#4354](https://github.com/coreruleset/coreruleset/issues/4354) | Quantitative testing: Round 2 of testing and squashing natural language false positives | Open | RedXanadu | umbrella issue that #4356 belongs to |
| [#4568](https://github.com/coreruleset/coreruleset/issues/4568) | Command Injection evaison pl3 | Closed | HackingRepo | earlier `$a`-style obfuscation report cited by the draft proposal |

## Likely contentious

* **Control-flow detection.** Matching `for/while ... do` risks turning into a shell parser, and `do`/`then` are ordinary English words; the thread on #4789 already says "never `.*`". Whether to add a rule at all, and at which PL, is open.
* **Argument shape instead of word lists.** The draft's central bet is that "does the first argument look like a shell argument" should set the paranoia level, replacing the 761-line PL1 exclusion list as rule input. This is the kind of change that sank [#3532](https://github.com/coreruleset/coreruleset/pull/3532) (unified prefixes, 4 to 47 FPs in 932235), so it needs the new corpora first.
* **Keep rule IDs but change semantics.** Existing user exclusions keep working, but a rule ID that means something different complicates changelogs and LTS backports.
* **`REQUEST_FILENAME` policy.** The draft proposes prefixed rules keep it and start-of-value rules drop it (as #4842 did for 932260), which pulls against the earlier GHSA about 932 rules missing that target.
* **Word-list growth.** Adding more commands ([#4737](https://github.com/coreruleset/coreruleset/pull/4737), [#4657](https://github.com/coreruleset/coreruleset/pull/4657), [#4811](https://github.com/coreruleset/coreruleset/pull/4811)) widens the false-positive surface of the very rules we want to restructure; whether to freeze additions until the design is settled is a real question.
* **What counts as a gap.** Several reports (including #4789's payload) evade because a word is deliberately excluded at PL1, not because of missing syntax; deciding which of those are accepted tradeoffs needs the existing-coverage check before any new pattern is added.

## Notes from the retreat
