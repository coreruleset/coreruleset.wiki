| **Dev**                        | **Issues and PRs assigned** |
| ------------------------------ | ------------- |
| Andrea Menin / theMiddleBlue   | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3AtheMiddleBlue) |
| Andrew Howe / RedXanadu        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3ARedXanadu) |
| Chaim Sanders / csanders-git   | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Acsanders-git) |
| Christian Folini / dune73      | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Adune73) |
| Christoph Hansen / emphazer    | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Aemphazer) |
| Ervin Hegedüs / airween        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Aairween) |
| Federico Schwindt / fgsch      | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Afgsch) |
| Felipe Zipitria / fzipi        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Afzipi) |
| Franziska Bühler / franbuehler | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Afranbuehler) |
| Jitendra Patro / Xhoenix       | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3AXhoenix) |
| Jozef Sudolsky / azurit        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Aazurit) |
| Karel Knibbe / karelorigin     | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Akarelorigin) |
| Manuel Spartan / spartantri    | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Aspartantri) |
| Matteo Pace / M4tteoP          | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3AM4tteoP) 
| Max Leske / theseion           | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Atheseion) |
| Paul Beckett / 53cur3M3        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3A53cur3M3) |
| Simon Studer / studersi        | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Astudersi) |
| Walter Hop / lifeforms         | [assigned](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Alifeforms) |

## Other useful links

* [Merged PRs, ordered by "recently updated" desc](https://github.com/coreruleset/coreruleset/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc)
* [Label "Meeting Agenda"](https://github.com/coreruleset/coreruleset/labels/Meeting%20Agenda)

## Using github cli (gh)

Github's own [cli tool](https://cli.github.com/) is useful to get information we use in our meeting agendas. Help on search syntax for issues and PRs can be found [here](https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests)

Examples:
- getting all merged PRs since last meeting sorted by date:
```
gh pr list --repo coreruleset/coreruleset --search "is:pr is:merged sort:updated-desc closed:>=2021-12-01" --json number --template '{{range .}}{{printf "* #%v\n" .number}}{{end}}We merged {{ len . }} PRs'
```
- getting all PRs not in _draft_ and without label "needs action" or "work in progress":
```
gh pr list --repo coreruleset/coreruleset --search "is:pr is:open draft:false -label:\"needs action\",\"work in progress\" sort:updated-desc" --json number --template '{{range .}}{{printf "* #%v\n" .number}}{{end}}'
```
- getting all PRs in _draft_:
```
gh pr list --repo coreruleset/coreruleset --search "is:pr is:open draft:true sort:updated-desc" --json number --template '{{range .}}{{printf "* #%v\n" .number}}{{end}}'
```
- getting all PRs with label "needs action" or "work in progress" ordered by number of interactions (comments, reactions):
```
gh pr list --repo coreruleset/coreruleset --search "is:pr is:open label:\"needs action\",\"work in progress\" sort:interactions-desc" --json number --template '{{range .}}{{printf "* #%v\n" .number}}{{end}}'
```