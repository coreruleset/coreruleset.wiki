## Talking about the future of the CRS project

Date: 2021-10-24 <br/>
Participants: 11 Dev Retreat participants

This was a lose 90min discussion stressing the following points:

* We are unsure about the future of ModSecurity. The idea to bring it under the umbrella of OWASP is promising. But bringing the project back on track again is a lot of work, several year's worth of work. Unlike CRS ModSecurity is not hobby project. 
* Coraza on the other hand looks very promising and it's ability to integrate with modern containerized software is a big plus. ModSecurity is far form this on an architectural sense.
* There is a strong feeling we need to think beyond the limits of ModSecurity. ModSecurity is deeply tied to HTTP, yet there are wrapping protocols, WebSockets, maybe even streaming things etc. that we could branch out to if the engine would allow it.
* The intelligence of CRS is all in the rules. And the rules should become more independent from the rule language.
* We want to move away from PCRE since modern software rarely supports PCRE but focuses on non-PCRE regular expression engines (like RE2, Hyperscan etc.). That means we need to write rules that no longer need lookaround. We're well on track in this regard with only +/- two lookaround rules remaining.
* Max and guest Juan Pablo looked into the src code of libinjection. They found it to be underdocumented, hard to grasp and probably beyond repair. The tokenization that it performs is not overly complicated and we could express the same or similar rules in regex. So ultimately we want to cut this dependency and move away from libinjection.
* In the long run, we also want to move away from ModSecurity's SecLanguage. We want to express our rules in more advanced language (that allows us to count things / blocks) and then generate the rules for various engines / languages. The rules are meant to be a way to express a security policy.
* We also discussed the PROs and CONs of being an OWASP project. There is an administrative overhead (and even politics) that can be taxing, but then OWASP is a strong brand, it gives us credibility and it performs services we would have a hard time to perform ourselves. So we unanimously agree to continue with OWASP.
* Offloading work from Christian is important to the various participants. They want to make sure he feels comfortable to coordinate the project so much. He confirms he feels comfortable so far and that it is very rewarding to co-lead a growing project, especially when you see ten people travel to a one week dev retreat. This is seen as a major commitment from everybody.
* Christian explains how he prepares meetings and how he prepares issues and PRs ahead of the meetings. The rest of the participants think that meeting preparation could be done by a smaller rotating team and we want to try that out for the future.
* An idea to do faster video meetings instead of longer chats is dismissed with the following arguments: you can follow a chat meeting while being in a call at your day job, you can catch up on a discussion since you can scroll. It's easy to have a written protocol of a meeting.
* With issues, PRs, wikis etc. we want to look int GH projects or something to see if we can facilitate project administration. The danger is more redundancy and administrative overhead (GH projects, clickup and what not are easy integratable with GH via actions and triggers). The advantage could be becoming better at non-technical tasks (that do not really fit issues).


