## Changing the PL meaning

- We have two axes for making this decision
- The original PL settings were based originally on the traffic received for a limited amount of time, in a particular deployment.
- There was also a Language axis for the decision, e.g. Swiss German vs English, and the configuration could affect what was considered as a problematic rule.
- This in turn was picked up for CRS v3 and adapted with the same relative settings. It was the result of the particular experience that made the setup.
- This decision was made based on the traffic classification, and the particular attacks.
- Sometimes rules will not be balanced, depending on the attack type. E.g. we have many rules for SQLi, but only one for LDAP attacks.

### Output

- We should start by generating a table of the 3 groups of rules: RCE, SQLi, XSS. This will have the number of rules and the PL they are classified at.
- Now that we have quantitative testing, we could start to send real attacks classified by category and see how they start to match with the rules we have.
- This gives us insights on which rules will be matching.
- Problem: if the traffic is not representative, we would not have balanced matches. E.g we get only attacks for Wordpress, they would match a limited amount of rules instead.

Looks like a nice project for CRS! 🎉 