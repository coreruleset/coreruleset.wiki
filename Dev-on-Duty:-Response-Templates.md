**The templates:**

* [Twitter: Not enough space](#twitter-not-enough-space)
* [Missing Info](#missing-info)
* [False positive at higher PL (-> Won't fix)](#false-positive-at-higher-pl---wont-fix)
* [False Positive with LibInjection (-> Won't fix)](#false-positive-with-libinjection---wont-fix)
* [False Positive that can be solved via Rule Exclusion Package](#false-positive-that-can-be-solved-via-rule-exclusion-package)

This is a list of templates meant to cover 80% of questions the dev on duty has to respond to. Expand as needed.

**ATTENTION: These are templates. You are supposed to copy & paste and THEN EDIT THEM BEFORE SUBMITTING.**

**What to edit:**
* Don't ask for things that were submitted
* No need to thank for the submission when on StackOverflow / Twitter

---

## Twitter: Not enough space

* Please make sure you include the hashtag `#CRSDevOnDuty`
* If a response fits into 240 chars, then great. If not, use the following response.

```
Good question. But Twitter is not the right place for a nuanced answer.

Please ask via issue @CoreRuleSet GitHub or on Stack Overflow (tag: #CoreRuleSet)

https://github.com/coreruleset/coreruleset/issues/new/choose

#CRSDevOnDuty
```

## Missing Info

```
Hello!

Thanks for submitting and sorry for your inconvenience.

I'd like to support you here, but unfortunately, you did not include enough information for us to actually help you.

Please provide the following if possible:

* Full alert message (ideally send us the full audit log of the request)
* Web server and version or the platform you are using
* ModSecurity version
* CRS version

ATTENTION: When submitting logs, please remove all personal information like IP addresses, hostnames, passwords, etc.

We'll be happy to have a look afterwards.

CRS Dev-on-Duty
```

## False positive at higher PL (-> Won't fix)

* Until our CRS Rule Exclusion documentation is ready, we point to the netnea tutorials.

```
Hello!

Thanks for submitting and sorry for your inconvenience.

You are submitting a false positive at a higher paranoia level. While we strive to provide a default installation that is free of false positives at paranoia level 1, we cannot do this at higher paranoia levels for a variety of reasons.

Instead, you need to help yourself by writing one or more rule exclusions that are specific to your setup.

If you are not familiar with this technique then take a look at the [tutorial at netnea](https://www.netnea.com/cms/apache-tutorials/) that covers handling false positives.

Please note that we also provide rule exclusion packages for selected off-the-shelf software at Paranoia Level 1 and Paranoia Level 2. These can be activated by editing `crs-setup.conf` or by enabling them on the platform you are using.

CRS Dev-on-Duty
```

## False Positive with LibInjection (-> Won't fix)

* Until our CRS Rule Exclusion documentation is ready, we point to the netnea tutorials.

```
Hello!

Thanks for submitting and sorry for your inconvenience.

Unfortunately, you are facing a false positive in the LibInjection library that we are leveraging. You are not the first to report such an issue and we are also aware that LibInjection has become largely unmaintained, so you are a bit at a loss here.

Instead, you need to help yourself by writing one or more rule exclusions that are specific to your setup.

If you are not familiar with this technique then take a look at the [tutorial at netnea](https://www.netnea.com/cms/apache-tutorials/) that covers handling false positives.

Please note that we also provide rule exclusion packages for selected off-the-shelf software at Paranoia Level 1 and Paranoia Level 2. These can be activated by editing `crs-setup.conf` or by enabling them on the platform you are using.

CRS Dev-on-Duty
```

## False Positive that can be solved via Rule Exclusion Package

```
Hello!

Thanks for submitting and sorry for your inconvenience.

The false positive you are reporting should actually be covered by one of our standard rule exclusion packages. These can be activated by editing `crs-setup.conf` or by enabling them on the platform you are using.

If the problem persists, then please speak up.

CRS Dev-on-Duty
```