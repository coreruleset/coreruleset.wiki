# Roadmap 2026-2027

> **PROPOSAL (draft, not final).** Input for Discussion #4 (Thu 12 Nov, 16:00-19:00). Everything here is open until the room decides; decisions get recorded in the last section.

Date: 2026-11-12<br/>

Participants: FIXME

This was a 180 minute group discussion.

## Links

* [Roadmap 2024-2025](Dev-Retreat-Roadmap-2024‐2025)
* [Roadmap 2023](DevRetreat23DiscussionRoadmap)
* [Dev Retreat 2026 topics](Dev-Retreat-2026-Topics)

## State

* The 2023 decision to move away from hand-written SecLang is still the long-term direction, and this roadmap proposes tying it to v5. CRSLang has a full ADR set, but none is ratified yet and no rule ships from it.
* The monthly v4 release cadence holds (v4.30.0), with `lts/v4.25.x` as the current LTS. Security fixes now regularly land on LTS first, which makes backports the main source of release work.
* Rule quality work has shifted from single-issue fixes to family-wide passes: RCE (932 revamp, phase 0 PRs open), case-insensitive matching (#4943, crs-linter#168), PHP error leakage (#4952). The quantitative corpus is now a PR gate, but it only covers prose.
* Most of the team's capacity is volunteer time, and GOVERNANCE.md (draft v0.2) shows several roles held by a single person, security response and release management among them.
* AI-assisted work is now part of the workflow (AI-CONTRIBUTIONS.md, AGENTS.md #4956), and this retreat was run on that model.

## Proposed themes

Each theme has a goal for the end of 2027, a first milestone that fits before mid-2027, and the question the room needs to answer. Owners are left open on purpose: a theme without an owner at the end of the discussion is dropped or parked, not carried as "to be continued".

### 1. Rule quality by family

* **Goal 2027:** every attack family (930-944) has a written standard for its `t:` chain, targets and case handling, enforced by crs-linter where possible, and a false-positive baseline beyond news prose.
* **First milestone:** RCE revamp phases 0-1 merged; `(?i)` migration done with the `rx_lowercase` check enabled; SQLi PL1 policy written down.
* **Question:** do we accept that this work happens family by family over many releases, and which family comes after RCE?

### 2. v5 is the move to CRSLang

* **Proposal:** v5 is the release where CRSLang becomes the source of the rule set and SecLang becomes a generated output. The major version marks the change of source format, not a batch of rule changes.
* **Goal 2027:** the v4 rule set converts to CRSLang and compiles back to equivalent SecLang, checked in CI on every PR, so v5 can be cut as soon as the format is ratified and the tooling is ready.
* **First milestone:** ADR-0009 (language base) ratified, then the remaining phase 1 ADRs; the retreat's stress-test batch round-trips cleanly.
* **What this means for other breaking changes:** rule retirement (#3895), access control dimensions (#4615), engine error checks (949/959), HTTP/3 without a Host header and plugin API changes (#4286) do not wait for v5. They ship in v4 as opt-in settings where they change behavior. v5 may flip some of those defaults, but each flip is listed in the release notes and setting it back restores v4 behavior. That keeps the v5 diff about the format, so users can check that v5 behaves like the last v4.
* **The v5 promise is behavioral equivalence.** The generated SecLang does what the last v4 release did: same rule IDs, same detections and same anomaly scores on the regression suite and the quantitative corpus. It is not byte-identical, so the generator is free to normalize action order, formatting and comments. Rule exclusions written against v4 IDs and tags keep working.
* **Questions:** how long does v4 (and its LTS) keep receiving fixes once v5 is out? Do the per-engine outputs (ModSecurity v2/v3, Coraza) come with v5 or later?

### 3. CRSLang tooling and contributor workflow

* **Goal 2027:** contributors edit CRSLang, not SecLang: crs-toolchain, crs-linter, regex assembly and go-ftw tests work from the CRSLang source.
* **First milestone:** a decision on which tools read CRSLang directly and which keep reading the generated SecLang.
* **Question:** is the end of 2027 realistic for the conversion and tooling with current capacity, or is the goal for 2027 ratification plus tooling, with v5 in 2028?

### 4. Engine alignment

* **Goal 2027:** the SecLang spec ADRs accepted together with the Coraza and ModSecurity teams, and Coraza in CRS CI next to both ModSecurity engines.
* **First milestone:** the per-ADR gap list from Wednesday's session turned into issues with owners; JSON argument names (#4810) handled the same way on all three engines.
* **Question:** who from each engine team owns the spec follow-up, and do we gate CRS changes on Coraza CI results or only report them?

### 5. Releases, LTS and supply chain

* **Goal 2027:** cosign-signed releases with build attestations, and an LTS policy that states support length and how it is funded.
* **First milestone:** the cosign trial (decided Monday) running alongside GPG on one release; release key hardened; decision on the next LTS line.
* **Question:** does LTS continue past `lts/v4.25.x` without a sponsor covering it (open since the 2024 roadmap)?

### 6. People and sustainability

* **Goal 2027:** no critical role with a single person; security response and release management each have a trained second.
* **First milestone:** GOVERNANCE.md adopted with owners filled in (Discussion #3); Dev-on-Duty decision (Discussion #5).
* **Question:** which roles do we fund or pair first, and what do we stop doing if nobody takes a role?

### 7. Documentation and outreach

* **Goal 2027:** coreruleset.org documentation matches the current rules, and each release has notes users can act on.
* **First milestone:** outcomes of the website and documentation review merged or ticketed.
* **Question:** who owns public relations (blog, social) now that it is listed as `TBD`?

## Out of scope for this roadmap

Topics that came up but are proposed as plugins or later work: new attack classes (SAML, ESI, SOAP, XXE, WordPress) pending Friday's discussion; data type prediction until Coraza decides on coraza#1534.

## Decisions

FIXME (filled in during the discussion)

### Subprojects

Status of the 2024 list, to be confirmed:

- Rules
- LTS
- CRS Sandbox
- Plugins
- Documentation and Public Relations
- Project Administration and Sponsor
- Tools
- Testing incl. Seaweed
- Containers
- Rule Language (CRSLang)
- Dev on Duty
