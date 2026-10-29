# Engine error checks and a CRS-owned engine configuration

CRS has no engine configuration of its own. It relies on the file the engine ships, `modsecurity.conf-recommended` (ModSecurity v2 and libmodsecurity3) or `coraza.conf-recommended`, and `crs-setup.conf.example` tells users to load it first: engine config, then `crs-setup.conf`, then `rules/*.conf`. Most of what that file does is fine at that position, because it configures the engine or checks flags the body processors set before phase 2 starts (`REQBODY_ERROR`, `MULTIPART_STRICT_ERROR`). Rule 200005 is the exception. It checks `TX:/^MSC_/`, which the engine sets *while rules run*, when a regular expression exceeds `SecPcreMatchLimit`/`SecPcreMatchLimitRecursion` (`TX:MSC_PCRE_LIMITS_EXCEEDED`) or fails to compile or execute (`TX:MSC_PCRE_ERROR`). Because it is loaded before CRS, it is the first rule of phase 2: it sees errors from phase 1 rules, but never from a CRS phase 2 rule, and nothing checks phases 3 and 4 at all. The project is to give CRS its own place for these checks, after its own rules, and to decide whether CRS should own the rest of the engine baseline too.

| Where the regex error happens | Seen by 200005 (`phase:2`, loaded before CRS)? |
|-|-|
| CRS phase 1 rule (for example 920100, the case in [#3640](https://github.com/coreruleset/coreruleset/issues/3640)) | yes |
| CRS phase 2 rule (most `ARGS`/body rules in 93x and 94x) | no, 200005 has already run |
| CRS phase 3/4 rule (`RESPONSE-95x`) | no, there is no check in those phases |

This was raised at the 2021 retreat ([Recommended Rules Discussion](DevRetreat21ModSecRecommendedRules): "In most installations, rule runs too early and never triggers if the recommended rules come before the CRS include directives") and turned into [#2390](https://github.com/coreruleset/coreruleset/issues/2390). The plan then was to leave 200005 in place and add a second check in the 949 file as a scoring rule (949040 was suggested), right before 949110. It was dropped from v4 for lack of capacity and the issue was moved to ModSecurity, where it continues as [owasp-modsecurity/ModSecurity#3415](https://github.com/owasp-modsecurity/ModSecurity/issues/3415) (studersi, open, `needs decision`). On #3415 airween doubted that users would change their `modsecurity.conf`, studersi proposed moving the recommended rules into CRS entirely, and fzipi (2026-10-12) summed up the options as a second copy placed after CRS or moving the rules into CRS, and noted it needs configuration and documentation, not an engine change. (That comment says 200005 runs in phase 1; the recommended files say `phase:2`. The conclusion is the same.)

## Why now

Until October 2026 a regex error in a negated `!@rx` rule became a match on both ModSecurity engines, so many affected rules fired anyway: fail-closed by accident, and a source of false positives. Three recently merged changes alter this:

* [owasp-modsecurity/ModSecurity#3700](https://github.com/owasp-modsecurity/ModSecurity/pull/3700) (libmodsecurity3, merged 2026-10-26): `!@rx` and `!@rxGlobal` no longer match on a regex error.
* [owasp-modsecurity/ModSecurity#3709](https://github.com/owasp-modsecurity/ModSecurity/pull/3709) (ModSecurity v2, merged 2026-10-26): the same for v2; a regex error sets `TX:MSC_PCRE_ERROR`, and `MSC_PCRE_ERROR` is listed in the comment above 200005.
* [owasp-modsecurity/ModSecurity#3711](https://github.com/owasp-modsecurity/ModSecurity/pull/3711) (libmodsecurity3, merged 2026-10-27): libmodsecurity3 also sets `TX:MSC_PCRE_ERROR`, so 200005 covers both engines without a configuration change.

All three rely on 200005 to fail closed: "the failure is made visible through `TX:MSC_PCRE_ERROR`, which the recommended `TX:/^MSC_/` rule already blocks on" (#3709). That holds for phase 1 only. For a CRS phase 2 rule, a request that pushes the regex past the match limit (which a client can do at will, and more easily with the recommended `SecPcreMatchLimit 1000`) now passes that rule, and no rule acts on the flag. The fixes are right, but they turn the timing problem from a known gap into the main way a regex failure goes unnoticed.

## Other parts of the recommended files CRS depends on

The 2021 discussion and #2390 listed more problems in the recommended rules. They are not timing problems, but they belong to the same question of who owns the engine baseline:

* **JSON content types (200001, 200006).** CRS already took this over: 901370 in `REQUEST-901-INITIALIZATION.conf` enables the JSON processor for any `application/*+json` type and says it "mirrors the sample rule 200006 in modsecurity.conf-recommended". This is a precedent for CRS carrying its own version of a recommended rule.
* **Multipart strict errors (200003).** `MULTIPART_INVALID_QUOTING` fires on file names with single quotes (French, Italian), which also sets the umbrella `MULTIPART_STRICT_ERROR`. The 2021 idea was to check the individual flags separately so the false-positive-prone one can be excluded on its own.
* **Unmatched boundary (200004).** `MULTIPART_UNMATCHED_BOUNDARY` fires on any part line starting with `--`, for example a PEM certificate upload. The 2021 plan was to remove it.
* **The IDs do not mean the same on every engine.** In `coraza.conf-recommended`, 200004 and 200005 check `ARGUMENTS_LIMIT_REACHED` (phase 1 and 2), not the multipart boundary and `TX:/^MSC_/`, and Coraza has no `MSC_` check. Advice like `SecRuleRemoveById 200004` therefore does different things depending on the engine.
* **CRS already maintains an engine config, in the container images.** [modsecurity-crs-docker](https://github.com/coreruleset/modsecurity-crs-docker) ships its own `src/etc/modsecurity.d/modsecurity.conf` with a copy of 200005 (`phase:2`), loaded before the rules, so the images have the same gap.

## Options

1. **A check inside CRS, after the detection rules** (the 2021 plan). New rules in `REQUEST-949-BLOCKING-EVALUATION.conf` (phase 1 and phase 2) and `RESPONSE-959-BLOCKING-EVALUATION.conf` (phases 3 and 4), placed before the per-PL scores are summed up (949052 and following, 959052 and following), so a score they add is counted in the same phase. The 949040 suggested in 2021 still fits that slot. No user action is needed. On Coraza the rules never match, which is harmless. 200005 keeps working for phase 1, so a phase 1 error is reported twice.
2. **CRS ships its own engine configuration**, as one file or as a "before" and an "after" part, replacing the recommended files for CRS users. This gives CRS control over 200003/200004 and the JSON processors too, but every user has to change their include order, which is the step airween doubted on #3415.
3. **The engines split the recommended file** into a part loaded before any rule set and a part loaded after it. This fixes non-CRS rule sets as well, but needs the same user action as option 2, in three projects.
4. **An engine directive** that acts on an internal error as soon as it happens, instead of a rule checking a flag later. This is an engine change in v2 and libmodsecurity3, and does not apply to Coraza.

Options 1 and 2 can be combined: the check in 949/959 for everyone, and an optional CRS engine config for users who want the rest.

## Outcome we want

* a decision on where the `TX:MSC_*` check lives, with the rule IDs and phases fixed, and a PR for CRS (and for modsecurity-crs-docker if its copy changes)
* a decision on what the check does: add to the inbound/outbound anomaly score, or deny directly like 200005, and how it behaves in DetectionOnly and with early blocking
* go-ftw tests that trigger a match-limit error in phase 1, phase 2 and the response phases, run on ModSecurity v2 and libmodsecurity3 and marked as not applicable on Coraza
* a decision on 200003/200004: CRS replacements, exclusions documented in `crs-setup.conf.example`, or left to the engines
* agreed wording for the comments in `modsecurity.conf-recommended` (both branches) and `crs-setup.conf.example` that explains which check covers which phase, and an answer on #3415 so the ModSecurity issue can be closed or narrowed

## Issues and pull requests

| # | Title | State | Author | What it is about |
|-|-|-|-|-|
| [ModSecurity#3415](https://github.com/owasp-modsecurity/ModSecurity/issues/3415) | Recommended rule 200005 misses MSC_PCRE_LIMITS_EXCEEDED in phase 2 | open | studersi | the timing problem; options discussed: copy after CRS, or move the recommended rules into CRS |
| [#2390](https://github.com/coreruleset/coreruleset/issues/2390) | Proposal for ModSecurity recommended rules | closed | airween | 2021 plan: CRS-side replacements for 200001/200003/200004, a second MSC check in 949 |
| [ModSecurity#3700](https://github.com/owasp-modsecurity/ModSecurity/pull/3700) | fix: do not let !@rx and !@rxGlobal match on a regex error | merged | fzipi | libmodsecurity3: a regex error no longer makes a negated rule match |
| [ModSecurity#3709](https://github.com/owasp-modsecurity/ModSecurity/pull/3709) | fix: negated @rx must not match when the regex fails | merged | airween | the same for v2, plus `TX:MSC_PCRE_ERROR` |
| [ModSecurity#3711](https://github.com/owasp-modsecurity/ModSecurity/pull/3711) | fix: flag regex errors of @rx/@rxGlobal in TX:MSC_PCRE_ERROR | merged | airween | libmodsecurity3 sets `TX:MSC_PCRE_ERROR` too |
| [#3640](https://github.com/coreruleset/coreruleset/issues/3640) | Rule 920100 Fails Due to PCRE Limits Error | closed | ssigwart | phase 1 match-limit error caught by 200005; shows the old `!@rx` behaviour |

## Likely contentious

* **Scoring or blocking.** A score keeps CRS's single decision point and respects DetectionOnly and thresholds, but a critical score on a regex error may be below the threshold with custom settings. A direct deny is what 200005 does today, but CRS rules do not normally deny outside 949/959.
* **Phase 4.** By the time a response-body rule fails, headers may already be sent. Logging and scoring are possible; blocking may not be.
* **Double reporting.** With 200005 still in the engine file, a phase 1 error triggers both rules. Removing 200005 from the recommended file would leave non-CRS users without any check.
* **Match-limit false positives.** Failing closed on a CRS-triggered match limit blocks legitimate requests when a CRS regex is expensive (as #3640 shows for 920100). The check makes CRS responsible for its own regex cost; the answer may be raising the recommended limits, not removing the check.
* **How much of the engine baseline CRS should own.** Taking over 200003/200004 and the JSON processors means CRS maintains engine-specific configuration for three engines; leaving them means living with their false positives and with IDs that differ between engines.

## Notes from the retreat
