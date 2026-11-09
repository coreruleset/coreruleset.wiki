# RCE/shell-evasion hardening

The Unix RCE rules (REQUEST-932) are the source of most open false-negative evasion reports and, at the same time, of a long tail of natural-language and token false positives. This project treats them as one body of work: decide what the Unix word rules should require in order to match, instead of patching each report on its own. The week is meant to produce a design we agree on and as many of its small, mechanical pieces as fit.

Three recent false-negative reports share a theme: shell syntax that is not "a command word right after a separator". [#4789](https://github.com/coreruleset/coreruleset/issues/4789) shows `;while true; do ls; break; done` passing, [#4790](https://github.com/coreruleset/coreruleset/issues/4790) shows `;$0 -c whoami`, and [#4732](https://github.com/coreruleset/coreruleset/issues/4732) is a Velocity SSTI payload (`#set($str=$class.inspect("java.lang.Boolean").type)`) that nothing detects; the SSTI one is in a different rule family and is the odd one out here.

On #4789 the maintainers already narrowed the question: loop keywords alone are too common to match, and the reported `;...;ls` payload evades because `ls` is excluded from the PL1 word list, not because of the loop. The real gap is a non-excluded command reachable only through `do`.

On #4790 the claim that `$0 -c` always works was disputed in the thread (it depends on how the shell was started), and a maintainer pointed out that the reported query string has nothing in common with a shell command.

The opposite problem sits in the same rules. [#4356](https://github.com/coreruleset/coreruleset/issues/4356) (natural-language false positives at PL1) was fixed by [#4837](https://github.com/coreruleset/coreruleset/pull/4837), merged on 2026-10-07.

It replaced the `.*` that the `@` suffix gave the `command`, `env`, `eval`, `time` and `watch` prefixes with an explicit `-option [argument]` loop, because changing `@` globally breaks the bug-bounty tests for 932230 and 932232 (about 29 failures when tried).

Its description reports the English-corpus false positives at PL2 for 932230 going from 2577 to 0 and 932250 from 2601 to 24. The `builtin` report ([#4788](https://github.com/coreruleset/coreruleset/issues/4788), fix in [#4791](https://github.com/coreruleset/coreruleset/pull/4791)) is a different mechanism (substring match); both are still open.

Several open PRs touch the same `.ra` includes and need to be triaged together so they do not conflict.

## The proposal

The proposal below started as a draft [gist](https://gist.github.com/fzipi/de678f1601c46011e82465a91337dd69) (2026-10-06) and is merged into this page so the discussion has one place. It is a draft, not a decision, and is meant to be challenged at the retreat. Its measurements were taken on `main` at 500ae6e7a plus #4837; where `main` has moved since, the text says so.

### What the data says

**False positives on the prose corpus are a PL2/PL3 problem now.** go-ftw quantitative, Leipzig news 2023, 1M sentences per language, all paranoia levels active. Rules not shown fired fewer than 30 times in every language.

| rule | PL | eng | deu | spa | what matches |
|-|-|-:|-:|-:|-|
| 932236 | 2 | 7,462 | 27,135 | 94,617 | sentence-initial command word + space/comma: `last`, `yes,`, `file`, `make`, `local`, `watch`, `set`, `look`, `head`; `ab` (2.7% of all German sentences); `la`, `es`, `su` (9.5% of all Spanish sentences) |
| 932200 | 2 | 1,710 | 192 | 175 | 56% currency `$1.5 million` via the `\$[0-9]` branch; the rest apostrophe…`/` (`company's EV/Sales`) and `2/3 of Zions'` |
| 932240 | 2 | 1,249 | 746 | 736 | currency prefixes `C$140`, `US$3`, `EC$4`; contractions `'couldn't`, `"let's`, `O'Neill's` |
| 932290 | 3 | 1,174 | 39 | 48 | quoted contractions `'it's`, `'I'm` |
| 932238 | 3 | 1,022 | 15 | 43 | `Name (), who …`: stripped-link parentheses, then `who` |
| 932271 | 2 | 118 | 4 | 6 | `~[0-9]+`: `~4 million`, `~1%` |
| 932235 | 1 | 94 | 7 | 4 | the `time <word>` / `command <word>` prefix mid-sentence (`first-time head`) |
| 932250 | 1 | 24 | 5 | 3 | residual |
| 932260 | 1 | 6 | 7 | 2 | residual |

With #4837 in, PL1 is near zero on prose. Everything above 100 per 1M is at PL2 or PL3, and 932236 is 7–50× the next rule in every language. The corpus is sorted into alphabetical blocks, so the Spanish rate is dominated by runs of sentences starting with "La …"; the per-word mechanism matters, not the exact rate.

**The false positives users actually report are not prose.** Of about 150 932-related issues since 2023, the themes by count are: natural-language words in the command lists (932260 ×11, 932236 ×7, 932250 ×5, 932235 ×4, 932230 ×3); names and product words (Axel, Chef, cron, perl, which became exclusion entries); User-Agent and Referer strings (932236/237/239, 932200/205; #4761 and #4783 still open); cookies, session tokens and base64 (932236/250/260); JSON and API bodies (932130/235/260/125); Windows/PowerShell words (932380/125, #4437 open); URL paths (932160 `/cgi-bin/show.pl` in #4753, 932270 `~20`); WordPress REST bodies. Paths, tokens, User-Agents and JSON do not appear in a news-sentence corpus, so the CI quantitative gate cannot see the class of false positive behind most of the issue traffic. That is the biggest measurement gap, and phase 1 below is about closing it before any structural change.

**Where detection starts.** Replaying all 338 PL2/PL3 regression payloads against a PL4 stack: 85 are also caught at PL1 by a 932 rule, 208 only from PL2, 45 only from PL3. The PL3-only families are globbing and wildcards (932190), quoted-letter splitting `'i'fconfig` (932290), the words `vi`/`w`/`who`/`ps` (932232/238), CRLF plus SMTP/IMAP verbs (932301/311/321), history expansion `!!` (932331) and bare command words without arguments (932350). Each is a deliberate PL placement; none looks accidental.

**The PL1 exclusion list gates less than its name suggests.** `exclude/unix-shell-fps-pl1.ra` (761 lines when measured, 772 on `main` today; 402 base words, 146 of them English dictionary words, auto-generated) was probed with all 205 `@` words in two contexts:

| context | caught at PL1 | PL2 only | PL3 only | nothing |
|-|-:|-:|-:|-:|
| `;word x` (after a separator) | 121, of which 115 via 932235, which excludes only the 10 curated words | 73 | 4 | 7 |
| `word x` (start of value) | 0 | 191 (932236) | 7 | 7 |

So the big list only gates the start-of-value rules (932250/932260). For prefixed input the effective PL1 exclusion is the 10-word curated list, and 932235 keeps about 597 of 607 "4andup" words live at PL1 with 94 false positives per 1M. This is the strongest argument in the proposal: **a required shell prefix is a low-false-positive signal even with the full word list, and start-of-value matching is the false-positive generator.** The seven words no 932 rule detects in either context are `as at more python ruby rust time` (`python`/`ruby` are `~` no-space variants by design; `rust` is in no include list at all). Short words after a separator are PL2-only: `;cat x`, `;cp x`, `;mv x`.

**Structural findings.**

- `t:cmdLine` is on 932120/130/131/140/160/161/190/237/238/270/271 but on none of the Unix word rules except 932238 (932232 has `t:none` only). Removing it from 932238 breaks none of its tests.
- 932301 and 932321 (PL3 SMTP/POP3) have no `(?i)` and only `t:none,t:escapeSeqDecode`, so they match only upper-case verbs. SMTP verbs are case-insensitive (RFC 5321 §2.4), so lower-case `data`/`quit` is a trivial bypass of rules that exist only to catch them. Their PL2 siblings use `(?i)`.
- `REQUEST_FILENAME` was dropped from 932260 alone ([#4842](https://github.com/coreruleset/coreruleset/pull/4842)), while 932250, 932340, 932236, 932239 and 932237 still scan it, and [GHSA-575j-qr6p-9763](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-575j-qr6p-9763) was about 932 rules *missing* it. There is no stated policy; see "`REQUEST_FILENAME` policy" below.
- 932239 on `REQUEST_FILENAME` is fully subsumed by 932236 (same PL, same transformation, subset word list); only its User-Agent/Referer targets add coverage.
- 932130 and 932131 have byte-identical regexes and differ only by targets (header targets at PL2). That is intentional, and they already share a source through an include.
- At measurement time six rules had no `.ra` source: 932120, 932160, 932161, 932170, 932330, 932331. 932120 got one in [#4757](https://github.com/coreruleset/coreruleset/pull/4757); 932160 and 932161 use `@pmFromFile`, so there is no regex to move; [#4951](https://github.com/coreruleset/coreruleset/pull/4951) adds the other three. Eleven rules had no negative tests (932161/170/171/210/220/231/280/290/330/331/371), also covered by #4951.
- Stale comments: a reference to the removed 932105, two "New in CRSv4: renumbered" notes, the claim that `/usr/bin/cc` is "otherwise blocked by 932250" (`cc` is PL1-excluded), and a rule-relations block copied into about a dozen headers that no longer describes the exclusion-list split. #4951 fixes these.
- Prior art that constrains the design: [#3532](https://github.com/coreruleset/coreruleset/pull/3532) (unified evasion prefixes) died on a 4 → 47 false-positive jump in 932235; #3751 (`!!` history rule) died on `|a|` in maths text; #4664 (15 `cat` rules) was unreviewable for lack of `.ra` sources and tests; #4591 (drop the `{` prefix) stalled for lack of false-positive evidence.

**Half the word rules have no anti-evasion, and `t:cmdLine` is not a full substitute.** Only the rules whose `.ra` wraps the word list in the `cmdline unix` processor get the per-letter evasion class: 932230, 932232, 932238, 932250 and 932220. The 4andup consumers (932235 and 932260 at PL1, 932236 at PL2, 932237, 932239, 932340, 932350) use the raw list with a suffix approximation, presumably because 607 words with per-letter classes make too large a regex. Live probes:

| payload | fires | lowest PL |
|-|-|-|
| `;wget x`, `;curl x` | 932235, 932236, 932260 | 1 |
| `;w'g'et x`, `;w"g"et x`, `;c'u'rl x` | 932240, 932290 only | 2 |
| `;w\get x`, `;wg$uet x`, `;wg[e]t x`, `;cu$url x` | 932240 only | 2 |
| `;l's' -la`, `;l\s -la`, `;l$us -la` (upto3 word) | 932230, 932250 | 1 |

A quote, backslash or empty variable inside any command word of four letters or more is invisible to every word rule; only the generic 932240 at PL2 sees it. That makes 932240 load-bearing, not redundant.

`t:cmdLine` behaves the same on ModSecurity v2, v3 and Coraza: it deletes `" ' \ ^`, collapses space, `,`, `;`, tab, CR and LF to one space, deletes a space before `/` or `(`, and lowercases. It never touches `$`, `{`, `[`, `)`, `|` or `&`, so it covers three of the evasion characters and none of the `$u`, `${u}`, `[e]` or `||$v` forms. Measured:

- Added to all six PL1/PL2 word rules: 64 regression failures (932230 ×16, 932235 ×20, 932236 ×21, 932239 ×5, 932250 ×2). Every failure has one of two shapes: `;cmd` loses its separator because `;` became a space, or `cmd /path` becomes `cmd/path`, which the `@` suffix does not accept.
- Added to the three start-of-value rules only (932250/932260/932236): `w'g'et -O x`, `w"g"et -O x`, `w\get -O x`, `c'u'rl x` and `WGET -O x` now hit 932260/932236 at PL1/PL2; `wg$uet -O x` still only hits 932240. False positives on the 100K English corpus: 932236 759 → 766, 932250 1 → 1, 932260 0 → 0, which is noise. The 23 remaining failures are the two shapes above, so the suffix must also accept `/` and `(`, and the start anchor must allow one leading space.

For the prefixed rules (932230/932235), `t:cmdLine` destroys their main signal (`;`), so they stay `t:none`. For the start-of-value 4andup rules it closes the quote/backslash/caret gap at PL1, at the cost of a regenerated suffix and anchor, and it is far cheaper than running 607 words through the per-letter processor. The `$`-based evasions stay with 932240 at PL2 either way.

### Approaches

- **A. Incremental tuning.** Fix each top false-positive mechanism in place (currency in 932200/240, digits in 932271, the comma separator and two-letter words in 932236, the wrapper words mid-value in 932235), add `(?i)` to the PL3 mail rules, fill the test and `.ra` gaps. Low risk, one PR per change with a quantitative delta. It leaves the architecture as it is: the auto-generated list stays the PL1 gate for start-of-value rules, and 932236 stays "any value that begins with an English word".
- **B. Restructure the Unix word rules around evidence, keeping the IDs.** Reorganise 932230/235/250/260/236/232/238/340/350 on two axes, context (after a shell separator, or start of value) and argument shape (shell-like, or anything), and let argument shape rather than a dictionary list decide the PL. Rule IDs and messages stay, so user exclusions keep working; what changes is what each rule requires. The auto-generated list is demoted from rule input to a report. Higher effort, it must be gated by a corpus with non-prose input, and it is exactly the kind of change #3532 showed can go wrong without that gate.
- **C. Replace regex word matching with a tokenising operator** (a libinjection-style shell detector). Rejected: no such operator exists across ModSecurity v2, v3 and Coraza, and the rules must stay RE2-compatible.

**Recommendation: B, delivered as a sequence of A-sized PRs**, in the order of the phases below. Phase 0 is pure A and can ship immediately; phase 1 builds the measurement that B needs; phases 2 and 3 are B. Nothing after phase 1 starts until the phase 1 corpora exist, because every structural claim above was made against prose, and the issue tracker says prose is not where the pain is.

### Phase 0: mechanical fixes, no design decision needed

Each is a single PR with a before/after quantitative delta, and none changes a rule's intent. All of them are now open:

| item | PR |
|-|-|
| 932200: the `\$[0-9]` positional-parameter branch causes 56% of its false positives (currency); move it to a PL3 sibling | [#4950](https://github.com/coreruleset/coreruleset/pull/4950) (new rule 932400) |
| 932271: `~4 million` is not dirstack syntax (`~1`, `~+1`, `~-1`); move the bare tilde-digit form to PL3 | [#4947](https://github.com/coreruleset/coreruleset/pull/4947) |
| 932236: drop `,` from the start-of-value suffix (copied from the `@` suffix, where `,` means brace expansion, a context that cannot occur at start of value) and exclude the whole-language two-letter words at start of value only | [#4949](https://github.com/coreruleset/coreruleset/pull/4949) (excludes `es` and `la`) |
| 932235: require the wrapper words (`time`, `command`, `env`, `eval`, `watch`) at start of value or after a separator, as the command words already need | [#4948](https://github.com/coreruleset/coreruleset/pull/4948) |
| 932301/932321: match SMTP and POP3 verbs case-insensitively, with lower-case tests | [#4944](https://github.com/coreruleset/coreruleset/pull/4944) |
| 932239: drop `REQUEST_FILENAME` (subsumed by 932236), so the rule is honestly "User-Agent/Referer only" | [#4945](https://github.com/coreruleset/coreruleset/pull/4945) |
| 932238: drop `t:cmdLine` (its tests pass without it, and the `&w`/`w&t` prose false positives come from the transformation) | [#4946](https://github.com/coreruleset/coreruleset/pull/4946) |
| missing `.ra` sources and negative tests, stale comments, one shared rule-relations block | [#4951](https://github.com/coreruleset/coreruleset/pull/4951) |

### Phase 1: measure what users report (prerequisite for everything structural)

Extend the quantitative gate with corpora that model the inputs behind the issue tracker. go-ftw already accepts custom corpus files, so this is data, not tooling:

- a URL-path corpus (public sitemaps or the Common Crawl path list);
- a User-Agent corpus (public UA lists, including the locale-tagged and set-top-box agents from #4761 and #4783);
- a token corpus (generated base64, hex and JWT-shaped strings; synthetic is fine because the shapes are mechanical);
- a JSON-body corpus (public API fixtures, the ActivityPub samples from #3698 and #3711).

Add `deu` and `spa` to the PR comment alongside `eng`: 932236 at 9.5% of Spanish sentences is invisible today. Report per-rule deltas per corpus, as the comment already does for `eng`. Also lift the per-rule isolation limitation: `-r` cannot be combined with `-P`, so PL2+ rules cannot be measured alone today.

### Phase 2: argument shape replaces the dictionary list (the core of B)

"Shell-shaped argument" means the first argument begins with `-`, `/`, `.`, `~`, `$`, a quote, a backtick, `(` or `{`, or contains `/` or `=`. That covers `ls -la`, `cat /etc/passwd`, `bash -c`, `curl http://x`, `rm -rf` and `FOO=bar cmd`, but not `Last week`, `File photo`, `Get a cloth` or `La casa`.

| | after a separator (`;`, `\|`, `&&`, `$(`, backtick…) | start of value |
|-|-|-|
| shell-shaped argument | **PL1**, full list, no exclusions (today: 932230/932235 with list-based exclusions) | **PL1**, full list, no exclusions (today: 932250/932260 minus 402 words, so `bash -c`, `cat /etc/passwd` and `curl http://` at start of value are PL2) |
| any argument | **PL1** with the 10-word curated list (today's 932235 behaviour, 94 per 1M); short words (upto3) **PL2** | **PL2** with a small curated list, two-letter words excluded (today's 932236: 7,462 per 1M in English, 94,617 in Spanish) |
| no argument | PL3 (932340 stays PL1 for its own no-argument list) | PL3 (932350) |

What this buys: the auto-generated list stops being a rule input (its generator becomes a report of dictionary words currently in the lists); `bash`, `curl`, `rm` and `cat` return to PL1 at start of value when the argument looks like a shell argument; and 932236's prose false positives collapse because `Last week` has no shell-shaped argument. What it costs: `curl evil.com` at start of value with no prefix stays at PL2 (any-argument row), and `cat x` after a separator stays PL2. PL1 coverage should go up, not down, for every payload in the current suite that carries a real argument, and that has to be shown by replaying the regression payloads after the change, not asserted.

Mechanically this changes the `-- @ … ~ …` replacement strings in each rule's `include-except` line and adds one include for the argument class. The word lists and the evasion prefix are untouched, which avoids #3532's failure mode (touching the prefix).

In the same phase, the start-of-value 4andup rules (932260, 932236, and 932250 for parity) get `t:cmdLine` with a cmdLine-aware suffix (`[\s<>&|)$/(]`, no quotes since the transformation removes them) and anchor (`^\s?`). The `t:cmdLine` measurements above show this closes the quote/backslash/caret evasion gap at PL1 for 4+ letter commands with no measurable false-positive change, and the 23 tests it breaks today are exactly the ones the adapted suffix and anchor fix. The prefixed rules (932230/932235) stay `t:none`, because `;` is their signal.

### `REQUEST_FILENAME` policy

One rule, stated in the conf file: prefixed rules keep `REQUEST_FILENAME`, because a `;`, `|` or `$(` inside a path segment is not something a legitimate URL has, and GHSA-575j is about exactly that. Start-of-value rules drop it, because a path segment that begins with a command word (`/get/`, `/last/`, `/file/`) is ordinary; #4842 already applied that reasoning to 932260. Apply it to 932250, 932340, 932236 and 932239 for parity (#4945 does 932239).

### Phase 3: gaps

- Shell control-flow syntax (#4789/#4790): a PL2 rule for `for … in …; do`, `while …; do`, `if …; then`, `case … in` and `$0 -c`, measured against the phase 1 corpora first. `do` and `then` are English words, so the shape, not the word, must carry the match.
- Add `at`, `as`, `more` and `time` to `unix-shell-pl3` so they are detectable somewhere; add `rust` to `4andup` (it is in the exclusion list but in no include list).
- Document the `t:cmdLine` reasoning (start-of-value rules get it with an adapted suffix, prefixed rules do not) in the conf header so it is not re-litigated.
- Leave the PL3-only families (globbing, quote splitting, history, mail CRLF, bare words) where they are. Each is there because of a documented false positive, and nothing in the data argues for moving them.

### Caveats on the data

Per-word attributions for 932236 come from a 100K English sample re-matched in Python, and two attributed tokens (`get`, `post`) are in no word list, so those buckets are approximate; the rule-level counts come from the full 1M runs. The exclusion-list probe used `word x` and `;word x` only; a different argument may land in a different rule. The issue-tracker themes were inferred from the last two comments of each issue. The replay of the PL2/PL3 payloads counts PL1 hits from any rule family.

## Outcome we want

* a shared answer on whether the Unix word rules are restructured (argument shape and context) or only tuned in place, recorded before any large regex change is written
* a short triage of the open PRs below: merge, rework or close, in an order that avoids conflicting edits to the same `.ra` files
* a decision on the control-structure and `$0 -c` reports (#4789, #4790): a bounded rule, a documented non-goal, or a PL3-only detection
* a plan for the missing measurement (non-prose false-positive corpora) so structural changes can be judged
* the phase 0 PRs reviewed and merged, each with its before/after quantitative delta

## Issues and PRs

States as of 2026-11-09.

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [#4789](https://github.com/coreruleset/coreruleset/issues/4789) | Shell control structures might help evading RCE rules | Open | HackingRepo | `;while true; do ls; break; done` evades; maintainers say loop keywords alone are too common, a gated rule is possible |
| [#4790](https://github.com/coreruleset/coreruleset/issues/4790) | Command Injection Possible in some cases it depends from PL1 to PL3 | Open | HackingRepo | `;$0 -c whoami` not detected; reproducibility depends on the shell, thread disputes the severity |
| [#4732](https://github.com/coreruleset/coreruleset/issues/4732) | One SSTI payload left undetected from PL1 to PL3 | Open | HackingRepo | Velocity `#set($str=$class.inspect("java.lang.Boolean").type)`; only a source link was added, no triage yet |
| [#4356](https://github.com/coreruleset/coreruleset/issues/4356) | Natural language FPs with rule 932250 PL1 | Closed | RedXanadu | quantitative-testing FP report; closed 2026-10-07 when #4837 merged |
| [#4354](https://github.com/coreruleset/coreruleset/issues/4354) | Quantitative testing: Round 2 of testing and squashing natural language false positives | Open | RedXanadu | umbrella issue that #4356 belongs to |
| [#4568](https://github.com/coreruleset/coreruleset/issues/4568) | Command Injection evaison pl3 | Closed | HackingRepo | earlier `$a`-style obfuscation report cited by the proposal |
| [#4837](https://github.com/coreruleset/coreruleset/pull/4837) | fix(unix): match prefix options explicitly instead of `.*` | Merged | fzipi | the five wrapper prefixes take an explicit option loop instead of `.*` (12 rules regenerated) |
| [#4757](https://github.com/coreruleset/coreruleset/pull/4757) | fix(932120): enforce boundary to reduce substring false positives | Merged | EsadCetiner | moved 932120 from `@pm` to `@rx` with a boundary and a `.ra` source; closes #3384 |
| [#4788](https://github.com/coreruleset/coreruleset/issues/4788) | False Positive at PL1 with the word "builtin" | Open | HackingRepo | `builtin-dark-template` in a request value triggers an RCE rule at PL1 |
| [#4791](https://github.com/coreruleset/coreruleset/pull/4791) | fix(unix): substring false positives with `builtin` command | Open | EsadCetiner | fix for #4788; quantitative run reported no new false positives |
| [#4737](https://github.com/coreruleset/coreruleset/pull/4737) | feat(unix): update command list for no argument commands | Open | EsadCetiner | adds about 40 commands to the no-argument list (932340) and 10 to `unix-shell.data` |
| [#4657](https://github.com/coreruleset/coreruleset/pull/4657) | feat: update unix shell builtins | Open (draft) | Xhoenix | updates shell builtins and rule 932161; review asked for PL1 English-word exclusions |
| [#4811](https://github.com/coreruleset/coreruleset/pull/4811) | feat: update `unix-shell-4andup.ra` | Open (draft) | Xhoenix | adds `hollywood` and `xcowsay`; reviewer asks whether they are an attack risk at all, quantitative run flagged new FPs |
| [#4759](https://github.com/coreruleset/coreruleset/pull/4759) | fix(932238): substring false positive with `dnf` and `who` | Open | EsadCetiner | adds `@` to `dnf` and `who`; also adds backtick-as-argument detection to other rules |
| [#4880](https://github.com/coreruleset/coreruleset/pull/4880) | fix(932239): duplicate of rule 932236 | Open | touchweb-vincent | treats 932239 as a duplicate of 932236; overlaps with #4945 |
| [#4914](https://github.com/coreruleset/coreruleset/pull/4914) | fix(932237,932239): exclude common words matching command names in headers/filenames | Open | kosoyyagent | word exclusions in the header rules; overlaps with #4945 and the phase 2 design |
| [#4923](https://github.com/coreruleset/coreruleset/pull/4923) | fix(932125,932235): exclude 'mount' at PL1 for '& Mount <name>' false positives | Open | kosoyyagent | another word-list exclusion at PL1 |
| [#4924](https://github.com/coreruleset/coreruleset/pull/4924) | fix(932239): add t:urlDecodeUni for URL-encoded Referer/User-Agent payloads | Open | kosoyyagent | changes 932239's transformations; overlaps with #4945 |
| [#4944](https://github.com/coreruleset/coreruleset/pull/4944)–[#4951](https://github.com/coreruleset/coreruleset/pull/4951) | phase 0 (see the table above) | Open | fzipi | the mechanical fixes from the proposal |

Four open PRs touch 932239 (#4880, #4914, #4924, #4945), and two more add word-list exclusions (#4914, #4923), so they should be triaged in one pass.

## Decisions needed (and likely contentious)

* **Keep rule IDs but change their semantics.** Recommended, because user exclusions keep working, but a rule ID that means something different complicates changelogs and LTS backports. The alternative is to renumber and deprecate.
* **Argument shape instead of word lists.** The central bet: "does the first argument look like a shell argument" sets the paranoia level, replacing the auto-generated PL1 exclusion list as rule input. This is the kind of change that sank #3532 (unified prefixes, 4 to 47 false positives in 932235), so it needs the phase 1 corpora first.
* **Fund phase 1 before phase 2.** Without non-prose corpora in CI, phase 2 is #3532 again.
* **`REQUEST_FILENAME` policy.** Prefixed rules keep it and start-of-value rules drop it (as #4842 did for 932260), which pulls against GHSA-575j.
* **932240 stays.** It is the only rule below PL3 that sees `w'g'et`, `wg$uet` and `cu$url`. It stays until the 4andup rules have `t:cmdLine` (quotes and backslashes) and a decision is made on `$` evasion for long words. Its own false positives (currency `C$140`, contractions) are phase 0 material with no PR yet: require a non-digit after the `$`, and two quotes inside the word rather than one.
* **Control-flow detection.** Matching `for/while ... do` risks turning into a shell parser, and `do`/`then` are ordinary English words; the thread on #4789 already says "never `.*`". Whether to add a rule at all, and at which PL, is open.
* **Word-list growth.** Adding more commands (#4737, #4657, #4811) widens the false-positive surface of the rules we want to restructure, and the exclusion PRs (#4914, #4923) narrow it one word at a time. Whether to freeze both until the design is settled is a real question.
* **What counts as a gap.** Several reports (including #4789's payload) evade because a word is deliberately excluded at PL1, not because of missing syntax. Deciding which of those are accepted tradeoffs needs the existing-coverage check before any new pattern is added.

## Notes from the retreat
