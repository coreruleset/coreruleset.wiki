# New CRSLang design decisions

This is a list of requirements we want to get into the new CRSLang language. The list is in no particular order.

## Features

- YAML Based
- Bi-directional
- Portable

## Questions

### Deployment

- Do we want one rule per file? This way we can also have the tests in the same file.
- Do we want to have files grouped? How? Per directory, mimicking the file like now? E.g. `xss`, `sqli`, etc.

**Deployment Decisions**

- One single file per rule.
- We group by purpose (SQLi, PHP, XSS, etc.)
- "group" attribute in yaml
  - "description.yaml" file with common documentation
  - ".ra" file in the same directory as the rule, except common inclusion/exclusions
- ".data" files will be stored top-level, in a "/data" directory

```
/<prefix>/<group>/<sub-group>/<rule>/rule.yaml
                                 .../tests.yaml
                                 .../*.ra
                                 .../*.chain1.ra
      .../dos-plugin/...
      .../e-mail/roundcube-exclusions/...
/data/<datafile1.data>
...
```

### Structure

- Do we want more levels/keys in yaml? How?

### Language
- Do we make logical expressions explicit or implicit? E.g. we use `and` by default as the original Seclang?


### TBF