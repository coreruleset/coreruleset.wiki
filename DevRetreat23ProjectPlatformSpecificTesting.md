## Bringing the ModSecurity v3 + Nginx and Coraza Tests into our CI

### Description / Goals

* Bringing the ModSecurity v3 + Nginx tests up to the same level as the ModSecurity v2 + Apache tests
* Do the same with Coraza
* Enable both for the automated GitHub testing starting with CRSv4
* Adding a Coraza container option to our list of official containers
* Extend FTW to support platform specific tests

### Participants

* n.n.

#### Nginx failed tests against v4.0/dev branch
```
👎 68 test(s) failed to run: ["920100-4" "920100-8" "920100-14" "920100-16" "920180-1" "920180-3" "920260-3" "920270-4" "920340-1" "920340-2" "920341-1" "920430-8" "922110-2" "932200-13" "933110-3" "933110-13" "933110-14" "933110-20" "933110-21" "933110-22" "933110-24" "933110-25" "933110-26" "933110-27" "934131-5" "934131-7" "941180-7" "942131-3" "942131-5" "942131-7" "942550-26" "942550-28" "942550-30" "942550-32" "944100-11" "944100-12" "944100-15" "944100-16" "944110-11" "944110-12" "944110-15" "944110-16" "944120-6" "944120-7" "944120-23" "944120-24" "944120-40" "944120-41" "944120-57" "944120-58" "944120-74" "944120-75" "944120-91" "944120-92" "944120-108" "944120-109" "944120-125" "944120-126" "944140-3" "944140-8" "944210-6" "944210-7" "944210-23" "944210-24" "944210-40" "944210-41" "980170-1" "980170-2"]
```


|Rule ID | Assigned To | Description |
|--|--|--|
| 920100-4 | theMiddle | Return a 400 bad request (reproduced using netcat, it doesn't seems effective using curl here) `CONNECT 1.2.3.4:80 HTTP/1.1`|
| 920100-8 | theMiddle | The colon in the path is not allowed by default, and Apache will block it. Nginx, on the other hand, allows colons in the path and, in this case, returns a 404. `/index.html:80?I=Like&Apples=Today#tag` |
| 920100-14 | theMiddle | Invalid request line produces a 400 bad request on Nginx. This prevents matching any rules and also return a 403. `\|GET / HTTP/1.0` |
| 920100-16 | theMiddle | - |
| 920180-1 | theMiddle | It seems failing due to the httpbin configuration. POST method is not allowed on `/` |
| 920180-3 | theMiddle | - |
| 920260-3 | theMiddle | - |
| 920270-4 | theMiddle | - |
| 920340-1 | theMiddle | - |
| 920340-2 | theMiddle | - |
| 920341-1 | - | - |
| 920430-8 | - | - |
| 922110-2 | - | - |
| 932200-13 | - | - |
| 933110-3 | - | - |
| 933110-13 | - | - |
| 933110-14 | - | - |
| 933110-20 | - | - |
| 933110-21 | - | - |
| 933110-22 | - | - |
| 933110-24 | - | - |
| 933110-25 | - | - |
| 933110-26 | - | - |
| 933110-27 | - | - |
| 934131-5 | - | - |
| 934131-7 | - | - |
| 941180-7 | - | - |
| 942131-3 | - | - |
| 942131-5 | - | - |
| 942131-7 | - | - |
| 942550-26 | - | - |
| 942550-28 | - | - |
| 942550-30 | - | - |
| 942550-32 | - | - |
| 944100-11 | - | - |
| 944100-12 | - | - |
| 944100-15 | - | - |
| 944100-16 | - | - |
| 944110-11 | - | - |
| 944110-12 | - | - |
| 944110-15 | - | - |
| 944110-16 | - | - |
| 944120-6 | - | - |
| 944120-7 | - | - |
| 944120-23 | - | - |
| 944120-24 | - | - |
| 944120-40 | - | - |
| 944120-41 | - | - |
| 944120-57 | - | - |
| 944120-58 | - | - |
| 944120-74 | - | - |
| 944120-75 | - | - |
| 944120-91 | - | - |
| 944120-92 | - | - |
| 944120-108 | - | - |
| 944120-109 | - | - |
| 944120-125 | - | - |
| 944120-126 | - | - |
| 944140-3 | - | - |
| 944140-8 | - | - |
| 944210-6 | - | - |
| 944210-7 | - | - |
| 944210-23 | - | - |
| 944210-24 | - | - |
| 944210-40 | - | - |
| 944210-41 | - | - |
| 980170-1 | - | - |
| 980170-2 | - | - |
