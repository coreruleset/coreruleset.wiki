# Sample Traffic for Performance Measuring (a dev retreat 2025 project)

Performance measurement depends on representative sample traffic. The CRS test suite is focused on attack traffic that is very different from the requests a typical web server sees.

This page / sub project will define a sample of HTTP requests that can then be used for various tests including performance tests.

## Characteristics of sample traffic

HTTP requests have different characteristics. Representative test or sample traffic matches real world traffic in these characteristics.

List of characteristics:
* HTTP protocol version
* HTTP Method
* URI
* Query string parameters
* Request body
* Request body content type: urlencoded, XML, JSON
* HTTP request headers, special handling of User-Agent and Referer
* HTTP request cookies
* HTTP response status code
* HTTP response headers
* HTTP response body
* HTTP response body content type
* Session characteristics (number, order and rhythm of requests, etc. - we're probably ignoring this)
* HTTP/2 and 3 specific characteristics like number of streams and the like, but that is not accessible for ModSec right now


## Sources of information HTTP usage

* https://radar.cloudflare.com
* Landscape of API Traffic by Cloudflare, 2022: https://blog.cloudflare.com/landscape-of-api-traffic
* Analysis of header usage patterns of HTTP request messages, Maria Carla Calzarossa, 2013 https://peg.unipv.it/MCC/publications/sniffer-preprint.pdf
* A Longitudinal View of HTTP Traffic, Tom Callahan et al, 2010, https://www.pam2010.ethz.ch/papers/full-length/23.pdf
* Beyond the Front Page: Measuring Third Party Dynamics in the Field, Tobias Urban et al, 2020, https://www.researchgate.net/publication/338883844_Beyond_the_Front_Page_Measuring_Third_Party_Dynamics_in_the_Field/download
* Cookie Synchronization: Everything You Always Wanted to Know But Were Afraid to Ask, Panagiotis Papadopoulos et al., https://www.researchgate.net/publication/325414165_Cookie_Synchronization_Everything_You_Always_Wanted_to_Know_But_Were_Afraid_to_Ask/download
* An Analysis of Cookie Sizes on the Web, Paul Calvano, https://paulcalvano.com/2020-07-13-an-analysis-of-cookie-sizes-on-the-web
* On the Privacy Concerns of URL Query Strings, Andrew G. West et al., 2014, https://www.ieee-security.org/TC/W2SP/2014/papers/privacy_query_strings.pdf
* Average length of a URL (Part 2), Kelvin Tan, 2010, https://web.archive.org/web/20221114203802/https://www.supermind.org/blog/740/average-length-of-a-url-part-2
* The Web unpacked: a quantitative analysis of global Web usage, Henrique S. Xavier, hxavier@nic.br, 19 April 2024, https://arxiv.org/abs/2404.17095 <br/>
  This is mostly an analysis of top domains and the traffic, non-technical

### Passive and active measurement conference, Annual PAM Conference

Here are the table of contents / programs of the annual conference

* 2010: https://www.pam2010.ethz.ch/program.html
* 2011: https://dblp.org/db/conf/pam/pam2011.html
* 2012: https://dl.acm.org/doi/proceedings/10.5555/2238896
* 2013: https://pam2013.comp.polyu.edu.hk/program.php
* 2014: https://web.archive.org/web/20160409124318/http://pam2014.cs.unm.edu/program.html
* 2015: https://dblp.org/db/conf/pam/pam2015.html
* 2016: https://projects.ics.forth.gr/pam2016/program.html
* 2017: https://research.csiro.au/pam2017/program/
* 2018: https://link.springer.com/book/10.1007/978-3-319-76481-8#toc
* 2019: https://dblp.org/db/conf/pam/pam2019.html
* 2020: https://pam2020.cs.uoregon.edu/Accepted_papers.html
* 2021: https://www.scienceopen.com/book?vid=d0aeaaae-363d-4e49-89fc-e7c29dd84351
* 2022: https://pam2022.nl/program/
* 2023: https://pam2023.networks.imdea.org/program/
* 2024: https://pam2024.cs.northwestern.edu/program/

### Articles from the PAM programm that might be interesting:


* “Web Timeouts and Their Implications” – Zakaria Al-Qudah, Michael Rabinovich, Mark Allman, Long-term measurements of web/HTTP connection timeouts and their impact on users and traffic statistics. https://www.pam2010.ethz.ch/papers/full-length/22.pdf
* “A Longitudinal View of HTTP Traffic” – Tom Callahan, Mark Allman, Vern Paxson, Three-and-a-half-year analysis of HTTP traffic traces, characterizing evolution of content types, object sizes, and other HTTP-level statistics. https://www.pam2010.ethz.ch/papers/full-length/23.pdf
* “Pitfalls in HTTP Traffic Measurements and Analysis” – Fabian Schneider, Bernhard Ager, Georgios Maier, Anja Feldmann, Steve Uhlig, Meta-study on how we measure HTTP traffic: shows where common methods bias HTTP statistics and how to avoid these pitfalls. https://www.eecs.qmul.ac.uk/~steve/papers/http-pam2012.pdf

* “Understanding HTTP Traffic and CDN Behavior from the Eyes of a Mobile ISP” – Pedro Casas, Pierdomenico Fiadino, A. Bär, Measurement study of HTTP flows and CDN usage from a mobile ISP vantage point, including traffic breakdowns and performance stats. https://link.springer.com/chapter/10.1007/978-3-319-04918-2_28 (preview)
* “Is The Web HTTP/2 Yet?” – Matteo Varvello, Kyle Schomp, David Naylor, Jeremy Blackburn, Alessandro Finamore, Konstantina Papagiannaki
Continuous measurement of HTTP/2 adoption and performance across Alexa top sites; reports detailed HTTP/1.1 vs HTTP/2 stats. https://arxiv.org/abs/1507.06562
* “Modeling HTTP/2 Speed from HTTP/1 Traces” – Kyriakos Zarifis, Mark Holland, Manish Jain, et al., Uses HTTP traffic traces to build models that predict HTTP/2 page-load speed, based on extensive measurement campaigns. https://www.researchgate.net/publication/314923213_Modeling_HTTP2_Speed_from_HTTP1_Traces
* “Tracking Personal Identifiers Across the Web”, Large-scale measurement of how personal identifiers (cookies, IDs in URLs, etc.) are propagated via web/HTTP interactions, https://mort.io/publications/pdf/pam16-idtracking.pdf
* “Like a Pack of Wolves: Community Structure of Web Trackers”, Mines HTTP-based tracking data to characterize the ecosystem and “communities” of third-party trackers across the web. https://dcatkth.github.io/papers/Like%20a%20Pack%20of%20Wolves.pdf
* “The Web, the Users, and the MOS: Influence of HTTP/2 on User Experience” – Enrico Bocchi, Luca De Cicco, Marco Mellia, Dario Rossi, Experimental and user-study-based evaluation of how HTTP/2 vs HTTP/1.1 changes web QoE, with lots of HTTP-level and page-load statistics, https://core.ac.uk/download/pdf/84251450.pdf
* “Design and Implementation of Web-based Speed Test Analysis Tool Kit” (short paper, WebTestKit), Presents a toolkit that collects HTTP and timing information from web-based speed tests and compares how different speed tests use HTTP requests; explicitly focuses on HTTP request statistics in its design, http://hdl.handle.net/20.500.11850/545717
* “A First Look at Third-Party Service Dependencies of Web Services in Africa” – Aqsa Kashaf et al., Crawls and measures African web services to quantify dependencies on third-party CDNs/analytics/etc., using HTTP-level observations, https://www.synergylabs.org/yuvraj/docs/Kashaf_PAM23_AfricaDependencies.pdf
* “Exploring the Cookieverse: A Multi-Perspective Analysis of Web Cookies” – Ali Rasaii et al., Large-scale measurement and statistical characterization of HTTP cookies (usage patterns, attributes, lifetimes, etc.), https://bannerclick.github.io/rasaii2023exploring.pdf
* “Quantifying User Password Exposure to Third-Party CDNs” – Rui Xin, Shihan Lin, Xiaowei Yang, Measurement study of how user passwords can be exposed to third-party CDNs via web/HTTP behaviour, with quantitative exposure stats, https://arxiv.org/pdf/2301.03690.pdf



## Analysis of sources with Google NotebookLM

Here is a prompt to analyze the sources above with Google's NotebookLM.

```
I'm interested in a best guess on the following values based on the sources and your general knowledge:

    1 - distribution of HTTP protocol versions
    2 - distributions of HTTP Methods
    3 - length of URIs
    4 - distribution of numbers and length Query string parameters
    5 - average size of Request body
    6 - distribution of request body content types: urlencoded, XML, JSON
    7 - average number and size of HTTP request headers
    8 - average number and size of HTTP request cookies
    9 - distribution of HTTP response status code
    10 - average number and size of HTTP response headers
    11 - average size of HTTP response body
    12 - distribution of HTTP response body content types
```

List of sources from above, all of the above:

```
https://radar.cloudflare.com
https://blog.cloudflare.com/landscape-of-api-traffic
https://peg.unipv.it/MCC/publications/sniffer-preprint.pdf
https://www.pam2010.ethz.ch/papers/full-length/23.pdf
https://www.researchgate.net/publication/338883844_Beyond_the_Front_Page_Measuring_Third_Party_Dynamics_in_the_Field/download
https://www.researchgate.net/publication/325414165_Cookie_Synchronization_Everything_You_Always_Wanted_to_Know_But_Were_Afraid_to_Ask/download
https://paulcalvano.com/2020-07-13-an-analysis-of-cookie-sizes-on-the-web
https://www.ieee-security.org/TC/W2SP/2014/papers/privacy_query_strings.pdf
https://web.archive.org/web/20221114203802/https://www.supermind.org/blog/740/average-length-of-a-url-part-2
https://arxiv.org/abs/2404.17095
https://www.pam2010.ethz.ch/program.html
https://dblp.org/db/conf/pam/pam2011.html
https://dl.acm.org/doi/proceedings/10.5555/2238896
https://pam2013.comp.polyu.edu.hk/program.php
https://web.archive.org/web/20160409124318/http://pam2014.cs.unm.edu/program.html
https://dblp.org/db/conf/pam/pam2015.html
https://projects.ics.forth.gr/pam2016/program.html
https://research.csiro.au/pam2017/program/
https://link.springer.com/book/10.1007/978-3-319-76481-8#toc
https://dblp.org/db/conf/pam/pam2019.html
https://pam2020.cs.uoregon.edu/Accepted_papers.html
https://www.scienceopen.com/book?vid=d0aeaaae-363d-4e49-89fc-e7c29dd84351
https://pam2022.nl/program/
https://pam2023.networks.imdea.org/program/
https://pam2024.cs.northwestern.edu/program/
https://www.pam2010.ethz.ch/papers/full-length/22.pdf
https://www.pam2010.ethz.ch/papers/full-length/23.pdf
https://www.eecs.qmul.ac.uk/~steve/papers/http-pam2012.pdf
https://link.springer.com/chapter/10.1007/978-3-319-04918-2_28 (preview)
https://arxiv.org/abs/1507.06562
https://www.researchgate.net/publication/314923213_Modeling_HTTP2_Speed_from_HTTP1_Traces
https://mort.io/publications/pdf/pam16-idtracking.pdf
https://dcatkth.github.io/papers/Like%20a%20Pack%20of%20Wolves.pdf
https://core.ac.uk/download/pdf/84251450.pdf
https://www.synergylabs.org/yuvraj/docs/Kashaf_PAM23_AfricaDependencies.pdf
https://bannerclick.github.io/rasaii2023exploring.pdf
https://arxiv.org/pdf/2301.03690.pdf

```

Here is the NotebookLM that explored these sources: https://notebooklm.google.com/notebook/e538bf88-87d4-4438-a1ae-0d46b4248581

-> Owned by dune73. Click on the link and request access.


## Traffic Observation Plugin

Given the lack on research on widespread HTTP use and the questions we are interested in, we developed an official plugin to get the information from live servers:

https://github.com/coreruleset/traffic-observation-plugin/

The plugin comes with a report-creator script that casts the log files written by the plugin into a JSON report that can then be submitted back to the project so we learn about the traffic.