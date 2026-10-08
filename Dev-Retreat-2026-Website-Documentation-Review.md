# Review coreruleset.org and its documentation

The public face of CRS is two Hugo sites kept in two repositories: [coreruleset/website](https://github.com/coreruleset/website) (coreruleset.org, blog, FAQ) and [coreruleset/documentation](https://github.com/coreruleset/documentation) (served under coreruleset.org/docs/). Both are alive, but the open queues show a lot of small, old, unmerged documentation work, and the docs were last mapped end to end in 2021. A weeklong pass lets us go through both sites page by page, merge or close what is stuck, and write down who owns what.

Both repos are actively pushed: the last commit on website is from 2026-10-04 (a blog wording fix for the 4.30.0 release post, #547) and the last commit on documentation from 2026-08-30 (#300, correcting CRS 3 variable names such as `tx.paranoia_level` to their CRS 4 equivalents). That second commit is a good example of the problem: CRS 3 content survived in the docs into the CRS 4 era and was only caught by a careful read. As of 2026-10-08 website has 3 open issues and 2 open PRs, documentation has 6 open issues and 5 open PRs; the table below lists all of them except the two Renovate dashboards and dependency PRs, which are noise for this purpose.

Prior efforts are worth reading before starting. The [2025 topics page](Dev-Retreat-2025-Topics) only mentions that the rule ID range docs are "outdated" and was moved to waf.owasp.org, so there was no documentation project last year. The older [DevRetreat21UpdateDocumentation](DevRetreat21UpdateDocumentation) page is the original plan: a single Markdown source, generated for the website, with a status key (missing, needs writing, needs checking, complete) per topic. Several items on it are still marked as not done, for example Docker, naked installation, basic and detailed operation, log consumption, monitoring dashboards and automated rule documentation. Whether they were written since is unknown and should be the first thing checked.

## Outcome we want

* A page-by-page review of coreruleset.org/docs/ (the eight sections: Getting Started, How CRS Works, About Rules, About Plugins, Advanced Topics, Development, Known Issues, Additional Resources) with each page marked current, stale or missing, using the same status key as the 2021 plan.
* The open documentation PRs and issues in the table below each get a decision: merge, rework, or close with a reason.
* A short list of content gaps carried over from the 2021 plan that are still missing, and an owner for each.
* A decision on the structural pain points in website issue #64 (cross-linking between repos, no aliases in docs, one theme per Hugo module), even if the decision is "live with it".
* Website front page and release news checked after every release, with the check made part of the release process.

Review checklist, starting with what was verified by fetching the live site on 2026-10-08.

* coreruleset.org shows CRS 4.30.0 as stable, 4.25.2 as LTS and 3.3.10 as end of life, with the latest release post dated 2026-10-02. That matches current releases.
* The front page also carries a migration reference dated 2026-03-30 and a sponsorship contact written as "sponsoring at coreruleset dot org"; confirm both are intended.
* The docs landing page uses "3.3.2" and "3.3" as its change-policy examples; move them to a CRS 4 example.

The rest is generic and has not been verified page by page.

* Check install and setup pages against the current `crs-setup.conf.example` and the rule IDs they name, as #300 did for paranoia and anomaly variables.
* Check every version number, download link and release artifact instruction against the latest release.
* Check engine pages (ModSecurity v2/v3, Coraza, Nginx, Apache) for current names and links, and plugin pages against the current plugin mechanism.
* Run all external links through a link checker.
* Label CRS 3 only content as legacy or remove it.

## Open items

| # | Title | State | Author | What it is about (one line) |
|-|-|-|-|-|
| [website#64](https://github.com/coreruleset/website/issues/64) | Documenting issues with website and documentation repos | open | fzipi | Checklist of problems from the split into two repos (cross links, no mounts, no aliases); the submodule deploy item is ticked off. |
| [website#113](https://github.com/coreruleset/website/issues/113) | Problems reported when using NGINX by Ondrej PPA | open | franbuehler | Report of trouble with a third-party Nginx PPA; discussion stalled with no recent case and a maintainer asking whether to reproduce. |
| [website#543](https://github.com/coreruleset/website/pull/543) | docs: add blog post on how to mirror traffic before migrating CRS 3 to CRS 4 | open PR | fzipi | Companion blog post to the 3 to 4 migration series using an nginx `mirror` setup. |
| [documentation#301](https://github.com/coreruleset/documentation/issues/301) | document rule-range support across engines | open | fzipi | Engines differ in how they handle rule ranges in exclusions. |
| [documentation#302](https://github.com/coreruleset/documentation/pull/302) | docs: document engine-specific rule-range behavior for ById exclusions | open PR | copilot-swe-agent | PR for #301, opened by the Copilot agent; needs human review. |
| [documentation#299](https://github.com/coreruleset/documentation/pull/299) | fix: change contact address for rule ID reservation | open PR | airween | The previous e-mail address is not reachable any more. |
| [documentation#247](https://github.com/coreruleset/documentation/pull/247) | docs: add warnings and a use case on false positive management | open PR | touchweb-vincent | Adds warnings that some example exclusions are unsafe globally; review state is changes requested. |
| [documentation#222](https://github.com/coreruleset/documentation/pull/222) | docs(known-issues): document early blocking | open PR | fzipi | Documents early blocking problems as known issues; closes #221. |
| [documentation#221](https://github.com/coreruleset/documentation/issues/221) | Add documentation for the --enable-request-early compilation flag | open | franbuehler | Flag is off by default and can cause problems; decided in the May 2025 monthly chat. |
| [documentation#119](https://github.com/coreruleset/documentation/issues/119) | Merge in new 'Early Blocking' blog post content | open | RedXanadu | Merge blog content into existing early blocking docs; existing text is probably out of date. |
| [documentation#79](https://github.com/coreruleset/documentation/issues/79) | Add a new known issue for replacement phase 1 rules | open | RedXanadu | Completely replacing a phase 1 rule cannot be done in the before-CRS exclusion file. |
| [documentation#80](https://github.com/coreruleset/documentation/issues/80) | idea: add suggestion on logging | open | fzipi | From the Dublin 2023 summit: how to do logging and what matters. |

## Likely contentious

* **One repo or two.** Issue #64 shows the split costs us cross-linking and aliases; merging the repos or mounting docs into the website is a real option, but it means rework of themes and URLs, and SEO was an explicit concern in the 2021 plan.
* **Early blocking documentation.** #221, #222 and #119 overlap, and the right wording depends on whether we recommend the flag at all.
* **AI-authored docs.** #302 was opened by the Copilot agent; whether and how we accept such PRs for documentation needs a position consistent with the project's AI contributions policy.
* **Scope of what we document.** The 2021 plan deliberately left detailed tuning to netnea and integration guides to vendors; whether that still holds today is open.

## Notes from the retreat
