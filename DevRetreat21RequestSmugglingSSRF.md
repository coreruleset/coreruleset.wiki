## How can we handle request smuggling and SSRF better?

Date: 2021-10-28<br>
Participants: 8 Dev Retreat participants

This was a 90 minute group discussion.

### Request Smuggling

#### 1. HTTP/2 → HTTP/1.1

* No inspection, as the details of HTTP/2 are abstracted away from ModSecurity.
* We need the capability to test this using HTTP/2 (Juan Pablo may be able to find a library to integrate into go-ftw to help with this).
* We need tests covering the known request smuggling methods.

#### 2. HTTP/1.1 → HTTP/1.1

* TE (`Transfer-Encoding`).
* CL (`Content-Length`).
* We need tests covering the known request smuggling methods.

#### "The Smugglers"

CRS developer team to work on this topic further:

* Felipe
* Andrea
* Paul

### SSRF (Server-Side Request Forgery)

* IP-based → PL 3?
* Name-based → PL 3?
  * Domain names

#### Team SSRF

CRS developer team to work on this topic further:

* Felipe