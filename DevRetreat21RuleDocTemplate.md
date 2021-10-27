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