# JSON argument name handling

When the request body is JSON, the engines flatten it into one `ARGS` member per leaf and build the member name from the key path. The name an `ARGS_NAMES` rule sees therefore depends on the engine, and CRS rules written against names (data-file rules, start-anchored regexes) behave differently or produce false positives. The project is to agree on one approach across ModSecurity v2, libmodsecurity3 and Coraza, and to find every other rule with the same problem. It is timely because the open report [#4810](https://github.com/coreruleset/coreruleset/issues/4810) has only a stopgap fix.

[#4810](https://github.com/coreruleset/coreruleset/issues/4810) reported 930120 firing on `{"profiledata.1786050841138-4":"test"}` because `json.profiledata...` contains the `lfi-os-files.data` entry `.profile`. A second comment on the issue shows the same for `{"forward":"test"}` (`json.forward` contains `.forward`), so any key that begins with a dot-prefixed entry is affected. The fix, [#4812](https://github.com/coreruleset/coreruleset/pull/4812) (merged 2026-10-02), is a single exclusion in `REQUEST-999-COMMON-EXCEPTIONS-AFTER.conf` that removes `ARGS_NAMES` names matching `^json\.profile[.\w\-]*$` from 930120. Its author called it a quick, short-term fix. On the PR, airween described a real case (an e-mail `some.botond@domain.com` hitting `.boto`) and called it "an endless fight with this rule", azurit reported the same class on 930130 with a file name containing `.Pass`, and EsadCetiner said a bigger fix for these rules would follow. Note that 930130 targets `REQUEST_FILENAME` only, so the file-name report is the same data-file substring problem but not a JSON-name problem.

The prefix is not the whole story. airween pointed out on #4810 that ModSecurity v2 also concatenates the key path with dots, without a `json.` prefix, so `{"data":{"profiledata.1786050841138-4":"test"}}` becomes `data.profiledata...` and produces the same false positive. The SecLang spec ADR 0020, "JSON argument names are unspecified" ([text](https://fzipi.github.io/seclang-spec/adr/0020-json-argument-names/), status proposed, dated 2026-10-07), describes three different schemes: v2 joins the key path with `.` and adds no prefix for top-level keys; libmodsecurity3 starts with `.` for the unnamed root (`.b.c`); Coraza 3.8.1 prefixes everything with `json.` and numbers array elements from 0, plus an extra member per array holding its length. That differs from the `json.` shown in the #4810 log from libmodsecurity, which is a discrepancy to settle (version or build?) before relying on it. This page's project and the ADR review ([SecLang spec ADR review](Dev-Retreat-2026-SecLang-Spec-ADR-Review)) overlap: the answer for CRS depends on whether the spec ends up pinning one naming scheme.

Start-anchored rules have the opposite failure, and are already partly fixed. The analysis in `4RI-250413-json-args-names-divergence.md` found that on libmodsecurity3 a `^` anchor no longer matches the start of the key. Its table is reproduced below. The CRS fix ([#4672](https://github.com/coreruleset/coreruleset/pull/4672), "fix: 4RI-250413") and later [#4703](https://github.com/coreruleset/coreruleset/pull/4703) (932171) added an optional `(?:json\.)?` after the anchor. Reading `origin/main`, 934170, 942361, 943110, 943120 and 932171 now carry it, as do 932236/932238/932250/932260/932350 as `^(?:json\.|\x5c)?`. That prefix only covers the Coraza form: the leading-dot form in the ADR and a nested path such as `data.` are not handled, which is unverified against the engines.

## Outcome we want

* one agreed approach for CRS (normalise names in a rule, strip a prefix in a transformation or engine, or per-rule optional prefixes), recorded in the spec ADR and in the rule-writing guide
* a decision on data-file rules: exclusions per key (the #4812 style), or matching so that `.`-prefixed entries are not satisfied by the path separator
* the inventory below classified per rule as affected, unaffected or already handled, with a test per engine for each affected rule
* a statement of what CRS does about Coraza, which could not be confirmed from its issue tracker (see below)

## Rules targeting ARGS_NAMES with a data file or a start anchor

Inventory taken from `rules/*.conf` on `origin/main`, filtered to `SecRule` lines whose target list contains `ARGS_NAMES`. Whether each rule is actually affected is not determined here. The data-file rules match substrings anywhere in the name; of the 1095 `lfi-os-files.data` entries, 256 start with `.`, and none of the other data files below have dot-prefixed entries.

| Rule | PL | Operator | Data file or anchor |
|-|-|-|-|
| 930120 | 1 | `@pmFromFile` | `lfi-os-files.data` (the reported case) |
| 932120 | 1 | `@pmFromFile` | `windows-powershell-commands.data` |
| 932160 | 1 | `@pmFromFile` | `unix-shell.data` |
| 933130 | 1 | `@pmFromFile` | `php-variables.data` |
| 933150 | 1 | `@pmFromFile` | `php-function-names-933150.data` |
| 934110 | 1 | `@pmFromFile` | `ssrf.data` |
| 934190 | 1 | `@pmFromFile` | `ssrf-no-scheme.data` |
| 944130 | 1 | `@pmFromFile` | `java-classes.data` |
| 921200 | 1 | `@rx` | `^[^!&\(\):<>\|~]*\)...` |
| 934170 | 1 | `@rx` | `^(?:json\.)?data:...` |
| 942540 | 1 | `@rx` | `^(?:[^']*'\|[^"]*"\|[^`]*`)...;` |
| 943110, 943120 | 1 | `@rx` | `^(?:json\.)?(?:j(?:sessionid...` |
| 932171 | 1 | `@rx` | `^(?:json\.)?\(\s*\)\s+\{` |
| 932250, 932260 | 1 | `@rx` | `(?i)(?:^(?:json\.\|\x5c)?\|...` |
| 932236 | 2 | `@rx` | same shape as 932250 |
| 942361 | 2 | `@rx` | `(?i:^(?:json\.)?[\W\d]+\s*?(?:alter\|union)\b)` |
| 932238, 932350 | 3 | `@rx` | same shape as 932250 |

The regex filter also matched rules where `^` is one branch of an alternation (920460, 932270, 942120), which are not start-anchored and are left out. 942522, listed in the earlier analysis, did not come up in this filter on `main`.

The affected-rules table from the earlier analysis (private tracker 4RI-250413, before the fixes above):

| Rule | PL | Type | Anchored pattern |
|-|-|-|-|
| 934170 | 1 | protocol attack | `^data:` |
| 942361 | 2 | SQLi | `^[\W\d]+` |
| 942522 | 2 | SQLi | `^.*?\x5c` |
| 943110 | 1 | session fixation | `^(?:j(?:se...` |
| 943120 | 1 | session fixation | `^(?:j(?:se...` |

The same analysis lists 18 further `ARGS_NAMES` rules without start anchors and treats them as unaffected by the anchor problem. That is the anchor problem only; the substring problem in #4810 applies to exactly those.

## Issues and pull requests

| # | Title | State | Author | What it is about |
|-|-|-|-|-|
| [#4810](https://github.com/coreruleset/coreruleset/issues/4810) | False Detections with RuleId 930120 | open | sakshiaggarwal0502 | 930120 fires on JSON keys containing dot-prefixed `lfi-os-files.data` entries; maintainers agree the stopgap is not enough |
| [#4812](https://github.com/coreruleset/coreruleset/pull/4812) | fix(libmodsecurity3/coraza): substring false positive with json key named profiledata | merged | EsadCetiner | exclusion for `json.profile*` names on 930120; thread widens to `.boto`, `.Pass` |
| [#4672](https://github.com/coreruleset/coreruleset/pull/4672) | fix: 4RI-250413 | merged | EsadCetiner | optional `json.` prefix on start-anchored `ARGS_NAMES` rules |
| [#4703](https://github.com/coreruleset/coreruleset/pull/4703) | fix: allow optional json. prefix in rule 932171 ARGS_NAMES pattern | merged | fzipi | same fix for the one RCE rule that was missed |
| [#4679](https://github.com/coreruleset/coreruleset/issues/4679) | feat(930120): evaluate restoring broader node_modules/ coverage in lfi-os-files.data | closed | fzipi | related only by the data file; unrelated to JSON names |

## Likely contentious

* **Where the fix belongs.** Engines could stop prefixing, a transformation could strip the prefix, or every rule carries an optional `(?:json\.)?`; the last is what CRS does today and does not help data-file rules.
* **Exclusion versus structural fix for 930120.** The #4812 exclusion is per key name and cannot cover real-world keys; a structural fix changes what a data-file entry means and risks false negatives.
* **Dot-prefixed entries.** The `.` that makes an entry specific (`.boto` as a file) is the same character that joins JSON key paths and e-mail local parts; options include anchoring entries or splitting dot-prefixed ones into a regex rule.
* **Engine divergence in CRS tests.** Tests that depend on the name shape will pass on one engine and fail on another unless the spec fixes the scheme.

## Coraza

A search of `corazawaf/coraza` issues for the JSON prefix and `ARGS_NAMES` found no dedicated issue about the `json.` prefix. The source claim about the prefix comes from the ADR (Coraza 3.8.1, `internal/bodyprocessors/json.go`) and from EsadCetiner's comment on #4810; the issue titles that came up (such as #1685, REQUEST_BODY not populated by body processors, and #1491, `ARGS_NAMES_RAW`) are only tangentially related. Whether Coraza's naming is intended, or Coraza maintainers have a position, is unverified.

## Notes from the retreat
