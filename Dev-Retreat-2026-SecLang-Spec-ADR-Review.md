# SecLang spec ADR review with the Coraza and ModSecurity teams

Walk the 25 proposed SecLang Architecture Decision Records with both engine teams and record, per ADR, where Coraza and ModSecurity diverge from the specification and whether the spec or the engine should move.

ADR index: https://fzipi.github.io/seclang-spec/adr/

ADRs exist for four reasons: engines disagree and the spec has to pick (Divergence), behaviour is undocumented but agreed (Clarification), a legacy feature is retired (Deprecation), or an engine-specific feature is promoted into the spec (Extension). All 25 are in `proposed` status as of October 2026.

## Outcome we want

* Every ADR marked agree / disagree / needs rewording by each engine team.
* A gap list: spec says X, Coraza does Y, ModSecurity v2/v3 does Z, CRS depends on W, decision.
* ADRs with consensus move from `proposed` to `accepted`; the rest get a follow-up issue with an owner.

## ADR checklist

| # | ADR | Coraza | ModSecurity | Decision |
|-|-|-|-|-|
| 0001 | [Status labels and the meaning of Core](https://fzipi.github.io/seclang-spec/adr/0001-status-labels-and-core/) | | | |
| 0002 | [Directive, operator, action and transformation names match case-insensitively](https://fzipi.github.io/seclang-spec/adr/0002-case-insensitive-names/) | | | |
| 0003 | [Test formats: SecRules Test Set JSON for units, go-ftw-derived YAML for engine profiles](https://fzipi.github.io/seclang-spec/adr/0003-test-formats/) | | | |
| 0004 | [Canonical names and required aliases](https://fzipi.github.io/seclang-spec/adr/0004-canonical-names-and-aliases/) | | | |
| 0005 | [Unknown versus unsupported directives](https://fzipi.github.io/seclang-spec/adr/0005-unknown-and-unsupported-directives/) | | | |
| 0006 | [Core `ctl:` options](https://fzipi.github.io/seclang-spec/adr/0006-core-ctl-options/) | | | |
| 0007 | [Persistent collections are Extended](https://fzipi.github.io/seclang-spec/adr/0007-persistent-collections/) | | | |
| 0008 | [Collection keys match case-insensitively](https://fzipi.github.io/seclang-spec/adr/0008-collection-key-case/) | | | |
| 0009 | [Strict per-phase evaluation is normative; early evaluation must be invisible](https://fzipi.github.io/seclang-spec/adr/0009-phase-evaluation-model/) | | | |
| 0010 | [Engine-specific names are reserved](https://fzipi.github.io/seclang-spec/adr/0010-engine-specific-names-reserved/) | | | |
| 0011 | [ModSecurity v2 legacy features are Deprecated](https://fzipi.github.io/seclang-spec/adr/0011-v2-legacy-deprecated/) | | | |
| 0012 | [`uppercase` is promoted to Core](https://fzipi.github.io/seclang-spec/adr/0012-uppercase-transformation/) | | | |
| 0013 | [Comment lines ending in a backslash](https://fzipi.github.io/seclang-spec/adr/0013-comment-line-continuation/) | | | |
| 0014 | [`SecDefaultAction` constraints](https://fzipi.github.io/seclang-spec/adr/0014-secdefaultaction-constraints/) | | | |
| 0015 | [Every rule carries an id](https://fzipi.github.io/seclang-spec/adr/0015-mandatory-rule-id/) | | | |
| 0016 | [`skipAfter` scope ends with the phase](https://fzipi.github.io/seclang-spec/adr/0016-skipafter-scope/) | | | |
| 0017 | [The default phase is 2 and is never inherited](https://fzipi.github.io/seclang-spec/adr/0017-default-phase/) | | | |
| 0018 | [Core regular-expression syntax is the RE2-compatible subset](https://fzipi.github.io/seclang-spec/adr/0018-regex-dialect/) | | | |
| 0019 | [`DURATION` is Extended with unspecified units](https://fzipi.github.io/seclang-spec/adr/0019-duration-units/) | | | |
| 0020 | [JSON argument names are unspecified](https://fzipi.github.io/seclang-spec/adr/0020-json-argument-names/) | | | |
| 0021 | [The portable logging contract is rule ids and messages](https://fzipi.github.io/seclang-spec/adr/0021-logging-contract/) | | | |
| 0022 | [`REQUEST_BODY` without a body processor](https://fzipi.github.io/seclang-spec/adr/0022-request-body-without-processor/) | | | |
| 0023 | [Reference adapters live in this repository](https://fzipi.github.io/seclang-spec/adr/0023-reference-adapters/) | | | |
| 0024 | [Unparsable `@ipMatch` entries are configuration errors](https://fzipi.github.io/seclang-spec/adr/0024-ipmatch-invalid-entries/) | | | |
| 0025 | [`SecRequestBodyInMemoryLimit` is Extended, not Core](https://fzipi.github.io/seclang-spec/adr/0025-secrequestbodyinmemorylimit-extended/) | | | |

## Likely contentious

* **0009 phase evaluation.** Both Coraza and libmodsecurity3 evaluate some things early; "must be invisible" needs concrete test cases to be checkable.
* **0018 RE2-compatible regex subset.** ModSecurity is PCRE2. CRS already enforces this for its own rules, but it constrains what a Core rule may contain.
* **0020 JSON argument names.** Directly tied to the JSON argument name handling project (#4810, #4812): the spec currently leaves it unspecified, and CRS needs one agreed behaviour.
* **0011 v2 legacy deprecated.** ModSecurity v2 is still the most deployed engine for CRS; needs a migration story, not just a label.
* **0007 / 0025 Extended vs Core.** Decides what a minimal conforming engine must ship.

## Notes from the retreat

