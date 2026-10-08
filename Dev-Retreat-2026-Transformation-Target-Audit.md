# Transformation and target audit

A large share of open detection reports have the same shape: a rule does not decode something before matching, or does not look in a place where the payload can sit. This project is a systematic pass over the `t:` chain and the target list of every rule family, to replace the current habit of fixing one rule per PR and arguing the same trade-offs each time.

Several open items are the same question asked about different rules. Whether the header-only RCE rules should URL-decode `Referer` and `User-Agent` ([#3504](https://github.com/coreruleset/coreruleset/issues/3504), [#4655](https://github.com/coreruleset/coreruleset/pull/4655)) and whether `ARGS` rules should also run `urlDecodeUni` for IIS-style `%u` encoding ([#3919](https://github.com/coreruleset/coreruleset/issues/3919), [#4708](https://github.com/coreruleset/coreruleset/pull/4708)) both hinge on double decoding: the engine already URL-decodes `ARGS`, so adding `urlDecodeUni` decodes twice, which maintainers have flagged as a known source of bypasses. Target questions ([#4401](https://github.com/coreruleset/coreruleset/issues/4401), [#3558](https://github.com/coreruleset/coreruleset/issues/3558), [#4654](https://github.com/coreruleset/coreruleset/pull/4654)) share a second trade-off: every extra header or decoding step is paid on every request, and on engines other than ModSecurity v2 that cost is a recurring concern in the comments. Because `t:lowercase` is part of nearly every chain decision, read this page together with [Case-insensitive matching](Dev-Retreat-2026-Case-Insensitive-Matching).

## Outcome we want

* A documented decision per rule family on its standard `t:` chain and standard target set, with a written reason for each deviation.
* A decision on double decoding of `ARGS*` (accept, avoid, or match the `%u` form in the regex), recorded once instead of per PR.
* A decision on which headers are inspected, at which paranoia level, and for which attack classes (RCE in `User-Agent`, CRLF and base64 in `Authorization`, and so on).
* The open single-rule PRs closed, rebased onto the agreed convention, or merged with a link to the decision.

## Starting point (draft)

Two draft analyses by @fzipi exist (`optimal-transformation-chains.md` and `optimal-variable-sets.md`, not yet published). They are unreviewed by the team, and derived from the rule files rather than from attack testing, so treat them as a hypothesis to challenge. The transformation draft proposes a baseline of `t:none,t:urlDecodeUni` and one specialised chain per family: XSS `utf8toUnicode,urlDecodeUni,htmlEntityDecode,jsDecode,cssDecode,removeNulls`; SQLi only `urlDecodeUni` plus `replaceComments` or `removeWhitespace` for specific evasion classes; RCE `cmdLine` (with `normalizePath` or `escapeSeqDecode` variants); LFI `utf8toUnicode,urlDecodeUni,removeNulls,cmdLine` or `normalizePathWin`; Java `urlDecodeUni,jsDecode,htmlEntityDecode`; protocol rules mostly bare `t:none`. It argues for decoding from the outermost layer inward (URL, then HTML, then JS, then CSS) and lists missing transformations as bypass gaps (for example `utf8toUnicode` for overlong sequences, `escapeSeqDecode` for `$'\x63\x61\x74'`).

The variable draft names a standard set used by most application-layer rules, `REQUEST_COOKIES|REQUEST_COOKIES_NAMES|ARGS_NAMES|ARGS|XML:/*`, and describes per-family additions: `REQUEST_FILENAME` for XSS, PHP and generic (path-based injection), `REQUEST_HEADERS:User-Agent|Referer` as a PL2 addition for RCE, SQLi and XSS, `REQUEST_BODY`, `REQUEST_LINE` and `XML://` for Java, `FILES` and `REQUEST_URI_RAW` for LFI, and named single headers for protocol rules. Its rule of thumb is that header targets belong at PL2 and above because of false positives at PL1. Both drafts should be re-checked against the current rules before anyone relies on their counts.

## Current inventory of `t:` chains

Counted from `rules/*.conf` on `main` (2026-10-08) with a short awk pass: each rule (chained rules merged into one) with its `t:` actions in order, grouped by the first three digits of the rule ID. Only rules that carry at least one `t:` action are counted; `none,none` and similar repeats come from chained links each starting with `t:none`. The three most common chains per family are shown; the "distinct" column is the number of different chains.

| Family | Rules with `t:` | Distinct | Most common chains (count) |
|-|-|-|-|
| 920 protocol enforcement | 60 | 10 | `none` (26); `none,urlDecodeUni` (11); `none,none` (9) |
| 921 protocol attack | 14 | 6 | `none,lowercase` (5); `none` (3); `none,htmlEntityDecode,lowercase` (2) |
| 922 multipart | 7 | 2 | `none,lowercase` (5); `none` (2) |
| 930 LFI | 6 | 3 | `none,utf8toUnicode,urlDecodeUni,normalizePathWin` (4); `none` (1); `none,utf8toUnicode,urlDecodeUni,removeNulls,cmdLine` (1) |
| 931 RFI | 5 | 2 | `none,urlDecodeUni` (3); `none` (2) |
| 932 RCE | 48 | 12 | `none` (21); `none,cmdLine` (6); `none,escapeSeqDecode` (6) |
| 933 PHP | 21 | 9 | `none` (10); `none,lowercase,removeWhitespace` (2); `none,normalizePath,urlDecodeUni` (2) |
| 934 generic | 14 | 6 | `none` (6); `none,urlDecodeUni` (4); `none,urlDecodeUni,jsDecode` (1) |
| 941 XSS | 34 | 10 | `none,utf8toUnicode,urlDecodeUni,htmlEntityDecode,jsDecode,cssDecode,removeNulls` (20); `none` (3); `none,htmlEntityDecode,compressWhitespace` (2) |
| 942 SQLi | 60 | 9 | `none,urlDecodeUni` (45); `none,urlDecodeUni,replaceComments` (4); `none,urlDecodeUni,none` (3) |
| 943 session fixation | 3 | 2 | `none,lowercase` (2); `none,urlDecodeUni` (1) |
| 944 Java | 12 | 6 | `none,lowercase` (4); `none,urlDecodeUni,jsDecode,htmlEntityDecode` (3); `none` (2) |

Two observations from the inventory itself: 932 is the family where bare `t:none` dominates (21 of 48) even though it carries the `cmdLine` and `escapeSeqDecode` rules, which is consistent with the header-only rules in [#3504](https://github.com/coreruleset/coreruleset/issues/3504) not decoding; and 944 contains two rules whose chains do not start with `t:none` (`lowercase` alone, `urlDecodeUni` alone), which the audit should either justify or normalise. The 901, 905 and 949 to 980 control and response rules are omitted. The same pass has not been run for target lists yet; that is the first inventory task.

## Referenced issues and PRs

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [#3504](https://github.com/coreruleset/coreruleset/issues/3504) | 932239 may be missing `urlDecodeUni` | Open | theseion | Header RCE rules do not URL-decode `Referer`; 932161 and 932237 have the same gap, and the bypass risk of adding it was never settled. |
| [#3919](https://github.com/coreruleset/coreruleset/issues/3919) | Some rules are NOT doing IIS specific decoding of ARGS* data | Open | azurit | 921151, 932190 and 942460 (942441/942442 no longer exist) skip `urlDecodeUni` because the engine already decodes `ARGS`; undecided whether IIS `%u` coverage is wanted. |
| [#3834](https://github.com/coreruleset/coreruleset/issues/3834) | HtmlEncoded fullwidth attacks are not being detected | Open | xzhang-ipipeline | Fullwidth XSS sent as `&#65308;...` entities is not caught; maintainers questioned whether a real application decodes such input and no fix was agreed. |
| [#4401](https://github.com/coreruleset/coreruleset/issues/4401) | Expand rule targets to include REQUEST_HEADERS | Open | EsadCetiner | Proposal to widen targets beyond `User-Agent`/`Referer`; fzipi triaged the cited CVEs (Host-header cases are operational, Expect and CRLF already handled, Cache-Control split into #4444). |
| [#3558](https://github.com/coreruleset/coreruleset/issues/3558) | Detect RCE in User-Agent header (was 932200) | Open | fzipi | Header targets on RCE rules caused false positives; asks for a dedicated `User-Agent` rule. No comments. |
| [#4708](https://github.com/coreruleset/coreruleset/pull/4708) | fix: add t:urlDecodeUni to rules 921151 and 932190 (#3919) | Open | Manvikamboz | Adds `urlDecodeUni` to `ARGS` rules; azurit objected to double decoding and the author considered matching the `%u` form in the regex instead. |
| [#4655](https://github.com/coreruleset/coreruleset/pull/4655) | fix(rce): decode URL-encoded payloads in header RCE rules (#3504) | Open | potato-20 | Adds `urlDecodeUni` before `cmdLine` in 932131, 932161, 932237 and 932239; reviewers asked for a real-world case and a bypass analysis. |
| [#4654](https://github.com/coreruleset/coreruleset/pull/4654) | fix(921140): detect base64 encoded header injection payloads | Open | Prateeksaini12 | Adds `base64Decode` to 921140; comments report false positives (header names decoding to a CRLF-like value) and a cost concern, and it overlaps #4628. |
| [#4628](https://github.com/coreruleset/coreruleset/pull/4628) | feat: add base64 decode to `921140` and detect cpanel CVE-2026-41940 | Closed | EsadCetiner | Earlier attempt at the same 921140 change, found while reading #4654. |

## Likely contentious

* **Double decoding of `ARGS*`.** The engine decodes once; `urlDecodeUni` decodes again (and adds `%u`). azurit has called this security-relevant, and PL-gating was rejected in #4708 as the wrong use of paranoia levels. Matching `%u` in the regex is the alternative on the table.
* **Decoding header values.** Sceptics ask for a real-world encoded-header exploit before paying the cost (#3504); the base64 experiment in #4654 shows that decoding all headers can turn legitimate values into false positives.
* **Performance on every request.** Maintainers in #4401 and #4654 worry that inspecting or decoding every header is a DoS multiplier, especially on engines with costlier transformations. Narrow targets (`Authorization` only) versus generic `REQUEST_HEADERS` is open.
* **Whether the standard set should be uniform.** Conventions per family may be better than one chain for all; the drafts above lean toward per-family chains.
* **Fullwidth and HTML-encoded input (#3834).** Whether `htmlEntityDecode` before fullwidth normalisation is a realistic attack path was questioned and is not resolved.

## Notes from the retreat

