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
* HTTP request headers
* HTTP request cookies
* HTTP response status code
* HTTP response headers
* HTTP response body
* HTTP response body content type
* Session characteristics (number, order and rhythm of requests, etc. - we're probably ignoring this)


## Sources of information HTTP usage

* https://radar.cloudflare.com
* Landscape of API Traffic by Cloudflare, 2022: https://blog.cloudflare.com/landscape-of-api-traffic
* Analysis of header usage patterns of HTTP request messages, Maria Carla Calzarossa, 2013 https://peg.unipv.it/MCC/publications/sniffer-preprint.pdf
* A Longitudinal View of HTTP Traffic, Tom Callahan et al, 2010, https://www.pam2010.ethz.ch/papers/full-length/23.pdf
* Beyond the Front Page: Measuring Third Party Dynamics in the Field, Tobias Urban et al, 2020, https://www.researchgate.net/publication/338883844_Beyond_the_Front_Page_Measuring_Third_Party_Dynamics_in_the_Field/download
* Cookie Synchronization: Everything You Always Wanted to Know But Were Afraid to Ask, Panagiotis Papadopoulos et al., https://www.researchgate.net/publication/325414165_Cookie_Synchronization_Everything_You_Always_Wanted_to_Know_But_Were_Afraid_to_Ask/download
* An Analysis of Cookie Sizes on the Web, Paul Calvano, https://paulcalvano.com/2020-07-13-an-analysis-of-cookie-sizes-on-the-web
* On the Privacy Concerns of URL Query Strings, Andrew G. West et al., 2014,https://www.ieee-security.org/TC/W2SP/2014/papers/privacy_query_strings.pdf
* Average length of a URL (Part 2), Kelvin Tan, 2010, https://web.archive.org/web/20221114203802/https://www.supermind.org/blog/740/average-length-of-a-url-part-2
* The Web unpacked: a quantitative analysis of global Web usage, Henrique S. Xavier, hxavier@nic.br, 19 April 2024, https://arxiv.org/abs/2404.17095 <br/>
  This is mostly an analysis of top domains and the traffic, non-technical
* Annually: "Passive and active measurement conference - PAM", 2010 was in Zurich, the conference still happens

## Analysis of sources with Google NotebookLM

Here is a prompt to analyze the sources above with Google's NotebookLM.

```
I'm interested in a best guess on the following values:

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