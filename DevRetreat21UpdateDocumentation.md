Project lead for this during the dev retreat any beyond: @redXanadu

## Goal of Project

## What do we currently have?

* Website [coreruleset.org](https://coreruleset.org)
   * [FAQ](https://coreruleset.org/faq/)
   * [Documentation](https://coreruleset.org/documentation/)
   * ~~[/docs](https://coreruleset.org/docs) from GitHub~~ (Old documentation gone; new documentation lives at this URL, now)
   * [Blog posts](https://coreruleset.org/category/blog/) - TODO: go back through all of the old blog posts and link to them from the documentation (considering adding a "Further Reading" section for this)
* ~~[fzipi clone](https://github.com/fzipi/coreruleset-documentation/) - GH docs ported to Markdown (Hugo)~~ (Now merged into the official documentation)
* netnea
   * ModSec tutorial
   * CRS tutorial
   * FP tuning tutorial
* GitHub CoreRuleSet
   * [Wiki](https://github.com/coreruleset/coreruleset/wiki)
   * [README.md](https://github.com/coreruleset/coreruleset/blob/v3.4/dev/README.md) (frontpage)
   * [INSTALL](https://github.com/coreruleset/coreruleset/blob/v3.4/dev/INSTALL) (AH 2022-01-13)
* GitHub Core Rule Set Docker
   * [README.md](https://github.com/coreruleset/modsecurity-crs-docker/blob/master/README.md)
   * [Docker registry](https://hub.docker.com/r/owasp/modsecurity-crs/)
* GitHub ModSecurity Docker
   * [README.md](https://github.com/coreruleset/modsecurity-docker/blob/master/README.md)
   * [Docker registry](https://hub.docker.com/r/owasp/modsecurity)
* [CRS Docker blog post](https://coreruleset.org/20181212/core-rule-set-docker-image/) (AH 2021-12-29)
* GitHub Spiderlabs
   * [Reference-Manual-(v2.x)](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x))
* ModSecurity Handbook
* [OWASP CRS page](https://owasp.org/www-project-modsecurity-core-rule-set/)
* [FTW](https://github.com/coreruleset/ftw) / [ftw-go](https://github.com/fzipi/go-ftw)


## Where do we want to go?

### Our Documentation

* The form: Single source
   * Markdown
   * Generated for website
   * we need usage numbers
   * we care for SEO!
   * we might also want a search engine
   * Videos/links (this has a low priority and might be a thing for the future, also because this is something that fits nicely with the netnea tutorials)
   * PDF version

|    | Key |
| -- | -- |
| ⭕ | Doesn't exist in /docs, blogs to be checked|
| 🟧 | Section added but content needs writing |
| 🟪 | Section exists but needs checking/reading |
| :heavy_check_mark: | Complete |

* The contents: Topics
   * :heavy_check_mark: Top level: What is CRS? Why is it useful? Where can you run it?
   * :heavy_check_mark: Various Engine options
   * :heavy_check_mark: Various existing integrations in cloud and CDNs (-> touches on the "status page" idea as well)
   * Key concepts
      * :heavy_check_mark: Anomaly Scoring
      * :heavy_check_mark: Paranoia Level
      * :heavy_check_mark: False Positives Tuning
      * :heavy_check_mark: Plugins (wiki documentation: [Plugin Creation & Integration](https://github.com/coreruleset/coreruleset/wiki/New-plugin-creation-and-integration), [Dummy Plugin](https://github.com/coreruleset/dummy-plugin))
      * :heavy_check_mark: Maybe sampling mode (-> @dune73 is happy for the [netnea sampling mode blog](https://www.netnea.com/cms/2021/05/25/the-owasp-crs-sampling-mode/) to be refactored to create this page)
   * :heavy_check_mark: [Verifying release artefacts](https://github.com/coreruleset/coreruleset/issues/2435) (part of installation instructions)
   * ⭕ Use of CRS in Apache VirtualHost and container contexts (blog post?)
   * 🟧 Docker
   * 🟪 Naked CRS installation
   * 🟧 Naked docker CRS installation
   * ⭕ Basic operation 
   * ⭕ Detailed practical operation (-> link to [netnea false positives](https://www.netnea.com/cms/apache-tutorial-8_handling-false-positives-modsecurity-core-rule-set/), [netnea efficient configuration & debugging](https://www.netnea.com/cms/apache-tutorial-10_efficient-configuration-and-debugging/))
   * 🟧 Log consumption
   * ⭕ Best practice dashboard / monitoring
   * Dev info
      * :heavy_check_mark: Writing Rules (this became "Contribution Guidelines") (CONTRIBUTING.md contents, CRS conventions, American English, RuleIDs, [Action Order](https://github.com/coreruleset/coreruleset/wiki/Order-of-ModSecurity-Actions-in-CRS-rules))
      * 🟧 Writing a plugin
         * [New Plugin creation](https://github.com/coreruleset/coreruleset/wiki/New-plugin-creation-and-integration)
         * [Dummy plugin](https://github.com/coreruleset/dummy-plugin)
      * 🟪 [Testing](https://github.com/coreruleset/coreruleset/wiki/Testing-the-ruleset)
      * [Go-FTW](https://github.com/fzipi/go-ftw)
      * :heavy_check_mark: (AH 2022-03-16) Links to useful tools, e.g. msc_retest, msc_pyparser, that tool that checks for ReDoS vulns., etc., and "How to write a regular expression for the CRS" including the preferred style, e.g. `[a-zA-Z0-9_-]`, portable backslash representation, when and why to anchor regular expressions, lazy matching, using RE2 compatible regular expressions (avoid "lookbehind" and "lookafter")
      * Check the project wiki for any outstanding information to be ported over to the documentation site
   * 🟧 Rules documentation (every rule explained : [to be updated through automated process](https://github.com/coreruleset/coreruleset/wiki/DevRetreat21RuleDocTemplate))

## External Documentation (things that we link)

* netnea (linked from operations) <br/>
  The idea is to leave the detailed practical advice to netnea and the [tutorials](https://www.netnea.com/cms/apache-tutorials/) there, while coreruleset.org would do the basics.
* Think about the creation of a ModSecurity / CRS CIS Benchmark (make contact with CIS, who would write this, etc.?)
* Integration documentation via integrators <br/>
  We are not planning to write documentation how to run CRS on Azure / Cloudflare / AWS / etc. But we can think about supporting them, maybe coupled with sponsoring.
  
## Architecture 

* We will display a static page under `/docs` that brings a hugo version of the documentation written in markdown.
* The page will resemble the website
* We get the doc template resembling the website by doing an empty website page, saving it and then doctoring this into a hugo template

## Potentially useful / interesting blog articles
* [Optimising Regular Expressions](https://coreruleset.org/20190826/optimizing-regular-expressions/)
* [Creating an OpenWAF](https://karlstoney.com/2018/02/23/nginx-ingress-modsecurity-and-secchatops/)
* [WAF Test Harness](https://www.fastly.com/blog/building-waf-test-harness)
* [WAF Tuning](https://www.oreilly.com/content/how-to-tune-your-waf-installation-to-reduce-false-positives/)
* [Practical FTW](https://coreruleset.org/20171214/practical-ftw-testing-the-core-rule-set-or-any-other-waf/)