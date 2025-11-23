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


## Sources of information about

* https://radar.cloudflare.com
* Henrique S. Xavier [hxavier@nic.br](https://www.google.com/url?sa=E&q=mailto%3Ahxavier%40nic.br)[0000-0002-9601-601X](https://www.google.com/url?sa=E&q=mailto%3Ahxavier%40nic.br)NIC.br Av. das Nações Unidas, 11541, 7º andar São Paulo SP Brazil 04578-000 (2024; 19 April 2024)