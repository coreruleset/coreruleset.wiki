The first massive word list update was done for release v4.0. The decision to update regularly word lists in _data_ files and rules was made because those are mostly used in PL1 rules, and therefore we were leaving unprotected a big chunk of our user base.

The steps for updating a list are these:

1. get an idea from where to take input, add it as comment to the file
2. manually update the file first
3. automate 2)
4. define a cadence for updating

As we will target faster releases after v4, the end goal is to automate as much as possible, so that our word lists don't go stale.

The original issue was https://github.com/coreruleset/coreruleset/issues/2621. When creating a new ticket epic for updating, use this template:

### Java-related updates

- Update `java-classes.data`

### Scanners

- Update `scanners-user-agents.data` used in 913100, 913110

### RCE Rules

- `rules/lfi-os-files.data`
- `rules/restricted-files.data`
- `rules/restricted-upload.data`

And helper script files:
- `util/fp-finder/english-extended.txt`

### Windows

- TBC

### PHP

- TBC

#### PHP functions rules

- TBC

### Others

- TBC

## Response Rules

### Java

- Update `java-code-leakages.data`
- Update `java-errors.data`

### SQL Errors

- Update file `sql-errors.data` and dependent rules 951100-951260

In summary, word lists consist of all `.data` files in the `rules/` directory, 932XXX and 951XXX files mentioned here.