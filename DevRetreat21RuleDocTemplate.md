## Planning how to document CRS rules in the future

Date: 2021-10-26 <br/>
Participants: 10 Dev Retreat participants

This was a detailed 90 minute discussion covering two topics:

- How rules should be documented in the future
- The technical implementation of rule documentation

### How Rules Should be Documented

|    | Key |
| -- | -- |
| 🟧 | Will need to be added by hand |
| 🟦 | Will need to be added semi-by hand |

- Rule
  - 🟧 Title
  - 🟧 Description
    - Formal rule description (character or word limited)
    - Extended remarks (no length limit)
    - Operator, pattern, and rule chains: just include a copy of the actual rule?
    - Exploit (??)
  - Per version
  - 🟧 References
    - General
    - CVE (?)
  - 🟦 Rule type
    - Blocking
    - Detection
    - Admin/scaffold rule
    - Counting (??)
  - 🟧 Instructions to build the rule plus source files
  - Link to rule tests
  - 🟦 Example payloads
    - Positive example
    - Negative example (optional)
  - Characteristics
    - Rule ID
    - Paranoia level
    - Severity (critical, warning, etc.)
    - Rule group and rule file
    - Tags
      - CAPEC
    - 🟦 Rule siblings/family
    - Targets
    - Phase

### Technical Implementation

- Repository: The rule documentation will live in the same repository as the rules, but as separate files, e.g. `/docs/rules/{v3.3.2,dev,latest}/912345.html`.
- Format: YAML will be used for rule documentation files.
- There should be an option to enrich the rule files with the associated rule comments, for users who want/need rule documentation to exist in the same files as the rules (as is currently the case). It should be possible to add this functionality to the `rulectl` script.
- Information should be automatically extracted from the rules, where possible.
- The website should show rule documentation on a per-version/release basis, e.g. `v3.2.1`, `latest`, `v3.4/dev`.
- It should be possible to download a PDF/HTML copy of the rule documentation for offline viewing (e.g. when deploying CRS on a secure/dark site.)