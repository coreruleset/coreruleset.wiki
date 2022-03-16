### Mon, Aug 2nd, 2021

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:31:03 UTC</span>

<span style="font-size: 90%;">Good evening. I'm keeping half an eye on chat via phone while looking after my daughter</span>

**emphazer** <span style="color: grey; font-size: 90%;">18:31:49 UTC</span>

<span style="font-size: 90%;">hello everybody</span>

**walter** <span style="color: grey; font-size: 90%;">18:32:53 UTC</span>

<span style="font-size: 90%;">hi</span>

**airween** <span style="color: grey; font-size: 90%;">18:34:01 UTC</span>

<span style="font-size: 90%;">hi all</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:34:57 UTC</span>

<span style="font-size: 90%;">Hi!</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:37:59 UTC</span>

<span style="font-size: 90%;">Hi</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:04 UTC</span>

<span style="font-size: 90%;">Hi there, my wife lost a contact lens inside her eye. That's rather painful. Please start without me.</span>

**walter** <span style="color: grey; font-size: 90%;">18:42:51 UTC</span>

<span style="font-size: 90%;">okay, I guess we will start by working down the agenda: [https://github.com/coreruleset/coreruleset/issues/2169](https://github.com/coreruleset/coreruleset/issues/2169)</span>

**walter** <span style="color: grey; font-size: 90%;">18:43:14 UTC</span>

<span style="font-size: 90%;">as for the sponsor developments, they are coming along quite nicely!</span>

**walter** <span style="color: grey; font-size: 90%;">18:43:51 UTC</span>

<span style="font-size: 90%;">Christian knows more about this so we’ll leave detailed discussion for later I guess :)</span>

**walter** <span style="color: grey; font-size: 90%;">18:44:35 UTC</span>

<span style="font-size: 90%;">let’s go to the Open PRs…</span>

**walter** <span style="color: grey; font-size: 90%;">18:44:46 UTC</span>

<span style="font-size: 90%;">[https://github.com/coreruleset/coreruleset/pull/2168](https://github.com/coreruleset/coreruleset/pull/2168) in need of a quick review, maybe [@airween ](https://github.com/airween)</span>

**walter** <span style="color: grey; font-size: 90%;">18:45:09 UTC</span>

<span style="font-size: 90%;">what do you think _@airween_? it looks like a small issue</span>

**airween** <span style="color: grey; font-size: 90%;">18:46:13 UTC</span>

<span style="font-size: 90%;">yes, I'll check this, I'm going to assign it to myself.</span>

**airween** <span style="color: grey; font-size: 90%;">18:46:37 UTC</span>

<span style="font-size: 90%;">oh, it's already assigned to _@fzipitria_</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:46:47 UTC</span>

<span style="font-size: 90%;">Hey!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:46:51 UTC</span>

<span style="font-size: 90%;">Sorry, was on calls :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:46:56 UTC</span>

<span style="font-size: 90%;">[I'm back. Lens retrieved. Mission accomplished. Apologies from my panicking wife.]</span>

**dune73** <span style="color: grey; font-size: 90%;">18:47:51 UTC</span>

<span style="font-size: 90%;">Nothing more to add with regards to sponsoring. It's coming along nicely, but it's apparently a lot of work.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:23 UTC</span>

<span style="font-size: 90%;">@Walter do you want to continue with hosting the meeting? I do not mind - or I can take over. You decide.</span>

**walter** <span style="color: grey; font-size: 90%;">18:49:47 UTC</span>

<span style="font-size: 90%;">if you could take over that would be my preference :slightly_smiling_face: I’m not as up to date as I’ve had a crunch month at work with 7 day work weeks, so I haven’t kept track very  well</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:56 UTC</span>

<span style="font-size: 90%;">:slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:50:10 UTC</span>

<span style="font-size: 90%;">Fine. (well not the 7 day work weeks).</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:10 UTC</span>

<span style="font-size: 90%;">So 2168 is in good hands. I was just calling on _@airween_ to take a glance because he told us the remaining failing tests on NGINX were due to engine bugs and this looks like a bug in the tests and ModSecv3 being less forgiving (or whatever).</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:18 UTC</span>

<span style="font-size: 90%;">Guess we can move on.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:21 UTC</span>

<span style="font-size: 90%;">next one is [https://github.com/coreruleset/coreruleset/pull/2163](https://github.com/coreruleset/coreruleset/pull/2163)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:25 UTC</span>

<span style="font-size: 90%;">2163 is a renaming PR. We used to name the 934 group after NodeJS, but now it looks like there will be very few NodeJS rules and we have a need for a generic application attack rule group.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:33 UTC</span>

<span style="font-size: 90%;">sounds fair to me</span>

**dune73** <span style="color: grey; font-size: 90%;">18:53:10 UTC</span>

<span style="font-size: 90%;">Unfortunately, the PR fails on FTW, probably due to the renaming. theMiddle seems a bit lost. Could somebody with an ftw background take a look at this?</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:47 UTC</span>

<span style="font-size: 90%;">_@fzipitria_maybe?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:53:53 UTC</span>

<span style="font-size: 90%;">Yes</span>

**walter** <span style="color: grey; font-size: 90%;">18:54:10 UTC</span>

<span style="font-size: 90%;">maybe the filenames are hardcoded somewhere?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:18 UTC</span>

<span style="font-size: 90%;">Thanks. Feel free to merge as soon as the tests pass. The PR looks good to me.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:24 UTC</span>

<span style="font-size: 90%;">hardcoded: Maybe, yes.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:43 UTC</span>

<span style="font-size: 90%;">2156 is a ctl cleanup PR. Maybe more to come.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:55:08 UTC</span>

<span style="font-size: 90%;">hi</span>

**walter** <span style="color: grey; font-size: 90%;">18:55:15 UTC</span>

<span style="font-size: 90%;">2156 makes sense to me</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:16 UTC</span>

<span style="font-size: 90%;">ctl:ruleEngine off is a bit radical, removeByTag:OWASP_CRS seems more compatible with other rule sets. What do you think?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:37 UTC</span>

<span style="font-size: 90%;">Hello _@maxleske_! Great to see you. Wondered if you would show up.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:57:45 UTC</span>

<span style="font-size: 90%;">I think it makes sense. I never liked just turning off.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:57:47 UTC</span>

<span style="font-size: 90%;">I do not see anybody disagreeing. So I guess this is good to go.
_@azurIt_ also wonders what to do with other CRS specific stuff. Like variables / SecMarkers not named after CRS. Personally, I do not see this as a problem. We're known enough and the variables / SecMarkers carry very uncommon names.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:58:09 UTC</span>

<span style="font-size: 90%;">Merge right away, or somebody does a review?</span>

**walter** <span style="color: grey; font-size: 90%;">18:58:21 UTC</span>

<span style="font-size: 90%;">I think it can be merged!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:58:49 UTC</span>

<span style="font-size: 90%;">Cool. Then please go about it.</span>

**walter** <span style="color: grey; font-size: 90%;">18:58:57 UTC</span>

<span style="font-size: 90%;">done</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:28 UTC</span>

<span style="font-size: 90%;">2052 adds more teeth to an existing rules. Possibly also more FPs. We need a proper review.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:39 UTC</span>

<span style="font-size: 90%;">It's maybe also a candidate for the incubator to test the water.</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:01 UTC</span>

<span style="font-size: 90%;">I could test it out on live traffic for a few weeks</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:27 UTC</span>

<span style="font-size: 90%;">at first sight it doesn’t seem too dangerous…</span>

**dune73** <span style="color: grey; font-size: 90%;">19:00:43 UTC</span>

<span style="font-size: 90%;">I agree. So would you do the review?</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:55 UTC</span>

<span style="font-size: 90%;">sure, I just check for FP’s, and then merge it?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:23 UTC</span>

<span style="font-size: 90%;">Yes, I think that's all what's needed. Thank you.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:50 UTC</span>

<span style="font-size: 90%;">[#2149](https://github.com/coreruleset/coreruleset/issues/#2149) is a very welcome cleanup of our regex assembly by _@maxleske_.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:02:25 UTC</span>

<span style="font-size: 90%;">I took a close look at the documentation and file format. But now we need a review or more bluntly: Somebody generating all the regexes anew and comparing the output.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:03:43 UTC</span>

<span style="font-size: 90%;">I could do this</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:44 UTC</span>

<span style="font-size: 90%;">FYI: For 3.3 or so we failed to get the regex assembly script to do a specific thing, so we duplicated the behaviour into a 2nd script with a subtle difference. But it was obviously a hack. Max has now merged the two and adds more flexibility to the way we use the script and the source files (-> Adding possibilities for empty lines and comments!)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:55 UTC</span>

<span style="font-size: 90%;">Thank you _@franbuehler_!</span>

**walter** <span style="color: grey; font-size: 90%;">19:04:21 UTC</span>

<span style="font-size: 90%;">this is a nice change!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:04:49 UTC</span>

<span style="font-size: 90%;">Absolutely. It's so good to see dirty spots being cleaned up one after the other.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:04:57 UTC</span>

<span style="font-size: 90%;">Hope we are not adding too many new ones.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:05:56 UTC</span>

<span style="font-size: 90%;">2067 is the unfinished machine learning plugin. It was contributed from a student who won't be doing any work on this anymore. I do not think we can / should merge as is, but with some love, this could be made into something useful.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:06:21 UTC</span>

<span style="font-size: 90%;">Cutting down my optimism, I have to admit that it's unlikely I will find the time to do this anytime soon. (with soon being 2021)</span>

**walter** <span style="color: grey; font-size: 90%;">19:07:12 UTC</span>

<span style="font-size: 90%;">ack</span>

**dune73** <span style="color: grey; font-size: 90%;">19:07:31 UTC</span>

<span style="font-size: 90%;">So if somebody looks for a new pet project, this could be it. And if not, we can also let it linger as unfinished PR for some more time.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:08:03 UTC</span>

<span style="font-size: 90%;">My plate is full :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:38 UTC</span>

<span style="font-size: 90%;">OK, then let's skip this.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:44 UTC</span>

<span style="font-size: 90%;">2050 needs a reviewer with an interest in regex optimization. It's a simplification of the regex, but it might also introduce more FPs. So I am not sure it's worth it, but the existing ReDoS on the rule is probably also very bad. So it's hard to judge ...</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:10:46 UTC</span>

<span style="font-size: 90%;">I'll take it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:11:30 UTC</span>

<span style="font-size: 90%;">Thank you _@maxleske_. _@airween_?</span>

**airween** <span style="color: grey; font-size: 90%;">19:11:47 UTC</span>

<span style="font-size: 90%;">a side note: I made a small tool which collects the @rx operators and the arguments, and checks them against the REDOS. I've found that one with that tool</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:12:08 UTC</span>

<span style="font-size: 90%;">Nice! Could you link it in the issue?</span>

**airween** <span style="color: grey; font-size: 90%;">19:12:30 UTC</span>

<span style="font-size: 90%;">this is it, the 2050 (I guess)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:25 UTC</span>

<span style="font-size: 90%;">Cool one. I remember you showing said tool, I think.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:33 UTC</span>

<span style="font-size: 90%;">But I was not aware this was behind 2050.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:00 UTC</span>

<span style="font-size: 90%;">With 2049, we're in bit of a tricky situation.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:15:01 UTC</span>

<span style="font-size: 90%;">TW has picked up our request to add more holistic JSON CT header. But only as a commented out suggestion, not as an update to the recommended rule 200001. They do not want to expand 200001, but think about introducing a new rule 200006 that does the same thing.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:15:20 UTC</span>

<span style="font-size: 90%;">They also mention the recommended rules are more of a proposal and not meant to be comprehensive.</span>

**walter** <span style="color: grey; font-size: 90%;">19:15:31 UTC</span>

<span style="font-size: 90%;">I like our solution</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:01 UTC</span>

<span style="font-size: 90%;">Yet, they are also asking for more opinions and I would appreciate if you could share your view in the ModSec PR where this discussion happens.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:30 UTC</span>

<span style="font-size: 90%;">After that discussion is over, we could also think about issuing our own recommended rules, this time a comprehensive variant!</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:35 UTC</span>

<span style="font-size: 90%;">I think we should merge it, it doesn’t harm if there are multiple rules setting it</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:44 UTC</span>

<span style="font-size: 90%;">even if TW updates their rules</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:49 UTC</span>

<span style="font-size: 90%;">That could in fact be a topic for the dev retreat.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:28 UTC</span>

<span style="font-size: 90%;">I am very reluctant to add redundancy here, as it makes debugging very hard, namely in the crazy case that TW mentions as a reason why they do not want to update 200001.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:18:26 UTC</span>

<span style="font-size: 90%;">There are more issues with the modsec recommended rules and a workshop on the topic could be very beneficial and end up with a vastly superior setup.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:10 UTC</span>

<span style="font-size: 90%;">-> the crazy case: People setting an exotic JSON CT, but it's not really JSON what they submit. When we start to body parse this as JSON, the parser will start to fail.
I think that's acceptable, but TW thinks it's not. With redundant twins of 200001, debugging that would become tricky for weak users.</span>

**walter** <span style="color: grey; font-size: 90%;">19:20:59 UTC</span>

<span style="font-size: 90%;">I think this would probably be very rare</span>

**csanders** <span style="color: grey; font-size: 90%;">19:21:29 UTC</span>

<span style="font-size: 90%;">exceedingly, if they went through all that effort</span>

**walter** <span style="color: grey; font-size: 90%;">19:21:32 UTC</span>

<span style="font-size: 90%;">(though I do sometimes have an app submitting non-json or just an empty file with a json Content-Type and getting it rejected by modsec)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:00 UTC</span>

<span style="font-size: 90%;">The empty file JSON is a classic source of pain with ModSec.</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:22:16 UTC</span>

<span style="font-size: 90%;">Sorry friends, i have to go, good night!</span>

**walter** <span style="color: grey; font-size: 90%;">19:22:27 UTC</span>

<span style="font-size: 90%;">we could make a rule that switches off the JSON parser if content-length is 0 :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:28 UTC</span>

<span style="font-size: 90%;">So you guys think we should merge and see how this evolves? Or we wait for the dev retreat?</span>

**emphazer** <span style="color: grey; font-size: 90%;">19:22:36 UTC</span>

<span style="font-size: 90%;">good night azurit</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:37 UTC</span>

<span style="font-size: 90%;">Bye _@azurIt_! Thanks for joining!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:23:50 UTC</span>

<span style="font-size: 90%;">Personally, I would prefer to wait and to fork the recommended rules after we talk it through in October.</span>

**walter** <span style="color: grey; font-size: 90%;">19:24:22 UTC</span>

<span style="font-size: 90%;">that’s also a good option. maybe then we could also set some more reasonable defaults for the PcreMatchLimits :slightly_smiling_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:25:13 UTC</span>

<span style="font-size: 90%;">_@jptosso_</span>

**dune73** <span style="color: grey; font-size: 90%;">19:25:45 UTC</span>

<span style="font-size: 90%;">Exactly. And look into the positioning of the rules. And kick 200004 and look into the proper position for 200005.</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:26:23 UTC</span>

<span style="font-size: 90%;">The split between 'modsecurity.conf' and 'crs-setup.conf' is very confusing at first… Having a unified setup '.conf' file (which I think is what is being suggested here) would be amazing</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:16 UTC</span>

<span style="font-size: 90%;">Not sure we can make it into a single file. But no longer depending on a single additional config file from ModSec (which is also odd in the light of alternative engines being established).</span>

**dune73** <span style="color: grey; font-size: 90%;">19:28:17 UTC</span>

<span style="font-size: 90%;">So what do we do? I can live with a merge now, but as I said, I'd prefer to wait some more.</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:19 UTC</span>

<span style="font-size: 90%;">I’m in favor of merging but I can see the other point too!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:41 UTC</span>

<span style="font-size: 90%;">Other opinions?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:30:00 UTC</span>

<span style="font-size: 90%;">Really a tough one</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:30:18 UTC</span>

<span style="font-size: 90%;">no clue...</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:31:41 UTC</span>

<span style="font-size: 90%;">I don't have a strong opinion here. But we are not in a hurry here and could wait with merging...</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:32:02 UTC</span>

<span style="font-size: 90%;">I would wait for now</span>

**walter** <span style="color: grey; font-size: 90%;">19:33:40 UTC</span>

<span style="font-size: 90%;">OK</span>

**dune73** <span style="color: grey; font-size: 90%;">19:33:43 UTC</span>

<span style="font-size: 90%;">@Walter can you live with we schedule this for October?</span>

**walter** <span style="color: grey; font-size: 90%;">19:33:49 UTC</span>

<span style="font-size: 90%;">sure!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:34:02 UTC</span>

<span style="font-size: 90%;">In the meantime we can direct users to the new rule 200006 that has been merged as a comment.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:34:07 UTC</span>

<span style="font-size: 90%;">Thank you.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:34:59 UTC</span>

<span style="font-size: 90%;">Two more to go. With 1993 we are a bit at an impasse as @Walter and I could not agree on basic plugin configuration / enabling at the previous meeting and we have not talked this through between us in the meantime.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:24 UTC</span>

<span style="font-size: 90%;">I suggest @Walter and I schedule a separate meeting in August so this can then proceed and the way is clear for future plugins.</span>

**walter** <span style="color: grey; font-size: 90%;">19:36:21 UTC</span>

<span style="font-size: 90%;">OK</span>

**dune73** <span style="color: grey; font-size: 90%;">19:36:55 UTC</span>

<span style="font-size: 90%;">Anything else to add here?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:37:36 UTC</span>

<span style="font-size: 90%;">The PR has been open quite some time - I do not know how Azurit feels about it. But a release is not imminent anyways, so I hope that's OK.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:39:22 UTC</span>

<span style="font-size: 90%;">Final one: 1975: This is just a check if there is suddenly somebody who uses NextCloud/Owncloud and could see him-/herself reviewing this PR properly. This is a contributing PR but we are not able to merge since no team member has any experience or time for this.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:40:41 UTC</span>

<span style="font-size: 90%;">I see few volunteers for 1975, so let's keep this open.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:41:08 UTC</span>

<span style="font-size: 90%;">Thank you all, this has been quick, we covered a lot of PRs on top of the 11 ones that we merged in July.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:41:27 UTC</span>

<span style="font-size: 90%;">Next item on the agenda is the status of the Coraza WAF, an alternative engine to ModSec.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:41:40 UTC</span>

<span style="font-size: 90%;">_@jptosso_ is here to give us an update. Please Juan!</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:42:21 UTC</span>

<span style="font-size: 90%;">Hey, thank you _@dune73_
Well, thank you for having me here, Coraza is an actual working port for modsecurity written in golang</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:42:45 UTC</span>

<span style="font-size: 90%;">It’s been in development for a year and it’s almost production ready.</span>

**walter** <span style="color: grey; font-size: 90%;">19:42:55 UTC</span>

<span style="font-size: 90%;">very cool!</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:43:22 UTC</span>

<span style="font-size: 90%;">the architecture is similar and the APIs are already working and integrated with Caddy server</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:43:42 UTC</span>

<span style="font-size: 90%;">The idea with this project is to address some issues modsecurity team is not interested in</span>

**dune73** <span style="color: grey; font-size: 90%;">19:44:04 UTC</span>

<span style="font-size: 90%;">What do you mean by "architecture is similar"? Similar to ModSec? Or Caddy?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:44:48 UTC</span>

<span style="font-size: 90%;">to modsecurity, the APIs are similar and it works on the same principles, the main difference is Coraza uses token parsing instead of YACC</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:45:04 UTC</span>

<span style="font-size: 90%;">package main
import(
	"fmt"
	engine"github.com/jptosso/coraza-waf"
	"github.com/jptosso/coraza-waf/seclang"
)

func main() {
	// First we initialize our waf and our seclang parser
	waf := engine.NewWaf()
	parser := seclang.NewParser(waf)

	// Now we parse our rules
	parser.FromString(`SecRule REMOTE_ADDR "@rx .*" "id:1,phase:1,drop"`)

	// Then we create a transaction and assign some variables
	tx := waf.NewTransaction()
	tx.ProcessConnection("127.0.0.1", 8080, "127.0.0.1", 12345)

	tx.ProcessRequestHeaders()

	// Finally we check the transaction status
	if tx.Interrupted() {
		fmt.Println("Transaction was interrupted")
	}
}</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:45:13 UTC</span>

<span style="font-size: 90%;">this is a working sample for a Coraza transaction</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:46:22 UTC</span>

<span style="font-size: 90%;">right now Coraza is just a modsecurity implementation but the idea is to add some interesting enterprise features like
openapi support
enhanced logging (syslog and others)
antivirus native support
clustering
and more</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:46:35 UTC</span>

<span style="font-size: 90%;">[https://github.com/jptosso/coraza-waf#roadmap-long-term](https://github.com/jptosso/coraza-waf#roadmap-long-term)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:46:52 UTC</span>

<span style="font-size: 90%;">Oh, you have 113 stars already. Congratulations.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:47:11 UTC</span>

<span style="font-size: 90%;">Can you say anything about performance?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:47:22 UTC</span>

<span style="font-size: 90%;">yes, performance is of great importance</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:47:31 UTC</span>

<span style="font-size: 90%;">we are using libpcre just as modsecurity and its the main bottleneck</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:47:48 UTC</span>

<span style="font-size: 90%;">I can share an actual profiling graph</span>

**airween** <span style="color: grey; font-size: 90%;">19:48:02 UTC</span>

<span style="font-size: 90%;">and does Coraza support the libinjenction?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:48:21 UTC</span>

<span style="font-size: 90%;">yes, it’s integrated using CGO</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:48:31 UTC</span>

<span style="font-size: 90%;">I have been working on a golang port without success</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:48:59 UTC</span>

<span style="font-size: 90%;">I plan to use golang flags to compile CGO versions (with libinjection and libpcre) and without CGO (with golang implementation of libinejction and re2)</span>

**airween** <span style="color: grey; font-size: 90%;">19:49:31 UTC</span>

<span style="font-size: 90%;">is there any binary package?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:49:34 UTC</span>

<span style="font-size: 90%;">So RE2 and friends are on your roadmap (-> very important from my perspective)</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:49:54 UTC</span>

<span style="font-size: 90%;">you can use the working docker image</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:49:58 UTC</span>

<span style="font-size: 90%;">jptosso/coraza-waf</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:50:07 UTC</span>

<span style="font-size: 90%;"></span>

**jptosso** <span style="color: grey; font-size: 90%;">19:50:40 UTC</span>

<span style="font-size: 90%;">[https://medium.com/@jptosso/implementing-coraza-waf-with-docker-a55a995f055e](https://medium.com/@jptosso/implementing-coraza-waf-with-docker-a55a995f055e) here is a working wordpress implementation</span>

**dune73** <span style="color: grey; font-size: 90%;">19:51:13 UTC</span>

<span style="font-size: 90%;">PHP+Apache is the backend in this docker setup?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:51:19 UTC</span>

<span style="font-size: 90%;">yes</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:51:24 UTC</span>

<span style="font-size: 90%;">you can actually use caddy +fastcgi</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:51:31 UTC</span>

<span style="font-size: 90%;">but i believe apache is easier to explain</span>

**dune73** <span style="color: grey; font-size: 90%;">19:51:35 UTC</span>

<span style="font-size: 90%;">Cool. Something to run for real.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:51:46 UTC</span>

<span style="font-size: 90%;">I hear you are close to a v1.0 release?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:51:56 UTC</span>

<span style="font-size: 90%;">yes, so close</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:52:05 UTC</span>

<span style="font-size: 90%;">the api is almost stable, there are only some minor changes to expect</span>

**dune73** <span style="color: grey; font-size: 90%;">19:52:18 UTC</span>

<span style="font-size: 90%;">So it's like a matter of weeks?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:52:19 UTC</span>

<span style="font-size: 90%;">but they wont affect integrators, just internal functionalities</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:52:28 UTC</span>

<span style="font-size: 90%;">august is my deadline</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:52:46 UTC</span>

<span style="font-size: 90%;">with a coverage of 85%+</span>

**dune73** <span style="color: grey; font-size: 90%;">19:53:03 UTC</span>

<span style="font-size: 90%;">85% of the CRS testsuite?</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:53:14 UTC</span>

<span style="font-size: 90%;">actually coreruleset is fully supported</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:53:22 UTC</span>

<span style="font-size: 90%;">except by DDOS protections</span>

**dune73** <span style="color: grey; font-size: 90%;">19:53:33 UTC</span>

<span style="font-size: 90%;">Forget about those.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:53:41 UTC</span>

<span style="font-size: 90%;">Wow! Sounds to good to be true TBH :smile:</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:53:55 UTC</span>

<span style="font-size: 90%;">yea I havent implemented persistent collections yet</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:54:05 UTC</span>

<span style="font-size: 90%;">the dependencies required are too heavy</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:54:27 UTC</span>

<span style="font-size: 90%;">so I’m not sure if using a plugin architecture or hardcoding them</span>

**dune73** <span style="color: grey; font-size: 90%;">19:55:57 UTC</span>

<span style="font-size: 90%;">I would not add persistent collections for the time being. Few people use them and it's what makes the code so painful. CRS will outsource the DDoS stuff into a plugin soon and then we'll be free of persistent collections in the core release. I think that's all you need to support while establishing your software on the market.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:56:49 UTC</span>

<span style="font-size: 90%;">RE2 support, superior performance, small memory footprint and 100% coverage of the CRS test suite are much more important from my point of view.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:57:08 UTC</span>

<span style="font-size: 90%;">We need to push for that</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:57:28 UTC</span>

<span style="font-size: 90%;">RE2 in all our regexes</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:57:34 UTC</span>

<span style="font-size: 90%;">I have to go to bed. Good night and bye :wave:</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:58:05 UTC</span>

<span style="font-size: 90%;">I mostly agree. However, in our set up we relied heavily on the IP collection to do basic DOS filtering. I also wrote a rule to get clients to back off after producing too many failures from the backend, that rule also used collections.</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:58:34 UTC</span>

<span style="font-size: 90%;">So actually I need some help testing CRS, I have manually tested more than 1000 rules but there are 1000+ more to go
The actual tests are not compatible because they are meant for apache</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:58:43 UTC</span>

<span style="font-size: 90%;">I've used mod_evasive for thst</span>

**dune73** <span style="color: grey; font-size: 90%;">19:58:45 UTC</span>

<span style="font-size: 90%;">Bye _@franbuehler_!</span>

**jptosso** <span style="color: grey; font-size: 90%;">19:58:51 UTC</span>

<span style="font-size: 90%;">and Caddy won’t behave as apache</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:59:19 UTC</span>

<span style="font-size: 90%;">I would not expect "binary" compatibility</span>

**dune73** <span style="color: grey; font-size: 90%;">19:59:22 UTC</span>

<span style="font-size: 90%;">We should be able to help you there, I guess.</span>

**airween** <span style="color: grey; font-size: 90%;">19:59:38 UTC</span>

<span style="font-size: 90%;">I'm very happy to help in testing!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:59:39 UTC</span>

<span style="font-size: 90%;">Binary compatibility would be very nice, but would probably also need some work on our side.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:59:45 UTC</span>

<span style="font-size: 90%;">But more semantic one, were we achieve the same protection level</span>

**maxleske** <span style="color: grey; font-size: 90%;">20:00:12 UTC</span>

<span style="font-size: 90%;">Could we add a Coraza setup to the Docker test containers?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">20:00:43 UTC</span>

<span style="font-size: 90%;">We can</span>

**dune73** <span style="color: grey; font-size: 90%;">20:00:50 UTC</span>

<span style="font-size: 90%;">_@maxleske_ That's all very useful and nice to do in ModSec, but there are alternatives beyond ModSec to accomplish this, so I think it should not be a priority for _@jptosso_.</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:00:53 UTC</span>

<span style="font-size: 90%;">_@airween_ that would be awesome !</span>

**fzipitria** <span style="color: grey; font-size: 90%;">20:01:02 UTC</span>

<span style="font-size: 90%;">But we need to rely on go-ftw</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:01:23 UTC</span>

<span style="font-size: 90%;">there is a repo, its outdated: [https://github.com/jptosso/coraza-ruleset](https://github.com/jptosso/coraza-ruleset)</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:01:34 UTC</span>

<span style="font-size: 90%;">I will update it today with tools to test coraza against CRS</span>

**dune73** <span style="color: grey; font-size: 90%;">20:01:53 UTC</span>

<span style="font-size: 90%;">What needs to happen so I can run Coraza in Apache and NGINX? So without the Caddy...</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:02:12 UTC</span>

<span style="font-size: 90%;">Well there is a chance, you can actually create a new package and use CGO externs</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:02:36 UTC</span>

<span style="font-size: 90%;">but I wouldn’t recommend it, as we spoke with _@fzipitria_, modern web servers are here to stay</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:02:45 UTC</span>

<span style="font-size: 90%;">and we should potentiate them</span>

**fzipitria** <span style="color: grey; font-size: 90%;">20:03:22 UTC</span>

<span style="font-size: 90%;">The reality is that we might take time to see this working in Apache or nginx</span>

**dune73** <span style="color: grey; font-size: 90%;">20:05:50 UTC</span>

<span style="font-size: 90%;">That might be true for startups, but the venerable ones will be around many years down the road.
What does it take on a dev level to make it happen the way ModSec3 has an API and an NGINX module that works with said ModSec3 API. Can you do the same with Coraza and all it takes somebody does the work, or is this more complicated (sorry, but I am not familiar with CGO externs and other things real programmers know).</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:06:39 UTC</span>

<span style="font-size: 90%;">technically modsecurity uses externs to create it’s libraries, it’s the same principle</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:06:46 UTC</span>

<span style="font-size: 90%;">but we would have to add C code to coraza</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:06:53 UTC</span>

<span style="font-size: 90%;">in order to create “exportable headers”</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:07:32 UTC</span>

<span style="font-size: 90%;">and the golang community doesn’t like CGO, it’s kind of a taboo</span>

**dune73** <span style="color: grey; font-size: 90%;">20:08:18 UTC</span>

<span style="font-size: 90%;">Why would you have to do this? Could not the NGINX/Apache module transpose the exportable headers into a format that the native Coraza can read in GO?</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:08:46 UTC</span>

<span style="font-size: 90%;">Yes but it requires a lot of C work, I would need a lot of help</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:09:21 UTC</span>

<span style="font-size: 90%;">but it would basically be the same as libmodsecurity with similar hooks</span>

**dune73** <span style="color: grey; font-size: 90%;">20:10:18 UTC</span>

<span style="font-size: 90%;">OK, got it. I see the big amount of work - and I also see it's not useful for you to make this a priority. But it might be for somebody else.</span>

**airween** <span style="color: grey; font-size: 90%;">20:10:26 UTC</span>

<span style="font-size: 90%;">and then we could embed Coraza in any kind of HTTP server, which written in C?</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:10:52 UTC</span>

<span style="font-size: 90%;">yes, using CGO and externs</span>

**airween** <span style="color: grey; font-size: 90%;">20:11:04 UTC</span>

<span style="font-size: 90%;">sounds fine</span>

**dune73** <span style="color: grey; font-size: 90%;">20:11:32 UTC</span>

<span style="font-size: 90%;">Thank you for this status update and the docker container. This is really cool.</span>

**maxleske** <span style="color: grey; font-size: 90%;">20:12:14 UTC</span>

<span style="font-size: 90%;">:man_dancing:</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:12:24 UTC</span>

<span style="font-size: 90%;">Thank you guys</span>

**dune73** <span style="color: grey; font-size: 90%;">20:12:48 UTC</span>

<span style="font-size: 90%;">You are most welcome.</span>

**jptosso** <span style="color: grey; font-size: 90%;">20:12:50 UTC</span>

<span style="font-size: 90%;">well if you have any comment or want to contribute you can find me here in slack or write me to [jptosso@gmail.com](mailto:jptosso@gmail.com)</span>

**dune73** <span style="color: grey; font-size: 90%;">20:13:14 UTC</span>

<span style="font-size: 90%;">Thank you for joining. We're observing your progres eagerly.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:14:19 UTC</span>

<span style="font-size: 90%;">Time is moving fast. I'd like to talk a bit about our dev retreat in October and then maybe about more ideas to spend our money (OWASP kind of wants us to spend it in the year we're receiving it, so we better get going).</span>

**dune73** <span style="color: grey; font-size: 90%;">20:15:17 UTC</span>

<span style="font-size: 90%;">For the retreat, we have 4 full participants and 3 participants not the full weak, 3 tentative participants, 1 decline and 2 devs have not responded yet.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:16:33 UTC</span>

<span style="font-size: 90%;">So this comes along nicely and I take it we'll be between 6 and 10 people for most of the week. I think they have 7 or 8 rooms or so and I guess there is nothing wrong with bringing a mobile bed for a few nights to accomodate more people.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:17:20 UTC</span>

<span style="font-size: 90%;">I've started a wiki page at [https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Topics](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Topics)</span>

**dune73** <span style="color: grey; font-size: 90%;">20:18:03 UTC</span>

<span style="font-size: 90%;">If you have any idea what we could do there, please add it. It does not mean we will really do that once on site. But we will consider it together when we do the real program. So the more ideas the better.</span>

**airween** <span style="color: grey; font-size: 90%;">20:18:54 UTC</span>

<span style="font-size: 90%;">oh, looks like I can't attend for the full week. Here in .hu, where will the Autumn Holiday in schools on that day, and family wants me...</span>

**dune73** <span style="color: grey; font-size: 90%;">20:20:02 UTC</span>

<span style="font-size: 90%;">Oh, oh.</span>

**maxleske** <span style="color: grey; font-size: 90%;">20:20:08 UTC</span>

<span style="font-size: 90%;">I have to go. Thanks and good night!</span>

**dune73** <span style="color: grey; font-size: 90%;">20:20:26 UTC</span>

<span style="font-size: 90%;">Bye _@maxleske_ Thank you for participating.</span>

**airween** <span style="color: grey; font-size: 90%;">20:20:48 UTC</span>

<span style="font-size: 90%;">but I'm looking for some solution :stuck_out_tongue:</span>

**dune73** <span style="color: grey; font-size: 90%;">20:21:31 UTC</span>

<span style="font-size: 90%;">Oh, dealing with the family during holidays will be tricky. Interested in your creative solution... :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">20:22:17 UTC</span>

<span style="font-size: 90%;">That much on the dev retreat. If you do not have any questions / suggestions beyond the wiki page for now, then let's move on.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:23:40 UTC</span>

<span style="font-size: 90%;">We have a budget of about 4K on dev-on-duty. I expect the dev retreat to be 8-10K. Azurit is writing a rule exclusion package for gold sponsor Kemp and that might be another 5-7K or so.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:24:04 UTC</span>

<span style="font-size: 90%;">Under the line, we have at least 20K that we can spend on useful things that are beneficial for our project.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:25:01 UTC</span>

<span style="font-size: 90%;">As I stated earlier, I would not mind being paid something for the coordination / communication / sponsoring work, but not before we are over 50K sponsoring per year.</span>

**airween** <span style="color: grey; font-size: 90%;">20:25:17 UTC</span>

<span style="font-size: 90%;">we can or we must? I mean, can we carry to the next year?</span>

**walter** <span style="color: grey; font-size: 90%;">20:25:25 UTC</span>

<span style="font-size: 90%;">That doesn’t sound unreasonable. It is taking you a lot of effort.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:26:07 UTC</span>

<span style="font-size: 90%;">_@airween_: Let's say it's complicated and I spare you the details. Taking over too much will probably not work.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:26:30 UTC</span>

<span style="font-size: 90%;">Thanks @Walter, but let's postpone that until we have more to spare.</span>

**airween** <span style="color: grey; font-size: 90%;">20:26:31 UTC</span>

<span style="font-size: 90%;">ah, I see</span>

**dune73** <span style="color: grey; font-size: 90%;">20:27:38 UTC</span>

<span style="font-size: 90%;">One thing that works nicely is the dev-on-duty and I was wondering what you guys would think about expanding it a bit and making it 200 USD per week. Like covering Twitter hashtags #ModSecurity #CRS3 #CoreRuleSet too?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:28:13 UTC</span>

<span style="font-size: 90%;">Azurit and Franbuehler have left already and they are engaged a lot as dev-on-duty, so we will obviously not take any decisions, but let's hear what you think?</span>

**walter** <span style="color: grey; font-size: 90%;">20:28:43 UTC</span>

<span style="font-size: 90%;">sounds good to me!</span>

**dune73** <span style="color: grey; font-size: 90%;">20:29:44 UTC</span>

<span style="font-size: 90%;">For me it's a way that serves the community and it allows a CRS dev to make some money aside. And if it's easy getting that money because there is actually very little work, then that's a benefit of being a CRS developer, I think. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">20:31:46 UTC</span>

<span style="font-size: 90%;">We could also pass on some money to other OWASP projects and become more popular within OWASP that way. Like the "CRS grant for promising new OWASP projects" of 2K USD per year. (But that's probably a lot of hassle for a jury and complicated to coordinate with HQ).</span>

**walter** <span style="color: grey; font-size: 90%;">20:33:17 UTC</span>

<span style="font-size: 90%;">yeah, but preferably projects related to CRS…</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:33:40 UTC</span>

<span style="font-size: 90%;">If there are experienced Devs with time available, could some money be used to pay for development time for new features/rule categories?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:34:13 UTC</span>

<span style="font-size: 90%;">Another thing I have been discussing with Walter and Airween is a potential solution to the fake JSON that ModSec is writing. As you probably know, the ModSec alert message is taken as is and wrapped into JSON. People will then have to parse this themselves for their reports and everybody tries to reinvent the wheel.
I do not see Trustwave solving this anytime soon, but it's more and more a blocker for CRS adoption when I talk to customers / potential enterprise users.</span>

**walter** <span style="color: grey; font-size: 90%;">20:34:17 UTC</span>

<span style="font-size: 90%;">maybe we could even have a red team try to evade our protections</span>

**dune73** <span style="color: grey; font-size: 90%;">20:34:37 UTC</span>

<span style="font-size: 90%;">Commercial solutions of course come with great reporting features ...</span>

**dune73** <span style="color: grey; font-size: 90%;">20:34:54 UTC</span>

<span style="font-size: 90%;">A CRS bug bounty program sounds like a plan, yes!</span>

**walter** <span style="color: grey; font-size: 90%;">20:35:14 UTC</span>

<span style="font-size: 90%;">I feel we get very little input from breakers</span>

**walter** <span style="color: grey; font-size: 90%;">20:35:22 UTC</span>

<span style="font-size: 90%;">I guess they would rather keep their exploits to themselves…</span>

**walter** <span style="color: grey; font-size: 90%;">20:35:52 UTC</span>

<span style="font-size: 90%;">a bug bounty could solve that!</span>

**dune73** <span style="color: grey; font-size: 90%;">20:35:53 UTC</span>

<span style="font-size: 90%;">Or we pay somebody to set up a real demo site so the breakers get something to grind their teeth into.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:36:39 UTC</span>

<span style="font-size: 90%;">Some might want to keep them to themselves, but bug disclosure can be pretty scary often resulting in people threatening to sue you. Participation in a bug bounty programme gives people a safe way of disclosing</span>

**dune73** <span style="color: grey; font-size: 90%;">20:36:57 UTC</span>

<span style="font-size: 90%;">_@Paul Beckett_ Payment for generic rule development is certainly also an option. But I am somewhat afraid it kills the nature of a volunteer driven project. So I have a tendency to push for auxilliary projects that do not kill our incentives.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:37:28 UTC</span>

<span style="font-size: 90%;">Yes, disclosure policy or a bug bounty could be a way forward.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:38:05 UTC</span>

<span style="font-size: 90%;">As it happens, I am on very good terms with 2 bug bounty companies... I might be able to set up something with a profitable price tag.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:39:05 UTC</span>

<span style="font-size: 90%;">For the record: _@csanders_ has created a CRS demo site. But it stayed a proof of concept and it's not production ready.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:39:54 UTC</span>

<span style="font-size: 90%;">Do you have more ideas?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:41:06 UTC</span>

<span style="font-size: 90%;">For the JSON logging problem: Kemp is thinking about developing this themselves and using it as a unique selling point for their platform. I think that would make a lot of sense. But they told me they would also welcome somebody else pushing a solution they could re-use. But we ought to make up our mind in the next few weeks.</span>

**xanadu** <span style="color: grey; font-size: 90%;">20:43:09 UTC</span>

<span style="font-size: 90%;">How much would it cost to get the CRS fully audited? Or would that not be practical/worthwhile?</span>

**airween** <span style="color: grey; font-size: 90%;">20:43:11 UTC</span>

<span style="font-size: 90%;">in case of full native JSON log output, how do you imagine it? I mean does it need to keep the limit? (1131 byte)</span>

**dune73** <span style="color: grey; font-size: 90%;">20:43:28 UTC</span>

<span style="font-size: 90%;">Money is always a bit a tricky topic. Would you generally be OK if Walter and I talk this all through, consulting individual project members depending on the subject and move forward with spending projects?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:44:00 UTC</span>

<span style="font-size: 90%;">_@xanadu_ I have no f**ing clue. But we could try and get into the EU auditing program. That would be neat.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:45:04 UTC</span>

<span style="font-size: 90%;">Not sure if this is helpful... And realise it's a generic  modsec 'feature' not CRS, but for enterprise use one of the biggest barriers seems to be logging and log visualisation. Are there any projects that address either of these... Which could use funding?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:45:11 UTC</span>

<span style="font-size: 90%;">_@airween_: I'd say a best effort would be enough. JSON would mean you lose some information, but at least it's JSON. Or we do it outside ModSec and we can go beyond 1131 perhaps. Such a project would need a deep discussion on the goals.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:46:18 UTC</span>

<span style="font-size: 90%;">_@Paul Beckett_ Solving the JSON issue would be a basic building block to allow for better log integration and consequently reporting and visualisation afterwards. But when you can't even get the rule ID in a simple JSON format, that it's kind of moot.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:49:27 UTC</span>

<span style="font-size: 90%;">Repeating my question: Would you generally be OK if Walter and I talk this all through, consulting individual project members depending on the subject and move forward with spending projects?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:49:45 UTC</span>

<span style="font-size: 90%;">I do not want to push this down your throat, but September and afterwards December is close. :slightly_smiling_face:</span>

**airween** <span style="color: grey; font-size: 90%;">20:51:09 UTC</span>

<span style="font-size: 90%;">agree</span>

**walter** <span style="color: grey; font-size: 90%;">20:52:26 UTC</span>

<span style="font-size: 90%;">OK :slightly_smiling_face: no objections…</span>

**walter** <span style="color: grey; font-size: 90%;">20:53:43 UTC</span>

<span style="font-size: 90%;">I guess everybody is almost asleepnow</span>

**walter** <span style="color: grey; font-size: 90%;">20:53:45 UTC</span>

<span style="font-size: 90%;">I surely am</span>

**walter** <span style="color: grey; font-size: 90%;">20:53:55 UTC</span>

<span style="font-size: 90%;">shall we call it a day?</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:54:39 UTC</span>

<span style="font-size: 90%;">My thumbs up was meant to indicate agreement with _@dune73_ spending suggestion</span>

**dune73** <span style="color: grey; font-size: 90%;">20:54:57 UTC</span>

<span style="font-size: 90%;">Yes, let's close this. Thank you all for participating! It's been fun seeing you all again!</span>

**emphazer** <span style="color: grey; font-size: 90%;">20:55:08 UTC</span>

<span style="font-size: 90%;">I wish everybody a good night</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:55:15 UTC</span>

<span style="font-size: 90%;">Good night everyone</span>

**xanadu** <span style="color: grey; font-size: 90%;">20:55:24 UTC</span>

<span style="font-size: 90%;">Night!</span>

**walter** <span style="color: grey; font-size: 90%;">20:55:32 UTC</span>

<span style="font-size: 90%;">see you in two weeks for the issues chat. I’ve reserved some time for working on my issues so hopefully I will have some good news</span>

**airween** <span style="color: grey; font-size: 90%;">20:56:49 UTC</span>

<span style="font-size: 90%;">good night!</span>

**walter** <span style="color: grey; font-size: 90%;">20:56:53 UTC</span>

<span style="font-size: 90%;">bye bye!</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">21:03:18 UTC</span>

<span style="font-size: 90%;">Re: earlier comments about spending money, supporting other OWASP projects and testing rule evasion... I wonder whether we could get any join up with the ZAP project/community.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">21:03:43 UTC</span>

<span style="font-size: 90%;">:wave:</span>

### Thu, Aug 5th, 2021

**dune73** <span style="color: grey; font-size: 90%;">09:01:10 UTC</span>

<span style="font-size: 90%;">I think there might be something in for us here: [https://twitter.com/albinowax/status/1422864564622958596](https://twitter.com/albinowax/status/1422864564622958596)</span>

**dune73** <span style="color: grey; font-size: 90%;">09:01:29 UTC</span>

<span style="font-size: 90%;">I do not have much time, but could somebody watch this in time and report back?</span>

**Christian Treutler** <span style="color: grey; font-size: 90%;">11:01:11 UTC</span>

<span style="font-size: 90%;">Hallo everyone. Question (sorry if this a repeat): A lot of security scanners are sending XSS in the URL attack vectors. The default CRS does not really catch those. Is there a reason this is not covered? Too many FPs maybe?</span>

**dune73** <span style="color: grey; font-size: 90%;">11:44:12 UTC</span>

<span style="font-size: 90%;">_@Christian Treutler_ You may want to chime in here: [https://github.com/coreruleset/coreruleset/issues/2170](https://github.com/coreruleset/coreruleset/issues/2170)</span>

**dune73** <span style="color: grey; font-size: 90%;">11:44:31 UTC</span>

<span style="font-size: 90%;">This is what you are referring to, is not it?</span>

**Christian Treutler** <span style="color: grey; font-size: 90%;">11:54:47 UTC</span>

<span style="font-size: 90%;">_@dune73_ Coincidence? :thinking_face: Thanks. I will review the ticket.</span>

**Oliver Sild** <span style="color: grey; font-size: 90%;">12:51:18 UTC</span>

<span style="font-size: 90%;">_@Oliver Sild_ has joined the channel</span>

### Fri, Aug 6th, 2021

**dune73** <span style="color: grey; font-size: 90%;">08:38:11 UTC</span>

<span style="font-size: 90%;">Writeup on Kettle's presentation yesterday: [https://portswigger.net/research/http2](https://portswigger.net/research/http2)</span>

### Sun, Aug 8th, 2021

**kasraorko** <span style="color: grey; font-size: 90%;">14:06:38 UTC</span>

<span style="font-size: 90%;">_@kasraorko_ has joined the channel</span>

**kasraorko** <span style="color: grey; font-size: 90%;">14:21:07 UTC</span>

<span style="font-size: 90%;">Hi all,
Having trouble for attack detection when requests are using gRPC(protobuf) ( specifically, I mean request body payload)
Does CRS cover these kinds of requests? any idea how I can still using CRS without missing attacks that are happening in the request body of post requests?
I'm using CRS(3.3.2), Modsec2.9 on Apache</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:51:30 UTC</span>

<span style="font-size: 90%;">gRPC is a binary protocol. There is no support for decoding it using modsecurity.</span>

##### Mon, Aug 9th, 2021

↳ **kasraorko** <span style="color: grey; font-size: 90%;">11:44:41 UTC</span>

<span style="font-size: 90%;">Actually, I intercepted the requests and I could decode payloads with base64 and see my inputs.
gRPC uses Protocol Buffer I see it uses binary for its template(key and structure) on top of HTTP/2 and that's why it is much faster than JSON for getting proccessed but the values
can be decoded.</span>

**azurIt** <span style="color: grey; font-size: 90%;">09:33:41 UTC</span>

<span style="font-size: 90%;">Maybe using Lua.</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:06:11 UTC</span>

<span style="font-size: 90%;">Using Lua would be one option, yes but I had to find a solution soon and couldn't put time for writing Lua script for it.

I just found out I can actually see my inputs by decoding the payload of protobuf using base64 decoder:
Changing the CRS rules to use the base64 transformation was not a good idea at all because I lost other attacks on the other parts of the request(like headers)!

Here is the solution I chose:
I wrote this rule and put it in RULES-BEFORE-CRS.conf file
 ( with protobuff ARGS that are part of POST doesn't work because it is not nicely formatted query parameter so I had to use REQUEST_BODY and create a new var)
SecRule REQUEST_BODY "@unconditionalMatch" \
id:3000,phase:2,pass,nolog,t:none,t:base64DecodeExt,setvar:TX.REQ_BODY_DECODED=%{MATCHED_VAR}

and I substituted all rules that have ARGS on their VARIABLE part with TX:REQ_BODY_DECODED|ARGS
which covers all rules that are inspecting query parameters (133 rules)

and It works I don't know if it is a complete work around but before this, all attacks on the payload were missed.

I would appreciate any other Idea or Improvement about this :slightly_smiling_face:</span>

**azurIt** <span style="color: grey; font-size: 90%;">09:34:30 UTC</span>

<span style="font-size: 90%;">Is gRPC something which is widely used?</span>

**kasraorko** <span style="color: grey; font-size: 90%;">11:44:41 UTC</span>

<span style="font-size: 90%;">Actually, I intercepted the requests and I could decode payloads with base64 and see my inputs.
gRPC uses Protocol Buffer I see it uses binary for its template(key and structure) on top of HTTP/2 and that's why it is much faster than JSON for getting proccessed but the values
can be decoded.</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">11:44:41 UTC</span>

<span style="font-size: 90%;">Actually, I intercepted the requests and I could decode payloads with base64 and see my inputs.
gRPC uses Protocol Buffer I see it uses binary for its template(key and structure) on top of HTTP/2 and that's why it is much faster than JSON for getting proccessed but the values
can be decoded.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">11:50:35 UTC</span>

<span style="font-size: 90%;">Yes, but it depends highly on your implementation</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:05:32 UTC</span>

<span style="font-size: 90%;">Which Content-Type is set for gRPC requests?</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:09:07 UTC</span>

<span style="font-size: 90%;">Content-Type: application/grpc-web-text</span>

**kasraorko** <span style="color: grey; font-size: 90%;">12:06:11 UTC</span>

<span style="font-size: 90%;">Using Lua would be one option, yes but I had to find a solution soon and couldn't put time for writing Lua script for it.

I just found out I can actually see my inputs by decoding the payload of protobuf using base64 decoder:
Changing the CRS rules to use the base64 transformation was not a good idea at all because I lost other attacks on the other parts of the request(like headers)!

Here is the solution I chose:
I wrote this rule and put it in RULES-BEFORE-CRS.conf file
 ( with protobuff ARGS that are part of POST doesn't work because it is not nicely formatted query parameter so I had to use REQUEST_BODY and create a new var)
SecRule REQUEST_BODY "@unconditionalMatch" \
id:3000,phase:2,pass,nolog,t:none,t:base64DecodeExt,setvar:TX.REQ_BODY_DECODED=%{MATCHED_VAR}

and I substituted all rules that have ARGS on their VARIABLE part with TX:REQ_BODY_DECODED|ARGS
which covers all rules that are inspecting query parameters (133 rules)

and It works I don't know if it is a complete work around but before this, all attacks on the payload were missed.

I would appreciate any other Idea or Improvement about this :slightly_smiling_face:</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:06:11 UTC</span>

<span style="font-size: 90%;">Using Lua would be one option, yes but I had to find a solution soon and couldn't put time for writing Lua script for it.

I just found out I can actually see my inputs by decoding the payload of protobuf using base64 decoder:
Changing the CRS rules to use the base64 transformation was not a good idea at all because I lost other attacks on the other parts of the request(like headers)!

Here is the solution I chose:
I wrote this rule and put it in RULES-BEFORE-CRS.conf file
 ( with protobuff ARGS that are part of POST doesn't work because it is not nicely formatted query parameter so I had to use REQUEST_BODY and create a new var)
SecRule REQUEST_BODY "@unconditionalMatch" \
id:3000,phase:2,pass,nolog,t:none,t:base64DecodeExt,setvar:TX.REQ_BODY_DECODED=%{MATCHED_VAR}

and I substituted all rules that have ARGS on their VARIABLE part with TX:REQ_BODY_DECODED|ARGS
which covers all rules that are inspecting query parameters (133 rules)

and It works I don't know if it is a complete work around but before this, all attacks on the payload were missed.

I would appreciate any other Idea or Improvement about this :slightly_smiling_face:</span>

**kasraorko** <span style="color: grey; font-size: 90%;">12:09:07 UTC</span>

<span style="font-size: 90%;">Content-Type: application/grpc-web-text</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:09:07 UTC</span>

<span style="font-size: 90%;">Content-Type: application/grpc-web-text</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:19:18 UTC</span>

<span style="font-size: 90%;">Match it against Content-Type so you are not setting it to every request:
SecRule REQUEST_HEADERS:Content-Type "@streq application/grpc-web-text" \
    "id:3000,\
    phase:2,\
    pass,'
    nolog,\
    t:none,t:base64DecodeExt,\
    setvar:TX.REQ_BODY_DECODED=%{MATCHED_VAR}"</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:23:56 UTC</span>

<span style="font-size: 90%;">Thanks
all of the POST requests are sent to the Backend API so no other matches for it
but you are right I will fix this :wink:</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:22:32 UTC</span>

<span style="font-size: 90%;">Also, to update target, use SecRuleUpdateTargetById , for example:
SecRuleUpdateTargetById 941120 TX.REQ_BODY_DECODED

one line per ID. Put it after CRS, for example into RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:24:44 UTC</span>

<span style="font-size: 90%;">Or your changes gets replaced after next update of CRS.</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:28:31 UTC</span>

<span style="font-size: 90%;">I didn't consider it
thanks _@azurIt_ :pray:</span>

↳ **airween** <span style="color: grey; font-size: 90%;">21:05:08 UTC</span>

<span style="font-size: 90%;">you should use [msc_pyparser](https://github.com/digitalwave/msc_pyparser) - it's would be very useful for these purposes</span>

**airween** <span style="color: grey; font-size: 90%;">21:05:08 UTC</span>

<span style="font-size: 90%;">you should use [msc_pyparser](https://github.com/digitalwave/msc_pyparser) - it's would be very useful for these purposes</span>

↳ **kasraorko** <span style="color: grey; font-size: 90%;">12:28:31 UTC</span>

<span style="font-size: 90%;">I didn't consider it
thanks _@azurIt_ :pray:</span>

↳ **airween** <span style="color: grey; font-size: 90%;">21:05:08 UTC</span>

<span style="font-size: 90%;">you should use [msc_pyparser](https://github.com/digitalwave/msc_pyparser) - it's would be very useful for these purposes</span>

### Thu, Aug 12th, 2021

**Leandro Magnabosco** <span style="color: grey; font-size: 90%;">00:07:05 UTC</span>

<span style="font-size: 90%;">_@Leandro Magnabosco_ has joined the channel</span>

**dune73** <span style="color: grey; font-size: 90%;">10:07:47 UTC</span>

<span style="font-size: 90%;">Published a new version of my [#ModSecurity](https://twitter.com/hashtag/ModSecurity?src=hashtag_click) rulereport script that creates rule exclusions for you. It's the tool that allows you to tune false positives without being a ModSecurity /
[@coreruleset](https://twitter.com/CoreRuleSet) expert. [https://www.netnea.com/cms/2021/08/12/rule-exclusion-script-on-steroids/](https://www.netnea.com/cms/2021/08/12/rule-exclusion-script-on-steroids/)</span>

**dune73** <span style="color: grey; font-size: 90%;">10:10:15 UTC</span>

<span style="font-size: 90%;">Retweet welcome: [https://twitter.com/ChrFolini/status/1425760759754133506](https://twitter.com/ChrFolini/status/1425760759754133506)</span>

### Mon, Aug 16th, 2021

**dune73** <span style="color: grey; font-size: 90%;">12:31:05 UTC</span>

<span style="font-size: 90%;">Here is the agenda for tonight's issue chat. I am moving to fill the slots now. Feel free to add your favorite issues.</span>

**dune73** <span style="color: grey; font-size: 90%;">12:31:07 UTC</span>

<span style="font-size: 90%;">[https://github.com/coreruleset/coreruleset/issues/2169](https://github.com/coreruleset/coreruleset/issues/2169)</span>

**xanadu** <span style="color: grey; font-size: 90%;">13:30:40 UTC</span>

<span style="font-size: 90%;">Can we add [https://github.com/coreruleset/coreruleset/issues/2140](https://github.com/coreruleset/coreruleset/issues/2140) to the list of issues to discuss this evening, please?</span>

**dune73** <span style="color: grey; font-size: 90%;">13:37:15 UTC</span>

<span style="font-size: 90%;">Of course. Thanks _@xanadu_
You'll be there too?</span>

**xanadu** <span style="color: grey; font-size: 90%;">14:24:52 UTC</span>

<span style="font-size: 90%;">Yep</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:23:36 UTC</span>

<span style="font-size: 90%;">Are the images from modsecurity-crs-docker designed specifically to be used as reverse proxies? I've tried both the Apache and nginx images and they get stuck in a loop as they try to proxy to themselves</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:24:00 UTC</span>

<span style="font-size: 90%;">I usually just test using a VM (and 'embedded mode' ModSecurity), but the Docker images seem useful (if I can make them work :slightly_smiling_face:)</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:42:36 UTC</span>

<span style="font-size: 90%;">Just use the docker-compose</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:43:08 UTC</span>

<span style="font-size: 90%;">We use those exact images for testing the CRS :slightly_smiling_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:43:24 UTC</span>

<span style="font-size: 90%;">You might want to change the BACKEND</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:44:38 UTC</span>

<span style="font-size: 90%;">Take a look on how is being used here: [https://github.com/coreruleset/coreruleset/blob/v3.4/dev/tests/docker-compose.yml](https://github.com/coreruleset/coreruleset/blob/v3.4/dev/tests/docker-compose.yml)</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:50:10 UTC</span>

<span style="font-size: 90%;">Ahh, that makes more sense. Thanks!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:21:21 UTC</span>

<span style="font-size: 90%;">Ten minutes to our monthly issue chat.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:31:50 UTC</span>

<span style="font-size: 90%;">Hello, hello, it's time for our issue chat. Who's around?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:32:24 UTC</span>

<span style="font-size: 90%;">Hello</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:32:30 UTC</span>

<span style="font-size: 90%;">Good evening. I'm on holiday, but keeping an eye on chat via phone</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:32:46 UTC</span>

<span style="font-size: 90%;">Hi</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:33:01 UTC</span>

<span style="font-size: 90%;">Hello</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:21 UTC</span>

<span style="font-size: 90%;">Hi there, good to see you all!</span>

**walter** <span style="color: grey; font-size: 90%;">18:33:32 UTC</span>

<span style="font-size: 90%;">hello!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:36 UTC</span>

<span style="font-size: 90%;">You still hiking _@Paul Beckett_?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:42 UTC</span>

<span style="font-size: 90%;">Hi _@walter_!</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:34:40 UTC</span>

<span style="font-size: 90%;">Not hiking in Peak District. Paddle boarding around Broads, although did walk over thirteen miles of the Norfolk Coastal Path yesterday</span>

**dune73** <span style="color: grey; font-size: 90%;">18:36:30 UTC</span>

<span style="font-size: 90%;">People do these paddle boards a lot on the Aare river from our village to Bern. 2-3 hours. Must be fun.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:21 UTC</span>

<span style="font-size: 90%;">I have looked through last months issues, and litterally all 8 issues we talked about are still open (1-2 saw some action today and can be closed I guess). So I rescheduled them all and added 2 new ones. But that also means that there are new issues that came in since the last issue chat that do not fit our schedule.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:50 UTC</span>

<span style="font-size: 90%;">Please see the agenda at:
[https://github.com/coreruleset/coreruleset/issues/2169](https://github.com/coreruleset/coreruleset/issues/2169)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:40:55 UTC</span>

<span style="font-size: 90%;">We used to be down to 23 open issues and it's 33 open ones again. This is to say, that are not very good at closing issues these days. It might be Summer, but we need to improve the rate again.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:39 UTC</span>

<span style="font-size: 90%;">The thing that could be different might be that I let it slide myself as well. I've been quite active pushing issues along in Spring, but the last 2 months or so I've been busy on other projects. On the bright side, an important time eater comes to an end on Wednesday. So I hope that I will be better at keeping track of the open issues again.</span>

**walter** <span style="color: grey; font-size: 90%;">18:43:16 UTC</span>

<span style="font-size: 90%;">yes. due to summer and other co-founders away I am basically swamped with work. hopefully next week, they will be back and I will have some more time, like in the weekends…</span>

**dune73** <span style="color: grey; font-size: 90%;">18:44:18 UTC</span>

<span style="font-size: 90%;">Don't overwork yourself, though. Health is important!</span>

**walter** <span style="color: grey; font-size: 90%;">18:45:14 UTC</span>

<span style="font-size: 90%;">yeah, I try to keep the weekends free, but then there was the Olympics. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:46:40 UTC</span>

<span style="font-size: 90%;">The Olympics were surprisingly interesting. Did not watch track and field for many years, but then they grabbed me hard this time. The suspense, the races, great stuff (also because Switzerland seems to become a top female sprinting nation with 2 athletes in the 100m final).</span>

**walter** <span style="color: grey; font-size: 90%;">18:46:52 UTC</span>

<span style="font-size: 90%;">same here!</span>

**walter** <span style="color: grey; font-size: 90%;">18:47:14 UTC</span>

<span style="font-size: 90%;">my girlfriend is a real fan and she stayed up to 6am all day, then 8am I could take over the stick</span>

**walter** <span style="color: grey; font-size: 90%;">18:48:13 UTC</span>

<span style="font-size: 90%;">let’s get rolling!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:22 UTC</span>

<span style="font-size: 90%;">Yeah.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:56 UTC</span>

<span style="font-size: 90%;">So [#2162](https://github.com/coreruleset/coreruleset/issues/#2162) is our first one.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:07 UTC</span>

<span style="font-size: 90%;">A new FP. What do you think of my assessment?</span>

**walter** <span style="color: grey; font-size: 90%;">18:50:20 UTC</span>

<span style="font-size: 90%;">I still think this rule detects this string quite as designed.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:50:49 UTC</span>

<span style="font-size: 90%;">Reporter also asks "why not just look for angled brackets?" Do we just close or do we want to respond to that followup question?</span>

**walter** <span style="color: grey; font-size: 90%;">18:51:01 UTC</span>

<span style="font-size: 90%;"><style type=css> could import some CSS styling, making “Pay now” buttons appear with evil actions</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:20 UTC</span>

<span style="font-size: 90%;">Think so too.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:05 UTC</span>

<span style="font-size: 90%;">In general, HTML input needs to be excluded with a custom rule. There is simply too much evilness in it and there’s no way CRS is going to accept it.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:30 UTC</span>

<span style="font-size: 90%;">We could weaken our defenses a bit, but still we wouldn’t attain the goal of making CRS work well with HTML.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:53:00 UTC</span>

<span style="font-size: 90%;">I agree wholeheartedly. Could you write this up and close the issue, please?</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:07 UTC</span>

<span style="font-size: 90%;">OK</span>

**dune73** <span style="color: grey; font-size: 90%;">18:53:46 UTC</span>

<span style="font-size: 90%;">Thank you.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:54:31 UTC</span>

<span style="font-size: 90%;">Just pointing out that that is the rule that we're looking at because of ReDOS</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:54:43 UTC</span>

<span style="font-size: 90%;">(hi everyone :slightly_smiling_face: )</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:58 UTC</span>

<span style="font-size: 90%;">Hi Max!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:24 UTC</span>

<span style="font-size: 90%;">You're talking of 941140, _@maxleske_?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:43 UTC</span>

<span style="font-size: 90%;">Does this interfere with the problem of the reporter or is it just a coincidence?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:57:26 UTC</span>

<span style="font-size: 90%;">_@walter_ has closed this in the meantime. So anyways, let's move to [#2167](https://github.com/coreruleset/coreruleset/issues/#2167).
2167 is another FP, this time on a WP plugin. Submitter did not post his logs so far. I suggest we add the "need info" label and if it's not coming, we close in a couple of days / weeks.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:57:40 UTC</span>

<span style="font-size: 90%;">Coincidence.</span>

**walter** <span style="color: grey; font-size: 90%;">18:59:36 UTC</span>

<span style="font-size: 90%;">It seems that elementor is trying to PUT to a wp-json url. Elementor is becoming a more and more popular “Site builder” plugin for WordPress that basically allows users to create very good looking complex pages with minimal administrator effort. I would not be against including support for it in the package.</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:23 UTC</span>

<span style="font-size: 90%;">We’re using it ourselves on a few pilot projects now, so I might as well contribute anything I find to CRS.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:00:52 UTC</span>

<span style="font-size: 90%;">Sounds cool. So we keep this open and you try to work with what you are getting here as well as your own findings?</span>

**walter** <span style="color: grey; font-size: 90%;">19:01:16 UTC</span>

<span style="font-size: 90%;">I could expand the WordPress package to include Elementor if you agree on this increase of scope. Sounds like not too much work for me.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:41 UTC</span>

<span style="font-size: 90%;">I'm personally in favour of such an increase, yes.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:45 UTC</span>

<span style="font-size: 90%;">Other opinions?</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:01:47 UTC</span>

<span style="font-size: 90%;">I think it's a good idea, we should add more popular plugins/themes.</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:02:18 UTC</span>

<span style="font-size: 90%;">No one is using vanilla WordPress.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:02:45 UTC</span>

<span style="font-size: 90%;">So I'm going to assign _@walter_ then.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:04:43 UTC</span>

<span style="font-size: 90%;">:+1:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:05:38 UTC</span>

<span style="font-size: 90%;">[#2150](https://github.com/coreruleset/coreruleset/issues/#2150) has been discussed last month. In the meantime we concluded, that we would accept a PR that implements a rule exclusion on /viewtopic.php. OK with you?</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:07:24 UTC</span>

<span style="font-size: 90%;">Ok with me. :slightly_smiling_face:</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:07:58 UTC</span>

<span style="font-size: 90%;">I agree</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:03 UTC</span>

<span style="font-size: 90%;">Thanks.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:10 UTC</span>

<span style="font-size: 90%;">Let's move on then.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:18 UTC</span>

<span style="font-size: 90%;">[#2142](https://github.com/coreruleset/coreruleset/issues/#2142) is another WP FP. We had a suggestion by lifeforms who "owns" this ticket. The reporter responded with a longer list of REs. Do we accept a PR with this, or what is our plan here?</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:05 UTC</span>

<span style="font-size: 90%;">I don’t agree with the approach of the submitter</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:16 UTC</span>

<span style="font-size: 90%;">he is turning off a lot of rules on the whole WordPress panel at once…</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:43 UTC</span>

<span style="font-size: 90%;">and there is little justification for them provided in audit logs…</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:57 UTC</span>

<span style="font-size: 90%;">I’m fine with the original proposal revived by theMiddleBlue…</span>

**dune73** <span style="color: grey; font-size: 90%;">19:10:37 UTC</span>

<span style="font-size: 90%;">I like that better as well. I suggest we stick to that, run the PR and close the issue. If he insists on the other REs, we need to see logs to back it up.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:58 UTC</span>

<span style="font-size: 90%;">Written this into the issue.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:16 UTC</span>

<span style="font-size: 90%;">In [#2140](https://github.com/coreruleset/coreruleset/issues/#2140), we have _@fzipitria_ and _@xanadu_ who are quite active. Felipe now volunteers to write more tests after the source of the problem seems to have been identified and a solution proposed. We need to make sure this works on ModSec2 and also ModSec3 here.</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:14:56 UTC</span>

<span style="font-size: 90%;">I plan to test on both ModSecurity 2 and libmodsecurity, to make sure my theory is correct…</span>

**walter** <span style="color: grey; font-size: 90%;">19:15:15 UTC</span>

<span style="font-size: 90%;">this is an important issue</span>

**walter** <span style="color: grey; font-size: 90%;">19:15:53 UTC</span>

<span style="font-size: 90%;">we could have found it in tests…</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:16:12 UTC</span>

<span style="font-size: 90%;">If the problem is because of how something like [\\/] is treated by Apache vs libmodsecurity, I was wondering if there might be other instances of this in the CRS?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:16:19 UTC</span>

<span style="font-size: 90%;">I haven't looked yet</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:17:12 UTC</span>

<span style="font-size: 90%;">Good question</span>

**walter** <span style="color: grey; font-size: 90%;">19:18:08 UTC</span>

<span style="font-size: 90%;">ack -Q '[\\/]'
rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf
85:SecRule REQUEST_URI|ARGS|REQUEST_HEADERS|!REQUEST_HEADERS:Referer|XML:/* "@rx (?:(?:^|[\\/])\.\.[\\/]|[\\/]\.\.(?:[\\/]|$))" \</span>

**walter** <span style="color: grey; font-size: 90%;">19:18:14 UTC</span>

<span style="font-size: 90%;">ack says it’s only used in this rule :slightly_smiling_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:18:46 UTC</span>

<span style="font-size: 90%;">Yeah, found the same using silver search</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:17 UTC</span>

<span style="font-size: 90%;">I'm impressed, guys. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:48 UTC</span>

<span style="font-size: 90%;">OK, so we have this covered and the issue is assigned to Andrew and Felipe?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:21:00 UTC</span>

<span style="font-size: 90%;">But that's very specific, isn't it? There could be a class like [x\\/y]</span>

**dune73** <span style="color: grey; font-size: 90%;">19:21:06 UTC</span>

<span style="font-size: 90%;">I think there is a new feature on GH that lets us assign issues to people without them having commit rights (-> redXanadu)</span>

**walter** <span style="color: grey; font-size: 90%;">19:21:16 UTC</span>

<span style="font-size: 90%;">true</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:21:38 UTC</span>

<span style="font-size: 90%;">We should look through matches for \\/</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:22:08 UTC</span>

<span style="font-size: 90%;">Same (I mean it only matches that one only)</span>

**walter** <span style="color: grey; font-size: 90%;">19:22:09 UTC</span>

<span style="font-size: 90%;">seems we’re clear for those either</span>

**walter** <span style="color: grey; font-size: 90%;">19:22:42 UTC</span>

<span style="font-size: 90%;">is /\\ safe? there’s a lot of those</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:23:24 UTC</span>

<span style="font-size: 90%;">But most are /\\\\</span>

**walter** <span style="color: grey; font-size: 90%;">19:23:55 UTC</span>

<span style="font-size: 90%;">yes that’s true!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:24:09 UTC</span>

<span style="font-size: 90%;">I would say all are</span>

**walter** <span style="color: grey; font-size: 90%;">19:24:21 UTC</span>

<span style="font-size: 90%;">seems.. good.. to me…</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:24:35 UTC</span>

<span style="font-size: 90%;">ok :wink:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:59 UTC</span>

<span style="font-size: 90%;">Cool. Thanks. So we can move on?</span>

**walter** <span style="color: grey; font-size: 90%;">19:25:53 UTC</span>

<span style="font-size: 90%;">yes!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:18 UTC</span>

<span style="font-size: 90%;">[#2139](https://github.com/coreruleset/coreruleset/issues/#2139) just waits for a PR to move the ctl statement to the last chained rule. Any takers?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:26:27 UTC</span>

<span style="font-size: 90%;">Should I write a PR?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:39 UTC</span>

<span style="font-size: 90%;">For 2139? Very welcome.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:26:45 UTC</span>

<span style="font-size: 90%;">yes</span>

**walter** <span style="color: grey; font-size: 90%;">19:27:10 UTC</span>

<span style="font-size: 90%;">looks good</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:51 UTC</span>

<span style="font-size: 90%;">Thanks.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:58 UTC</span>

<span style="font-size: 90%;">[#2135](https://github.com/coreruleset/coreruleset/issues/#2135) We have a hard time coming up with a RE or change or the regex for "&ping pong" and other variants of table tennis. _@franbuehler_ and I are inclined to close this.</span>

**walter** <span style="color: grey; font-size: 90%;">19:28:48 UTC</span>

<span style="font-size: 90%;">yeah, I am also afraid it this hard… unless we explicitly ignore “Ping pong” …</span>

**walter** <span style="color: grey; font-size: 90%;">19:28:59 UTC</span>

<span style="font-size: 90%;">after all, who has a host named pong?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:18 UTC</span>

<span style="font-size: 90%;">It could open a bypass, though unless we really pay attention.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:43 UTC</span>

<span style="font-size: 90%;">And I would hate to chain a "not ping pong" rule.</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:59 UTC</span>

<span style="font-size: 90%;">I think it is kind of hilarious but maybe not the best spent effort</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:30:08 UTC</span>

<span style="font-size: 90%;">When this was last discussed I think someone pointed out that Windows ping accepted multiple parameters</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:34 UTC</span>

<span style="font-size: 90%;">Yes, absolutely. It's super hard to deny something, but allow a single variant.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:30:40 UTC</span>

<span style="font-size: 90%;">Eg. Ping pong hostname</span>

**dune73** <span style="color: grey; font-size: 90%;">19:31:40 UTC</span>

<span style="font-size: 90%;">Or <evil command> active-directory.local &ping pong</span>

**walter** <span style="color: grey; font-size: 90%;">19:31:59 UTC</span>

<span style="font-size: 90%;">ping pong seems safe to me…</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:44 UTC</span>

<span style="font-size: 90%;">How about ping localhost "&ping pong"?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:33:26 UTC</span>

<span style="font-size: 90%;">If this passes, I can't see how we could still catch it if we want to allow "&ping pong".</span>

**walter** <span style="color: grey; font-size: 90%;">19:34:03 UTC</span>

<span style="font-size: 90%;">wouldn’t that match? I don’t know if we would need lookbehind but could we not do something like ping^(/s+pong)  and have it  still catch the first ping?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:46 UTC</span>

<span style="font-size: 90%;">Hmm. Not sure. If it's the same parameter it's tricky. But correct if we want to introduce other lookarounds, but I guess we will want to avoid that. Certainly not for such a rare occurrence as this. Also given "ping pong" is just fine. It's the ampersand or the line break that triggers in combination with ping pong.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:57 UTC</span>

<span style="font-size: 90%;">And only lowercase on top.</span>

**walter** <span style="color: grey; font-size: 90%;">19:36:37 UTC</span>

<span style="font-size: 90%;">yes. maybe we should leave this for quieter times…</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:37:34 UTC</span>

<span style="font-size: 90%;">for me this would be ok. But it's not only for lowercase. There is an ignore case flag.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:37:47 UTC</span>

<span style="font-size: 90%;">Sorry I hadn't picked up on the fact that ampersand was required for match. That strikes me as likely to be very rare in real usage unless someone has data to the contrary</span>

**walter** <span style="color: grey; font-size: 90%;">19:37:50 UTC</span>

<span style="font-size: 90%;">yes it’s also for uppercase cause windows accepts pInG</span>

**dune73** <span style="color: grey; font-size: 90%;">19:38:00 UTC</span>

<span style="font-size: 90%;">Ah, sorry. Thanks _@franbuehler_.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:38:09 UTC</span>

<span style="font-size: 90%;">I'll close it, ok?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:38:15 UTC</span>

<span style="font-size: 90%;">Please do.</span>

**walter** <span style="color: grey; font-size: 90%;">19:38:24 UTC</span>

<span style="font-size: 90%;">yeah ampersand, or |, or an enter, basically a place where command injection vulnerable apps would execute a new shell command</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:38:50 UTC</span>

<span style="font-size: 90%;">I have to go. I looked through the rest of the issues and left a comment on [#2118](https://github.com/coreruleset/coreruleset/issues/#2118). Good night!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:39:40 UTC</span>

<span style="font-size: 90%;">Thank you _@maxleske_</span>

**dune73** <span style="color: grey; font-size: 90%;">19:40:06 UTC</span>

<span style="font-size: 90%;">[#2118](https://github.com/coreruleset/coreruleset/issues/#2118) has an excessive regexp. Contributor NiceYouKnow promises a PR but now we have _@maxleske_ disagree it's excessive. Let's talk this through.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:42:44 UTC</span>

<span style="font-size: 90%;">What is your take here. Excessive or worth to investigate this some more?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:43:42 UTC</span>

<span style="font-size: 90%;">The current regex doesn't hurt. The worst thing that can happen is that it will never match anything.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:46:02 UTC</span>

<span style="font-size: 90%;">Ah, I see. The unknown reporter just pointed us to a potential error in a regex and asks us to remove the pattern. We - falling short of insight what this could be all about - conclude that we agree there is no need. If be are really unlucky, we are being tricked into crippling one of our rules.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:46:54 UTC</span>

<span style="font-size: 90%;">On the pro side, we have _@theMiddle_ who agrees it's bogus but now max has asked us to remain cautious.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:46:57 UTC</span>

<span style="font-size: 90%;">Yes, we are not sure what SQL command could be catched here and we were ok with removing it...</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:47:18 UTC</span>

<span style="font-size: 90%;">Yes, good summary :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:48:08 UTC</span>

<span style="font-size: 90%;">Hmm.</span>

**walter** <span style="color: grey; font-size: 90%;">19:48:10 UTC</span>

<span style="font-size: 90%;">I tend to be in favor of improving it rather than removing it…</span>

**walter** <span style="color: grey; font-size: 90%;">19:49:46 UTC</span>

<span style="font-size: 90%;">this is rather arcane and not my specialty, but I guess it is detecting ' and 1=1? why not more?</span>

**walter** <span style="color: grey; font-size: 90%;">19:50:14 UTC</span>

<span style="font-size: 90%;">if I understand, it would  miss ' and 123=123</span>

**dune73** <span style="color: grey; font-size: 90%;">19:50:31 UTC</span>

<span style="font-size: 90%;">You sure? I thought it sticks to ' and =.and variants. So nothing between and and the equal sign.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:50:36 UTC</span>

<span style="font-size: 90%;">Outside of whitespace.</span>

**walter** <span style="color: grey; font-size: 90%;">19:50:59 UTC</span>

<span style="font-size: 90%;">ah so nothing in front of the =, you are correct</span>

**walter** <span style="color: grey; font-size: 90%;">19:51:04 UTC</span>

<span style="font-size: 90%;">strange.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:51:14 UTC</span>

<span style="font-size: 90%;">Very strange indeed.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:51:18 UTC</span>

<span style="font-size: 90%;">Here is a proposal.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:52:14 UTC</span>

<span style="font-size: 90%;">We ask out red team friend Andrea / theMiddle to take it to twitter, so his pentesting friends see it. He could ask if anybody can think of an attack that contains this pattern as a payload.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:52:48 UTC</span>

<span style="font-size: 90%;">Our twitter could RT of course. I just think it runs wider if Andrea does the tweet.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:53:24 UTC</span>

<span style="font-size: 90%;">If we do not get any infos, we conclude it's bogus and remove it (it's not the first error in the ancient regexes that we discover).</span>

**walter** <span style="color: grey; font-size: 90%;">19:53:47 UTC</span>

<span style="font-size: 90%;">sounds fair!</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:53:49 UTC</span>

<span style="font-size: 90%;">I was about to ask, do we know where it came from?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:53:55 UTC</span>

<span style="font-size: 90%;">But I guess not if it's an ancient thing?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:54:53 UTC</span>

<span style="font-size: 90%;">Sounds like a good plan.</span>

**walter** <span style="color: grey; font-size: 90%;">19:55:06 UTC</span>

<span style="font-size: 90%;">it’s not SUPER ancient. it used to be rule 981249 and that was not in CRS 1.6.</span>

**walter** <span style="color: grey; font-size: 90%;">19:55:38 UTC</span>

<span style="font-size: 90%;">so it was in truswave times</span>

**dune73** <span style="color: grey; font-size: 90%;">19:55:41 UTC</span>

<span style="font-size: 90%;">So you think Ryan added it after he took over from Ofer in order to create 2.x.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:56:01 UTC</span>

<span style="font-size: 90%;">Either way, we lost the commit history on Sourceforge, did not we?</span>

**walter** <span style="color: grey; font-size: 90%;">19:56:12 UTC</span>

<span style="font-size: 90%;">never looked into that..</span>

**walter** <span style="color: grey; font-size: 90%;">19:56:18 UTC</span>

<span style="font-size: 90%;">but it could be on github</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:56:32 UTC</span>

<span style="font-size: 90%;">Regex archaeology required? :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:56:59 UTC</span>

<span style="font-size: 90%;">If I remember correctly, CRS moved from Sourceforge to GH around 2.2.x and the commit history was lost.</span>

**walter** <span style="color: grey; font-size: 90%;">19:57:08 UTC</span>

<span style="font-size: 90%;">oh, that’s too bad</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:57:15 UTC</span>

<span style="font-size: 90%;">Ah.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:57:16 UTC</span>

<span style="font-size: 90%;">Some serious archaeology needed here.</span>

**walter** <span style="color: grey; font-size: 90%;">19:59:17 UTC</span>

<span style="font-size: 90%;">yep</span>

**dune73** <span style="color: grey; font-size: 90%;">19:59:19 UTC</span>

<span style="font-size: 90%;">If this was a medieval manuscript, a medieval philologist would now look into potential typos and try to come up with the original text despite the lack or original manuscript. It's a topic to write your PhD.</span>

**walter** <span style="color: grey; font-size: 90%;">19:59:21 UTC</span>

<span style="font-size: 90%;">so, let’s go with your plan!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:59:33 UTC</span>

<span style="font-size: 90%;">OK. I'll sum it up and ask Andrea.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:59:43 UTC</span>

<span style="font-size: 90%;">[#2066](https://github.com/coreruleset/coreruleset/issues/#2066) we are limited by ModSec's lack of regex support for run time rule exclusions via ctl: statements. _@xanadu_ proposes to create an AFTER CRS rule exclusion file, but that would be a first and the way we do RE packages, we would not be able to enable / disable it. We could do that with RE packages in plugins, though.</span>

**walter** <span style="color: grey; font-size: 90%;">20:00:50 UTC</span>

<span style="font-size: 90%;">ahh, that's great, `SecRuleUpdateTargetByTag` does accept regexps?</span>

**walter** <span style="color: grey; font-size: 90%;">20:00:55 UTC</span>

<span style="font-size: 90%;">sorry for my code</span>

**walter** <span style="color: grey; font-size: 90%;">20:02:44 UTC</span>

<span style="font-size: 90%;">yes, that’s a good argument for moving RE packages to plugins</span>

**xanadu** <span style="color: grey; font-size: 90%;">20:03:32 UTC</span>

<span style="font-size: 90%;">Is there a good reason why regexes were never added to ctl: statements? (Sorry if that's off-topic)</span>

**xanadu** <span style="color: grey; font-size: 90%;">20:03:43 UTC</span>

<span style="font-size: 90%;">Or was it just never implemented?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:04:04 UTC</span>

<span style="font-size: 90%;">Never implemented and current devs could not are less. Airween has been after them several times.</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:04:37 UTC</span>

<span style="font-size: 90%;">There's a patch on ModSecurity github for v2 version, which is adding regexp support.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:04:44 UTC</span>

<span style="font-size: 90%;">Given they have little operational experience and generally do not talk to users a lot AFAICS, they tend to ignore the needs of real world ModSec.</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:04:46 UTC</span>

<span style="font-size: 90%;">I'm using it for years.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:04:59 UTC</span>

<span style="font-size: 90%;">Thank you _@azurIt_. It rings a bell in my head.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:05:05 UTC</span>

<span style="font-size: 90%;">Never been merged, though.</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:05:17 UTC</span>

<span style="font-size: 90%;">But it wasn't accepted because developers 'will not add new features into v2 while v3 is not completed'...</span>

**dune73** <span style="color: grey; font-size: 90%;">20:06:16 UTC</span>

<span style="font-size: 90%;">We kind of scheduled the big RE pkg -> Plugin question for our dev summit. And I see more and more people agree on the idea.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:06:25 UTC</span>

<span style="font-size: 90%;">But what do we do with 2066 in the meantime?</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:07:12 UTC</span>

<span style="font-size: 90%;">Do we want to fix it? I mean, do we want to officially support WordPress plugins?</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:07:42 UTC</span>

<span style="font-size: 90%;">Just to add, i already have more than 230 exclusion rules for various WP plugins..</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:07:54 UTC</span>

<span style="font-size: 90%;">i.e. supporting plugins isn't easy task</span>

**dune73** <span style="color: grey; font-size: 90%;">20:07:59 UTC</span>

<span style="font-size: 90%;">We do not have a strict policy there so far. It's just that we get few PRs for plugins.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:08:11 UTC</span>

<span style="font-size: 90%;">230 exclusions sounds like we need a systematic approach.</span>

**walter** <span style="color: grey; font-size: 90%;">20:08:18 UTC</span>

<span style="font-size: 90%;">I think we’ll have a better life if we support the popular plugins. You can’t really make a good WordPress site without some popular plugins like ACF, WPML and arguably WooCommerce for shops. We’ll keep being bombarded with them. I guess we mark it for doing this in the dev summit.</span>

**walter** <span style="color: grey; font-size: 90%;">20:08:56 UTC</span>

<span style="font-size: 90%;">I’m in a good place to add some more exclusions, it’s straightforward work.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:09:08 UTC</span>

<span style="font-size: 90%;">So 2066 is for the dev summit (happy with that personally).</span>

**walter** <span style="color: grey; font-size: 90%;">20:09:10 UTC</span>

<span style="font-size: 90%;">Actually most of them I already have in house…</span>

**walter** <span style="color: grey; font-size: 90%;">20:09:52 UTC</span>

<span style="font-size: 90%;">We might need some popularity metric on plugin installs. But WordPress offers them.</span>

**azurIt** <span style="color: grey; font-size: 90%;">20:10:25 UTC</span>

<span style="font-size: 90%;">Sorry friends, i have to go. Good night!</span>

**dune73** <span style="color: grey; font-size: 90%;">20:10:39 UTC</span>

<span style="font-size: 90%;">Good night _@azurIt_! Thanks for joining.</span>

**walter** <span style="color: grey; font-size: 90%;">20:10:45 UTC</span>

<span style="font-size: 90%;">I would also prefer not too keep it too late, how many have we left?</span>

**dune73** <span style="color: grey; font-size: 90%;">20:10:55 UTC</span>

<span style="font-size: 90%;">Only this plus the simple 1991.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:11:19 UTC</span>

<span style="font-size: 90%;">If we postpone 2066, we can move to 1991 and we're almost there.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:12:52 UTC</span>

<span style="font-size: 90%;">Good, so let's move on then.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:12:57 UTC</span>

<span style="font-size: 90%;">[#1991](https://github.com/coreruleset/coreruleset/issues/#1991) is assigned with _@fzipitria_. It's a bit of a bigger thing involing a lot of work, so I guess he allow him to take his time to push this through.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:12:59 UTC</span>

<span style="font-size: 90%;">Agree?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">20:13:17 UTC</span>

<span style="font-size: 90%;">yes</span>

**walter** <span style="color: grey; font-size: 90%;">20:13:20 UTC</span>

<span style="font-size: 90%;">yes! this is looking lots too hard for me :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">20:14:42 UTC</span>

<span style="font-size: 90%;">Me too. So I guess we're done then. Thank you all and happy hacking on your assigned issues.</span>

**dune73** <span style="color: grey; font-size: 90%;">20:14:57 UTC</span>

<span style="font-size: 90%;">(I also have a few ones I need to continue...)</span>

**walter** <span style="color: grey; font-size: 90%;">20:15:05 UTC</span>

<span style="font-size: 90%;">bye bye! I will do better this month :)</span>

**franbuehler** <span style="color: grey; font-size: 90%;">20:15:22 UTC</span>

<span style="font-size: 90%;">Bye bye and good night :wave:</span>

**xanadu** <span style="color: grey; font-size: 90%;">20:15:32 UTC</span>

<span style="font-size: 90%;">Bye!</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">20:15:33 UTC</span>

<span style="font-size: 90%;">Good night</span>

**fzipitria** <span style="color: grey; font-size: 90%;">20:19:02 UTC</span>

<span style="font-size: 90%;">:wave:</span>

### Tue, Aug 17th, 2021

**xanadu** <span style="color: grey; font-size: 90%;">10:39:00 UTC</span>

<span style="font-size: 90%;">I was thinking about rule 942310 and the question about [\"'\`]\s+and\s*?=\W

The oldest comments I could find gave some "Example Payloads Detected" that make use of compound assignment:
# ' =+ '
# asd' =- (-'asd') -- -a
# aa" =+ - "0I wondered if =\W was designed to catch =+ and =-.

Is that even sensible? Is a payload like
' AND =+ 1
something to be worried about? I don't think that looks valid… but I'm not good with SQL, so I may be completely wrong :laughing:</span>

**xanadu** <span style="color: grey; font-size: 90%;">11:57:09 UTC</span>

<span style="font-size: 90%;">That's a bit of a guess, but I'll add a comment to the GH issue, just in case it's useful</span>

**theMiddle** <span style="color: grey; font-size: 90%;">12:52:35 UTC</span>

<span style="font-size: 90%;">actually it should be valid</span>

**theMiddle** <span style="color: grey; font-size: 90%;">12:52:48 UTC</span>

<span style="font-size: 90%;">something like id=-1</span>

**theMiddle** <span style="color: grey; font-size: 90%;">12:53:34 UTC</span>

<span style="font-size: 90%;">but not AND =-1 I think</span>

**theMiddle** <span style="color: grey; font-size: 90%;">12:54:40 UTC</span>

<span style="font-size: 90%;">but should be valid something like and @foo=@bar</span>

### Thu, Aug 19th, 2021

**dune73** <span style="color: grey; font-size: 90%;">13:46:13 UTC</span>

<span style="font-size: 90%;">After working on C-Rex over the course of two years, I'm proud to invite you to check out [https://c-rex.netnea.com](https://c-rex.netnea.com).

C-Rex is a software that supports you when dealing with false positives triggered by ModSecurity / CRS.

It runs under the motto "Let's make False Positives extinct!"</span>

### Sat, Aug 21st, 2021

**HC** <span style="color: grey; font-size: 90%;">09:19:39 UTC</span>

<span style="font-size: 90%;">Hi everyone! I've got a PDF that's failing rule 930100 and I have no idea where to start in debugging it, can anyone offer some wisdom?

cat mypdf.pdf | grep "../" returns a binary match (adding -a basically prints the whole file and doesn't let me spot a highlighted ../ anywhere)</span>

**HC** <span style="color: grey; font-size: 90%;">09:19:56 UTC</span>

<span style="font-size: 90%;">obviously ../ is only a tiny tiny part of what 930100's regex looks to be checking for, i could grep the whole regex, but then I don't know how to isolate the problematic area if it matches</span>

**HC** <span style="color: grey; font-size: 90%;">09:22:01 UTC</span>

<span style="font-size: 90%;">i'm looking at the PDF metadate in adobe acrobat and nothing looks crazy. It was made in word 2016 and printed with MS print to pdf</span>

**HC** <span style="color: grey; font-size: 90%;">09:22:08 UTC</span>

<span style="font-size: 90%;">(I am not the maker of the PDF but the metadata says this)</span>

**xanadu** <span style="color: grey; font-size: 90%;">11:19:02 UTC</span>

<span style="font-size: 90%;">_@HC_ Do you have a log entry for that false positive which you can share (with any sensitive or personal data removed before sharing)? I think that would speed up getting help with your issue :slightly_smiling_face:</span>

**HC** <span style="color: grey; font-size: 90%;">11:23:25 UTC</span>

<span style="font-size: 90%;">I thought it had a bad character encoding problem, because it complains the file contains /??/ - but the file does actually contain that string</span>

**HC** <span style="color: grey; font-size: 90%;">11:24:02 UTC</span>

<span style="font-size: 90%;">i should also mention that for now at least i'm on CRS 3.1.1.

930100 regex:

3.3.2 (which I believe is identical to 3.1.1)
(?i)(?:\x5c|(?:%(?:c(?:0%(?:[2aq]f|5c|9v)|1%(?:[19p]c|8s|af))|2(?:5(?:c(?:0%25af|1%259c)|2f|5c)|%46|f)|(?:(?:f(?:8%8)?0%8|e)0%80%a|bg%q)f|%3(?:2(?:%(?:%6|4)6|F)|5%%63)|u(?:221[56
]|002f|EFC8|F025)|1u|5c)|0x(?:2f|5c)|\/))(?:%(?:(?:f(?:(?:c%80|8)%8)?0%8|e)0%80%ae|2(?:(?:5(?:c0%25a|2))?e|%45)|u(?:(?:002|ff0)e|2024)|%32(?:%(?:%6|4)5|E)|c0(?:%[256aef]e|\.))|\.(?:%0[01]|\?)?|\?\
.?|0x2e){2}(?:\x5c|(?:%(?:c(?:0%(?:[2aq]f|5c|9v)|1%(?:[19p]c|8s|af))|2(?:5(?:c(?:0%25af|1%259c)|2f|5c)|%46|f)|(?:(?:f(?:8%8)?0%8|e)0%80%a|bg%q)f|%3(?:2(?:%(?:%6|4)6|F)|5%%63)|u(?:221[56]|002f|EFC
8|F025)|1u|5c)|0x(?:2f|5c)|\/))</span>

**HC** <span style="color: grey; font-size: 90%;">11:25:13 UTC</span>

<span style="font-size: 90%;">it's such a big blob of regex i'm not sure how to test it to see if that tiny one character change affects matching of /??/ or not</span>

**HC** <span style="color: grey; font-size: 90%;">11:26:41 UTC</span>

<span style="font-size: 90%;">"log": "2021/08/20 15:13:44 [error] 56#56: *1053 [client 172.22.1.136] ModSecurity: Access denied with code 400 (phase 2). Matched \"Operator `Rx' with parameter `(?i)(?:\\x5c|(?:%(?:c(?:0%(?:[2aq]f|5c|9v)|1%(?:[19p]c|8s|af))|2(?:5(?:c(?:0%25af|1%259c)|2f|5c)|%46|f)|(?:(?:f(?:8%8)?0%8|e)0%80%a|bg%q)f|%3(?:2(?:%(?:%6|4)6|F)|5%%63)|u(?:221[56]|002f|EFC8|F025)|1u|5 (400 characters omitted)' against variable `REQUEST_BODY' (Value: `%PDF-1.7\\x0d%\\xa6\\xe9\\xcf\\xc4 \\x0d4 0 obj\\x0du003cu003c/Linearized 1/O 6/H [ 873 160]/L 148383/E 146514/N 1/ (419591 characters omitted)' ) [file \"/etc/nginx/owasp-modsecurity-crs/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf\"] [line \"29\"] [id \"930100\"] [rev \"\"] [msg \"Path Traversal Attack (/../)\"] [data \"Matched Data: /??/ found within REQUEST_BODY: %PDF-1.7\\x0d%\\xa6\\xe9\\xcf\\xc4 \\x0d4 0 obj\\x0du003cu003c/Linearized 1/O 6/H [ 873 160]/L 148383/E 146514/N 1/T 148190u003eu003e\\x0dendobj\\x0d                                                          (148229 characters omitted)\"] [severity \"2\"] [ver \"OWASP_CRS/3.1.1\"] [maturity \"0\"] [accuracy \"0\"] [tag \"application-multi\"] [tag \"language-multi\"] [tag \"platform-multi\"] [tag \"attack-lfi\"] [tag \"OWASP_CRS/WEB_ATTACK/DIR_TRAVERSAL\"] [hostname \"172.22.1.125\"] [uri \"/upload/pdf\"] [unique_id \"25cb5677d09301f1916c8cc1b6236581\"] [ref \"o58323,4v1988,148383\"], client: 172.22.1.136, server: _, request: \"PUT /upload/pdf HTTP/1.1\", host: \"myapp.com\", referrer: \"[https://myapp.com](https://myapp.com)\"",</span>

**HC** <span style="color: grey; font-size: 90%;">11:31:08 UTC</span>

<span style="font-size: 90%;">in fact, i'm sorry I don't think there is a difference in the rule's regex between 3.1.1 and 3.3.2 - I must have compared them badly the first time</span>

**HC** <span style="color: grey; font-size: 90%;">11:33:28 UTC</span>

<span style="font-size: 90%;">unfortunately the file I can't share, but a cat FILE.pdf | grep "/??/"  definitely shows that substring in the file</span>

**HC** <span style="color: grey; font-size: 90%;">11:33:58 UTC</span>

<span style="font-size: 90%;">grep -a makes the matching part come out like: 4ZbR^c,h'Ofg}𠴬  ;v 7aYE]]CӪή7^qY迄 [݈Lӻ:C~RWWZ|?'7//??/''33VzFFVV.$C6v: -d@Rb</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:10:35 UTC</span>

<span style="font-size: 90%;">Hi _@HC_,

In CRS v3.1.1 the rule 930100 checked the variable REQUEST_BODY:
[https://github.com/coreruleset/coreruleset/blob/v3.1.1/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf#L29](https://github.com/coreruleset/coreruleset/blob/v3.1.1/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf#L29)

In the latest CRS version v3.3.2 the REQUEST_BODY is no longer checked:
[https://github.com/coreruleset/coreruleset/blob/v3.3.2/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf#L29](https://github.com/coreruleset/coreruleset/blob/v3.3.2/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf#L29)

Could you please test the latest CRS version and let us know if the problem is still there?</span>

### Sun, Aug 22nd, 2021

**HC** <span style="color: grey; font-size: 90%;">07:44:41 UTC</span>

<span style="font-size: 90%;">Thanks Fran I can find a way to test that standalone tomorrow, upgrading my app to 3.3.2 seems to cause a lot of our tests to fail right now :sweat_smile:

I thought ARGS included REQUEST_BODY? (I'm struggling to find a reference)

I'll try this on 3.3.2 regardless though</span>

**airween** <span style="color: grey; font-size: 90%;">09:37:24 UTC</span>

<span style="font-size: 90%;">I thought ARGS included REQUEST_BODY? (I'm struggling to find a reference)

[https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x)#REQUEST_BODY](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x)#REQUEST_BODY)

vs.

[https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x)#ARGS](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual-(v2.x)#ARGS)

please note about this:
"This variable is available only if the URLENCODED request body processor was used, which will occur by default when the application/x-www-form-urlencoded content type is detected, or if the use of the URLENCODED request body parser was forced."

this behavior works only in mod_security2, in libmodsecurity3 the REQUEST_BODY is always available.</span>

**HC** <span style="color: grey; font-size: 90%;">16:20:36 UTC</span>

<span style="font-size: 90%;">and :see_no_evil:  - the literal reference manual - my bad.</span>

### Mon, Aug 23rd, 2021

**HC** <span style="color: grey; font-size: 90%;">10:32:15 UTC</span>

<span style="font-size: 90%;">hmm so it doesn't seem to match on 3.3.2 of the CRS (great), but i'm using modsec 3.0.x... so that would mean based on what you've said _@airween_ that ARGS includes the POST request body of my PDF, and that it's no longer matching - so the rule pattern match must also have changed between my 3.1.x and 3.3.x</span>

**HC** <span style="color: grey; font-size: 90%;">15:52:41 UTC</span>

<span style="font-size: 90%;">It seems odd to me, if ARGS includes the request body, that none of the tests for this path traversal rule have chosen to cover the body. Am I missing something do you think? [https://github.com/coreruleset/coreruleset/blob/v3.3/master/tests/regression/tests/REQUEST-930-APPLICATION-ATTACK-LFI/930110.yaml](https://github.com/coreruleset/coreruleset/blob/v3.3/master/tests/regression/tests/REQUEST-930-APPLICATION-ATTACK-LFI/930110.yaml)</span>

**airween** <span style="color: grey; font-size: 90%;">16:01:22 UTC</span>

<span style="font-size: 90%;">if ARGS includes the request body - I am afraid this expression is not correct. IMHO ARGS does not includes the REQUEST_BODY.

Consider there is a request body:
a=1&b=2that's it. Then you can access the whole STRING through REQUEST_BODY variable, OR you can check the variable names through ARGS_NAMES, namely a and b from the example, and ARGS as collection. Collection means there are keys and it's values, from the example: 'a':'1' and 'b':'2' - eg you can check these variables: ARGS:a or ARGS:b</span>

**HC** <span style="color: grey; font-size: 90%;">16:06:33 UTC</span>

<span style="font-size: 90%;">ahh brilliant, so that's my misunderstanding, ARGS does not include the values of keys in the request</span>

**HC** <span style="color: grey; font-size: 90%;">16:06:53 UTC</span>

<span style="font-size: 90%;">for example if i'm using the JSON parser with {"data":"Union xxx * zzz select from"} - then the value, "Union xxx * zzz select from" would not be in ARGS</span>

↳ **airween** <span style="color: grey; font-size: 90%;">16:12:05 UTC</span>

<span style="font-size: 90%;">no. In this case, the ARGS will look like this:
key: data
value: Union xxx * zzz select from

as I wrote (and documentation holds), ARGS is a collection. It's a list of key:value pairs</span>

**HC** <span style="color: grey; font-size: 90%;">16:06:59 UTC</span>

<span style="font-size: 90%;">( let me know if I've read that back to you wrong! :slightly_smiling_face: )</span>

**airween** <span style="color: grey; font-size: 90%;">16:09:33 UTC</span>

<span style="font-size: 90%;">I think the best thing what now you can do, is make an exclusion, eg:

SecRule REQUEST_URI "@beginsWith /upload/pdf" "id:9990001,phase:1,t:none,pass,nolog,ctl:ruleRemoveTargetById=930100;REQUEST_BODY"or something like this</span>

**HC** <span style="color: grey; font-size: 90%;">16:11:40 UTC</span>

<span style="font-size: 90%;">I'm mainly asking about ARGS because I'm adapting a suite of tests we had for CRS v3.1.1 for the new CRS v3.3.2 - we had tests to test that CRS blocked some input, and then tests to check our exception rules worked. What i'm finding now in my upgrade from 3.1.1 to 3.3.2 is that many of those tests to check the input is blocked are reporting a 200 (success) instead of a 400 (blocked). I think this may be because of changes to ARGS from REQUEST_BODY</span>

**HC** <span style="color: grey; font-size: 90%;">16:11:57 UTC</span>

<span style="font-size: 90%;">so that example above awould be for application/json payloads, so the JSON parser</span>

**airween** <span style="color: grey; font-size: 90%;">16:12:05 UTC</span>

<span style="font-size: 90%;">no. In this case, the ARGS will look like this:
key: data
value: Union xxx * zzz select from

as I wrote (and documentation holds), ARGS is a collection. It's a list of key:value pairs</span>

↳ **airween** <span style="color: grey; font-size: 90%;">16:12:05 UTC</span>

<span style="font-size: 90%;">no. In this case, the ARGS will look like this:
key: data
value: Union xxx * zzz select from

as I wrote (and documentation holds), ARGS is a collection. It's a list of key:value pairs</span>

**HC** <span style="color: grey; font-size: 90%;">16:12:22 UTC</span>

<span style="font-size: 90%;">ahh i see, interesting, so that doesn't seem to trigger 942270 for me at the moment</span>

**HC** <span style="color: grey; font-size: 90%;">16:12:25 UTC</span>

<span style="font-size: 90%;">I'll figure out what's going on</span>

**HC** <span style="color: grey; font-size: 90%;">16:24:12 UTC</span>

<span style="font-size: 90%;">Ah, the test was actually getting the right error code and response body, but we also assert message text in the audit log, which is fragile I know - and that had changed. Easily fixed.</span>

**HC** <span style="color: grey; font-size: 90%;">20:18:06 UTC</span>

<span style="font-size: 90%;">I'm all fixed! :slightly_smiling_face: Thanks so much for your help</span>

### Tue, Aug 31st, 2021

**dune73** <span style="color: grey; font-size: 90%;">14:36:44 UTC</span>

<span style="font-size: 90%;">I've expanded my modsec-rulereport script to generate rule exclusions automatically. New support for weird #CRS3 rules 931130 and friends where the parameter name for the rule exclusion can't be taken 1:1 from the rule alert.
I've called the mechanism transposing parameters.
->  download via [https://www.netnea.com/cms/apache-tutorials/](https://www.netnea.com/cms/apache-tutorials/)</span>

**Mirko Dziadzka** <span style="color: grey; font-size: 90%;">15:02:19 UTC</span>

<span style="font-size: 90%;">Talking about rule 931130 …. we have seen an issues with this rule. Consider a Host header of foo.bar and an ARGS:redirect_url of [https://foo.bar:443/](https://foo.bar:443/)…
In this case, the rule will trigger because it considers foo.bar and foo.bar:443 different domains. Any ideas how to fix this? Can we ignore the port in the URL (and in the Host header) for the comparison? Or would this create a vulnerability?</span>

**azurIt** <span style="color: grey; font-size: 90%;">15:03:48 UTC</span>

<span style="font-size: 90%;">I think it can open a hole. But maybe we can ignore :80 and :443 (i.e. only these two ports, not any port).</span>

**azurIt** <span style="color: grey; font-size: 90%;">15:04:47 UTC</span>

<span style="font-size: 90%;">Anyway, what about to fix your app to not add :443? Since it's the default port for HTTPS.</span>

**Mirko Dziadzka** <span style="color: grey; font-size: 90%;">15:47:09 UTC</span>

<span style="font-size: 90%;">_@azurIt_ Unfortunately, it is not my app. We have a customer which has the problem and probably does not see this as their problem (“it works without WAF”). My question is more on the line: Do we want to change this in CRS, or should I change it in our version of CRS for this (and other) customer.</span>

**azurIt** <span style="color: grey; font-size: 90%;">16:48:13 UTC</span>

<span style="font-size: 90%;">Try fileing an issue on github, thanks.</span>

### Wed, Sep 1st, 2021

**xanadu** <span style="color: grey; font-size: 90%;">10:33:13 UTC</span>

<span style="font-size: 90%;">Is there a way to tell if JIT support has been compiled into ModSecurity?</span>

**xanadu** <span style="color: grey; font-size: 90%;">10:52:16 UTC</span>

<span style="font-size: 90%;">Not to worry, the easy solution worked: just ask the colleague who compiled it :smile:</span>

**airween** <span style="color: grey; font-size: 90%;">11:07:08 UTC</span>

<span style="font-size: 90%;">may be this could help (at least to check your colleague :slightly_smiling_face:) - I have two different instances of mod_security2. This one has JIT support:
# strings /usr/lib/apache2/modules/mod_security2.so  | grep -i jit
Rule %pp [id "%s"][file "%s"][line "%d"] - Execution error - Does not support JIT (%d)but this one does not have:
# strings /usr/lib/apache2/modules/mod_security2.so  | grep -i jit
# I don't find any other difference.</span>

**xanadu** <span style="color: grey; font-size: 90%;">11:40:06 UTC</span>

<span style="font-size: 90%;">Ah, good idea</span>

**dune73** <span style="color: grey; font-size: 90%;">13:25:07 UTC</span>

<span style="font-size: 90%;">I always to it that way too. :slightly_smiling_face:</span>

### Thu, Sep 2nd, 2021

**dune73** <span style="color: grey; font-size: 90%;">09:00:38 UTC</span>

<span style="font-size: 90%;">A bit off-topic:
OWASP is offering a 10% discount on life-time membership, selling them for 450 USD instead of 500. (Annual membership costs 50 USD).
[https://owasp.org/membership/](https://owasp.org/membership/)</span>

### Fri, Sep 3rd, 2021

**dune73** <span style="color: grey; font-size: 90%;">14:00:48 UTC</span>

<span style="font-size: 90%;">[#1785 ](https://github.com/coreruleset/coreruleset/issues/1785)has been open for a long time. I made a comment with a possible solution back in January, yet nobody picked it up and checked my assessment. So I'm looking for somebody taking a look and sharing his/her view.</span>

**dune73** <span style="color: grey; font-size: 90%;">14:02:01 UTC</span>

<span style="font-size: 90%;">Also: I browsed all the open issue, was able to close 3 and we're down to 29. Quite a few are stuck waiting for a PR. Also sent a ping here and there.</span>

**dune73** <span style="color: grey; font-size: 90%;">14:43:46 UTC</span>

<span style="font-size: 90%;">28 as of this writing.</span>

**airween** <span style="color: grey; font-size: 90%;">16:08:25 UTC</span>

<span style="font-size: 90%;">ahhh, finally I had some free time to make the CRS and related packages for Debian Bullseye...

see the current matrix:

[https://modsecurity.digitalwave.hu/](https://modsecurity.digitalwave.hu/)</span>

### Sun, Sep 5th, 2021

**maxleske** <span style="color: grey; font-size: 90%;">06:45:52 UTC</span>

<span style="font-size: 90%;">_@dune73_ I took a quick look at [#1785](https://github.com/coreruleset/coreruleset/issues/#1785).</span>

### Mon, Sep 6th, 2021

**franbuehler** <span style="color: grey; font-size: 90%;">16:02:42 UTC</span>

<span style="font-size: 90%;">I will not attend our meeting tonight. Sorry for that. See you next time.</span>

**walter** <span style="color: grey; font-size: 90%;">17:00:42 UTC</span>

<span style="font-size: 90%;">I will be there but I need to keep it short, 21:30 I have another call… our meetings tend to be very long, shall we try to keep it within one hour? if there is technical discussion about some rules that’s not absolutely vital to the general project, I propose we assign those to one or two people and then hash that out later, perhaps in separate smaller calls</span>

**dune73** <span style="color: grey; font-size: 90%;">17:37:45 UTC</span>

<span style="font-size: 90%;">50 min to the meeting for those attending. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">17:37:57 UTC</span>

<span style="font-size: 90%;">Here is our agenda: [https://github.com/coreruleset/coreruleset/issues/2185](https://github.com/coreruleset/coreruleset/issues/2185)</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:04:28 UTC</span>

<span style="font-size: 90%;">@RedXanadu just skimmed your excellent Scrabble transformation article. Very impressed, goes well beyond my C skills!</span>

**airween** <span style="color: grey; font-size: 90%;">18:11:26 UTC</span>

<span style="font-size: 90%;">"Scrabble transformation article" - which article? :eyes:</span>

**airween** <span style="color: grey; font-size: 90%;">18:15:46 UTC</span>

<span style="font-size: 90%;">oh, sorry, I see that :stuck_out_tongue:</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:21:31 UTC</span>

<span style="font-size: 90%;">_@Paul Beckett_ Aw, thank you! :slightly_smiling_face: I decided to use my time stuck at home these past 18 months to learn C :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:25:32 UTC</span>

<span style="font-size: 90%;">I know people who spent their time in a less productive way. (looking at myself...)</span>

**walter** <span style="color: grey; font-size: 90%;">18:30:26 UTC</span>

<span style="font-size: 90%;">hello!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:30:37 UTC</span>

<span style="font-size: 90%;">Hey ho!</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:30:43 UTC</span>

<span style="font-size: 90%;">Good evening</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:30:56 UTC</span>

<span style="font-size: 90%;">Hi</span>

**dune73** <span style="color: grey; font-size: 90%;">18:31:01 UTC</span>

<span style="font-size: 90%;">Hello everybody. Good to see you all.</span>

**emphazer** <span style="color: grey; font-size: 90%;">18:31:36 UTC</span>

<span style="font-size: 90%;">hello :wave:</span>

**airween** <span style="color: grey; font-size: 90%;">18:31:55 UTC</span>

<span style="font-size: 90%;">hi all!</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:31:59 UTC</span>

<span style="font-size: 90%;">Evening all</span>

**dune73** <span style="color: grey; font-size: 90%;">18:32:07 UTC</span>

<span style="font-size: 90%;">Hi _@emphazer_. hello _@airween_ and _@xanadu_</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:32:51 UTC</span>

<span style="font-size: 90%;">Hi!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:07 UTC</span>

<span style="font-size: 90%;">Franziska is not joining tonight, she suffers from a headache... And _@walter_ is in a bit of a rush. So we try to be productive and keep this brief.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:24 UTC</span>

<span style="font-size: 90%;">The BIG thing we only noticed today is TW is pulling out of ModSecurity.</span>

**walter** <span style="color: grey; font-size: 90%;">18:33:48 UTC</span>

<span style="font-size: 90%;">wow, that’s interesting!</span>

**theMiddle** <span style="color: grey; font-size: 90%;">18:34:05 UTC</span>

<span style="font-size: 90%;">:wave:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:34:11 UTC</span>

<span style="font-size: 90%;">We do not really know what this truely means (for us), but a lot of people have been expecting this for years and now it happens.</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:34:45 UTC</span>

<span style="font-size: 90%;">I think someone will fork ModSec and it will continue.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:34:48 UTC</span>

<span style="font-size: 90%;">I note though that they don't intend to hand over control of code to community until 2024</span>

**airween** <span style="color: grey; font-size: 90%;">18:34:58 UTC</span>

<span style="font-size: 90%;">_@theMiddle_ - this means the bugs will fixed before the Mars landing... :smile:</span>

**walter** <span style="color: grey; font-size: 90%;">18:35:02 UTC</span>

<span style="font-size: 90%;">is there an official blog post or link about this?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:03 UTC</span>

<span style="font-size: 90%;">They talk about continuing support for their rule set up to 2024. I do not know if they have commitments for providing the src code as well, but it might well be. But I reckon it will be down to security bugs.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:17 UTC</span>

<span style="font-size: 90%;">-> [https://www.trustwave.com/en-us/resources/security-resources/software-updates/end-of-[…]-trustwave-support-for-modsecurity-web-application-firewall/](https://www.trustwave.com/en-us/resources/security-resources/software-updates/end-of-sale-and-trustwave-support-for-modsecurity-web-application-firewall/)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:43 UTC</span>

<span style="font-size: 90%;">Apparently "published" on Aug 26 nobody apart from a lone sole on twitter noticed.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:35:45 UTC</span>

<span style="font-size: 90%;">The best situation is is there is a new collective of people that can create a project for this</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">18:35:54 UTC</span>

<span style="font-size: 90%;">Hello!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:57 UTC</span>

<span style="font-size: 90%;">I mistyped an URI and landed at [modsec.org](http://modsec.org) today...</span>

**dune73** <span style="color: grey; font-size: 90%;">18:36:12 UTC</span>

<span style="font-size: 90%;">Hello _@SpartanTri_ ! Now that's a more pleasant surprise!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:37:03 UTC</span>

<span style="font-size: 90%;">I will certainly try to learn more and maybe we will play a role. We're obviously the biggest community talking actively about ModSec. So we'll see and I will keep you posted.</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">18:37:14 UTC</span>

<span style="font-size: 90%;">Yes, I arrived yesterday from a long 3K drive to bring my car to Texas and today is holiday here in US, so happy to be around :D</span>

**dune73** <span style="color: grey; font-size: 90%;">18:37:33 UTC</span>

<span style="font-size: 90%;">So that's Canada to Texas?</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">18:38:21 UTC</span>

<span style="font-size: 90%;">Left the car at the first airport in NY state for a month so went to pick it up</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">18:39:10 UTC</span>

<span style="font-size: 90%;">but my agenda seems better here so will start looking to my favourite project stuff again</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:33 UTC</span>

<span style="font-size: 90%;">Splendid news. Good have you working on the project again. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:54 UTC</span>

<span style="font-size: 90%;">Before we continue (not worth talking about TW anymore I guess since we know so little) ...</span>

**dune73** <span style="color: grey; font-size: 90%;">18:40:47 UTC</span>

<span style="font-size: 90%;">_@walter_ and I think it's about time _@Paul Beckett_, _@maxleske_ and _@xanadu_ add their names to the CONTRIBUTORS.md file. We're very happy to have you on the project and your contributions live a big and positive footprint in our repo.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:41:02 UTC</span>

<span style="font-size: 90%;">s/live/leave/</span>

**airween** <span style="color: grey; font-size: 90%;">18:41:28 UTC</span>

<span style="font-size: 90%;">welcome to all, guys! :slightly_smiling_face:</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:41:32 UTC</span>

<span style="font-size: 90%;">thanks :slightly_smiling_face:</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:41:38 UTC</span>

<span style="font-size: 90%;">thanks</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:41:44 UTC</span>

<span style="font-size: 90%;">Thank you! :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:33 UTC</span>

<span style="font-size: 90%;">You're all most welcome. And thank you. It's very nice for us to run a growing community project and with you joining we're more than ten active developers and that's just amazing!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:43:25 UTC</span>

<span style="font-size: 90%;">_@xanadu_ has also published a very interesting article on expanding ModSec.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:43:37 UTC</span>

<span style="font-size: 90%;">[https://www.loadbalancer.org/blog/extending-modsecurity-how-to-add-completely-custom-functionality/](https://www.loadbalancer.org/blog/extending-modsecurity-how-to-add-completely-custom-functionality/)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:44:17 UTC</span>

<span style="font-size: 90%;">This reminds we of the time when I wrote that chapter for the book. It's actually really nice to do this, it's just that very few take the adventure.</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:44:48 UTC</span>

<span style="font-size: 90%;">The book chapter was a great guide :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:45:47 UTC</span>

<span style="font-size: 90%;">Thank you. All I contributed were a few fixes in Ivan Ristic's code. My C-knowledge is minimal. But everything compiled when I was finished (and it definitely did not in the 1st edition of the book).
There is a new fuzzing tool, we might be able to use (see link in Agenda) and I have released [https://c-rex.netnea.com](https://c-rex.netnea.com) with my company.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:46:43 UTC</span>

<span style="font-size: 90%;">This is a GUI tool that brings my rule-exclusion script to the browser. C-Rex helps you (and namely your developers) to create rule exclusions and push them into CI/CD right from within the browser.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:47:08 UTC</span>

<span style="font-size: 90%;">There is a video on the website and I'd be very happy to demo this for you and your teams.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:47:19 UTC</span>

<span style="font-size: 90%;">But this is not meant as a sales chat, so let's get on.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:47:41 UTC</span>

<span style="font-size: 90%;">Before we turn to the few PRs that we need to address, I'd like to work on the other items, since Walter needs to leave really soon.</span>

**walter** <span style="color: grey; font-size: 90%;">18:47:49 UTC</span>

<span style="font-size: 90%;">yes please :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:09 UTC</span>

<span style="font-size: 90%;">We need to fill the dev-on-duty schedule from week 39 to the end of the year.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:25 UTC</span>

<span style="font-size: 90%;">[https://github.com/coreruleset/coreruleset/wiki/Dev-on-Duty](https://github.com/coreruleset/coreruleset/wiki/Dev-on-Duty)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:09 UTC</span>

<span style="font-size: 90%;">I have announced to OWASP that we are planning to raise the weekly payments to 200 USD for dev-on-duty and add a few new obligations, but OWASP has not formally accepted. As soon as they do, we will start the higher payments.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:40 UTC</span>

<span style="font-size: 90%;">_@Paul Beckett_, _@maxleske_ and _@xanadu_: We'd be happy to join the dev-on-duty team as well. I reckon you are familiar with the program.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:55 UTC</span>

<span style="font-size: 90%;">_@SpartanTri_ you as well of course if you think you have new time to kill.</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">19:02:03 UTC</span>

<span style="font-size: 90%;">Added myself for weeks 39 and 44</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">18:50:31 UTC</span>

<span style="font-size: 90%;">yes, let me look at the schedule and I can volunteer for some slots</span>

**dune73** <span style="color: grey; font-size: 90%;">18:50:42 UTC</span>

<span style="font-size: 90%;">I suggest all those interested fill out the wiki during the week and if there are still gaps, I'll approach people individually.</span>

**walter** <span style="color: grey; font-size: 90%;">18:50:43 UTC</span>

<span style="font-size: 90%;">I will be very busy for the foreseeable future so I have extended the table and picked week 45 :)</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:51:12 UTC</span>

<span style="font-size: 90%;">I'd like to wait, if it's ok. I have to be cautious of my mental health.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:25 UTC</span>

<span style="font-size: 90%;">No worries _@maxleske_</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:56 UTC</span>

<span style="font-size: 90%;">We did this with 4-5 people those last few months and if we can grow the time to 6-7 it will be relaxed.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:10 UTC</span>

<span style="font-size: 90%;">some weeks are also really slow with not much happening</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:12 UTC</span>

<span style="font-size: 90%;">OK</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:36 UTC</span>

<span style="font-size: 90%;">Kemp has paid their invoice to be our 2nd GOLD sponsor.</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:15 UTC</span>

<span style="font-size: 90%;">:partying_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:53:28 UTC</span>

<span style="font-size: 90%;">So we have NGINX + Kemp Technologies on GOLD and Google AppArmor on SILVER. I plan to catch additional sponsors, but we got roughly 40K in sponsorship money.</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:55 UTC</span>

<span style="font-size: 90%;">if we get some more sponsors then we can hire a C developer and fork modsecurity :)</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:54:00 UTC</span>

<span style="font-size: 90%;">WOW! :exploding_head:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:18 UTC</span>

<span style="font-size: 90%;">The money is with OWASP HQ and using the money is a bit of a hassle, but we need to use it or it's going (according to OWASP). dev-on-duty is one way to spend it, our dev retreat the next one.</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:54:24 UTC</span>

<span style="font-size: 90%;">We should do it.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:38 UTC</span>

<span style="font-size: 90%;">With that much money, we need an expense policy.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:04 UTC</span>

<span style="font-size: 90%;">OWASP has an expense policy that they are watching closely. So this gives us some guidance, but Walter and I also think we need one.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:09 UTC</span>

<span style="font-size: 90%;">So here is a draft: [https://github.com/coreruleset/coreruleset/wiki/CRS-Expense-Policy](https://github.com/coreruleset/coreruleset/wiki/CRS-Expense-Policy)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:26 UTC</span>

<span style="font-size: 90%;">It would be helpful if you could take a look and give us some feedback.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:56:55 UTC</span>

<span style="font-size: 90%;">It is very informal, but OWASP provides the formal policy with lots of reviews. So we would like to keep it informal within CRS, so Walter and I can still react fast if we have to. We are of course very open to talk to you about plans, but we do not want to wait for formal votes, approval, the next meeting or so if we need to act quickly (-> Think TW stops developing ModSec and there are opportunities for us).</span>

**dune73** <span style="color: grey; font-size: 90%;">18:57:51 UTC</span>

<span style="font-size: 90%;">So the idea is not to silence you. But the idea is to have a policy that says the community has a say, but the project leaders get to take a decision, but only if they agree.
AND afterwards, they still have to convince OWASP HQ and that's where the real trouble starts ...</span>

**dune73** <span style="color: grey; font-size: 90%;">18:58:13 UTC</span>

<span style="font-size: 90%;">Take your time and read it through, we're open to hear your feedback.</span>

**walter** <span style="color: grey; font-size: 90%;">18:58:49 UTC</span>

<span style="font-size: 90%;">to save time on the meeting, we could also revisit this issue in the chat in 2 weeks, then everybody will have had 2 weeks to read it and to mull it over in the bathroom</span>

**walter** <span style="color: grey; font-size: 90%;">18:59:06 UTC</span>

<span style="font-size: 90%;">then in 2 weeks we will make it definitive</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:10 UTC</span>

<span style="font-size: 90%;">And yes: The 250 USD limit is taken from the OWASP expense policy. Above that we need pre-approval from OWASP. Up to 250 USD, Walter and I can sign off expenses outselves.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:43 UTC</span>

<span style="font-size: 90%;">Absolutely. Did not plan to make it definitive tonight. More introducing it and then people can discuss it in the next few weeks.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:58 UTC</span>

<span style="font-size: 90%;">Next topic: The dev summit.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:00:39 UTC</span>

<span style="font-size: 90%;">Covid numbers look bad, but so far, there is no quarantine in Switzerland for travellers and I hope nobody is introducing one for people returning from Switzerland.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:00 UTC</span>

<span style="font-size: 90%;">So I guess we will simply continue the preparations.</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:01:30 UTC</span>

<span style="font-size: 90%;">Don't want to be rude but I'm also here only up to 21:30..</span>

**walter** <span style="color: grey; font-size: 90%;">19:01:45 UTC</span>

<span style="font-size: 90%;">for the EU visitors, Switzerland will recognize the EU’s vaccination proofs. I would recommend to take the paper (in dutch this is the “yellow booklet”) as well as the smartphone app.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:02:12 UTC</span>

<span style="font-size: 90%;">There are 1-2 people I still want to talk to, but other than that we'll be 7-10 people throughout the week. So we'll be in a great position to really get something done!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:02:51 UTC</span>

<span style="font-size: 90%;">There is a list with ideas what to do at [https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Topics](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Topics)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:06 UTC</span>

<span style="font-size: 90%;">We need to structure / cut this down a bit.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:18 UTC</span>

<span style="font-size: 90%;">Feel free to add more ideas in the meantime.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:45 UTC</span>

<span style="font-size: 90%;">But eventually I need 1-2 people to help me form a little committee to finish / continue with the preparations.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:56 UTC</span>

<span style="font-size: 90%;">Who wants to help me with this?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:04:13 UTC</span>

<span style="font-size: 90%;">It's only 6 weeks or so now ...</span>

**airween** <span style="color: grey; font-size: 90%;">19:04:39 UTC</span>

<span style="font-size: 90%;">what can we help you exactly? can you show us some example?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:06:00 UTC</span>

<span style="font-size: 90%;">Discuss the plans / program for example. Help me write it all down. Ask people if they need assistance booking, stuff like that.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:06:21 UTC</span>

<span style="font-size: 90%;">I can help with the preparations</span>

**dune73** <span style="color: grey; font-size: 90%;">19:06:26 UTC</span>

<span style="font-size: 90%;">The whole team is too big and if I do this alone it might give stupid results. I need more brains.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:06:31 UTC</span>

<span style="font-size: 90%;">Thanks you _@fzipitria_</span>

**airween** <span style="color: grey; font-size: 90%;">19:07:05 UTC</span>

<span style="font-size: 90%;">I can help you too</span>

**dune73** <span style="color: grey; font-size: 90%;">19:07:25 UTC</span>

<span style="font-size: 90%;">Thank you _@airween_. I think with the 3 of us, this will be fine.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:07:43 UTC</span>

<span style="font-size: 90%;">WIth this, we can turn to the PRs, I guess. OK for you?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:07:48 UTC</span>

<span style="font-size: 90%;">Or anything else?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:27 UTC</span>

<span style="font-size: 90%;">[#2193](https://github.com/coreruleset/coreruleset/issues/#2193) - This is a new PR that replaces [#2068](https://github.com/coreruleset/coreruleset/issues/#2068) and als adds tests. Who wants to review and help to finalize this? _@theMiddle_ would be a natural choice, since he wrote the script in the first place.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:09:03 UTC</span>

<span style="font-size: 90%;">yep!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:13 UTC</span>

<span style="font-size: 90%;">Cool. Thanks.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:29 UTC</span>

<span style="font-size: 90%;">[#2192](https://github.com/coreruleset/coreruleset/issues/#2192) adds word boundaries to 941130 and takes a quick review. Volunteers?</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:09:45 UTC</span>

<span style="font-size: 90%;">I can take that one</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:51 UTC</span>

<span style="font-size: 90%;">Thank you.</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:54 UTC</span>

<span style="font-size: 90%;">cool!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:56 UTC</span>

<span style="font-size: 90%;">2189</span>

**dune73** <span style="color: grey; font-size: 90%;">19:10:32 UTC</span>

<span style="font-size: 90%;">_@maxleske_ has already agreed to take this for a spin.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:10:35 UTC</span>

<span style="font-size: 90%;">Thanks Max.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:10:38 UTC</span>

<span style="font-size: 90%;">yup</span>

**dune73** <span style="color: grey; font-size: 90%;">19:10:46 UTC</span>

<span style="font-size: 90%;">This brings us to 2183</span>

**dune73** <span style="color: grey; font-size: 90%;">19:11:08 UTC</span>

<span style="font-size: 90%;">Here we have _@xanadu_ discovering some really interesting behaviour - and fixing it in this PR.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:11:20 UTC</span>

<span style="font-size: 90%;">Is this now ready to be merged, or not quite yet?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:11:40 UTC</span>

<span style="font-size: 90%;">Thanks also to _@fzipitria_ for the PR :)</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:12:20 UTC</span>

<span style="font-size: 90%;">I think the bit for rule 941170 needs a slight tweak, but a 2nd opinion would be great :slightly_smiling_face:</span>

**walter** <span style="color: grey; font-size: 90%;">19:12:20 UTC</span>

<span style="font-size: 90%;">I’m not quite sure on this, I see in the ‘changed files’ that \\ is changed to \\\\ but shouldn’t it become [\\\\] ?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:12:59 UTC</span>

<span style="font-size: 90%;">Yes, indeed</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:13:01 UTC</span>

<span style="font-size: 90%;">That's the tweak I think is needed</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:13:02 UTC</span>

<span style="font-size: 90%;">Changing it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:20 UTC</span>

<span style="font-size: 90%;">So can you guys finish the PR together and get it merged?</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:13:44 UTC</span>

<span style="font-size: 90%;">and changing it, it doesn’t break v3 compatibility?</span>

**airween** <span style="color: grey; font-size: 90%;">19:14:31 UTC</span>

<span style="font-size: 90%;">closing the escape sequences by a bracket is a bit weird for me...</span>

**airween** <span style="color: grey; font-size: 90%;">19:15:14 UTC</span>

<span style="font-size: 90%;">[\\\\] will matches all of these: \, \\, \\\, \\\\, \\\\\, ....</span>

**dune73** <span style="color: grey; font-size: 90%;">19:15:46 UTC</span>

<span style="font-size: 90%;">Let's not dive too deep here. Only 15min to go.</span>

**airween** <span style="color: grey; font-size: 90%;">19:16:00 UTC</span>

<span style="font-size: 90%;">sure, just saying</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:16:01 UTC</span>

<span style="font-size: 90%;">Please comment on the PR :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:03 UTC</span>

<span style="font-size: 90%;">But is taking on responsibility to finish the PR / review and getting it merged.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:10 UTC</span>

<span style="font-size: 90%;">But who is taking ...</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:13 UTC</span>

<span style="font-size: 90%;">?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:16:55 UTC</span>

<span style="font-size: 90%;">I would be happy to see that it gets completed/comments/further discussion etc</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:07 UTC</span>

<span style="font-size: 90%;">Cool. Thanks.</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:17:10 UTC</span>

<span style="font-size: 90%;">And hopefully merged :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:24 UTC</span>

<span style="font-size: 90%;">[#2172](https://github.com/coreruleset/coreruleset/issues/#2172) fixes a few phpMyAdmin FPs. Who wants to review this?</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:18:30 UTC</span>

<span style="font-size: 90%;">Don't think I'm really qualified to review this .... but the use of endsWith for rule exclusions makes me a little nervous re: potential bypass</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:01 UTC</span>

<span style="font-size: 90%;">Whom among the hosters has phpMyAdmin in production?</span>

**walter** <span style="color: grey; font-size: 90%;">19:19:12 UTC</span>

<span style="font-size: 90%;">I use phpMyAdmin!</span>

**walter** <span style="color: grey; font-size: 90%;">19:19:18 UTC</span>

<span style="font-size: 90%;">I can take a look at it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:40 UTC</span>

<span style="font-size: 90%;">Great</span>

**walter** <span style="color: grey; font-size: 90%;">19:19:45 UTC</span>

<span style="font-size: 90%;">I already have 6 issues assigned to me though and it will be tough to crack them this month… but I will try my best</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:08 UTC</span>

<span style="font-size: 90%;">And with 11min to go, we come to [#2101](https://github.com/coreruleset/coreruleset/issues/#2101).</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:14 UTC</span>

<span style="font-size: 90%;">brotli is causing a ton of troubles. The problem is that in an embedded Apache, brotli runs _after_ phase 4 and the FP we are implementing here is effectively killing the rule. I do not really see a viable solution that leaves the security of the rule intact.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:55 UTC</span>

<span style="font-size: 90%;">The best we can do that is not causing any damage is telling people to disable deflation between RP and backend.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:59 UTC</span>

<span style="font-size: 90%;">In the comments.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:21:15 UTC</span>

<span style="font-size: 90%;">But other than that, it's really difficult to cope with different scenarios.</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:22:05 UTC</span>

<span style="font-size: 90%;">I think it would be better to have that as an exclusion than into the rule until we really support it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:12 UTC</span>

<span style="font-size: 90%;">Ah, and yes: kudos to _@azurIt_ for really thinking this through.</span>

↳ **azurIt** <span style="color: grey; font-size: 90%;">19:23:25 UTC</span>

<span style="font-size: 90%;">It was fun :slightly_smiling_face:</span>

↳ **dune73** <span style="color: grey; font-size: 90%;">19:24:53 UTC</span>

<span style="font-size: 90%;">:tada:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:42 UTC</span>

<span style="font-size: 90%;">Can you elaborate _@SpartanTri_, I do not think I understand you completely.</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:25:10 UTC</span>

<span style="font-size: 90%;">the change on the rule will make the rule ineffective if Content-Encoding = br as it is now but there are other potential matches why not having a rule similar to the phpmyadmin exceptions to removetargets in case that encoding</span>

**dune73** <span style="color: grey; font-size: 90%;">19:25:53 UTC</span>

<span style="font-size: 90%;">You mean a brotli rule exclusion (package)? Yes, maybe and then people can enable it if they want.</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:26:17 UTC</span>

<span style="font-size: 90%;">yep</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:42 UTC</span>

<span style="font-size: 90%;">That's a new idea. Duly noted.</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:26:50 UTC</span>

<span style="font-size: 90%;">A plugin would be better.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:08 UTC</span>

<span style="font-size: 90%;">Rule exclusions are very likely to be transformed into plugins. All of them.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:33 UTC</span>

<span style="font-size: 90%;">With 3min to go, is there anything else, we should cover here?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:28:40 UTC</span>

<span style="font-size: 90%;">@ New developers: We actually have an onboarding process. We'll kick it off after you appear in the CONTRIBUTORS.md</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:37 UTC</span>

<span style="font-size: 90%;">I agree, exclusions will probably be moved to separate repositories so they can move faster and their release cycles can be decoupled from the slowly releasing CRS base</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:29:50 UTC</span>

<span style="font-size: 90%;">Just to say that [https://github.com/coreruleset/coreruleset/pull/2163](https://github.com/coreruleset/coreruleset/pull/2163) has been a problem with modsec2</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:16 UTC</span>

<span style="font-size: 90%;">Yes, I followed that. Do you need help?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:30:33 UTC</span>

<span style="font-size: 90%;">Well, don’t know where to run by now :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:31:04 UTC</span>

<span style="font-size: 90%;">But _@theMiddle_ is on your heels, is not he?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:31:12 UTC</span>

<span style="font-size: 90%;">Yup</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:31:54 UTC</span>

<span style="font-size: 90%;">I read your comments _@fzipitria_</span>

**dune73** <span style="color: grey; font-size: 90%;">19:31:57 UTC</span>

<span style="font-size: 90%;">If you want, we can talk it through on Wednesday. I teach tomorrow, but I could free some time on Wed for this.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:32:07 UTC</span>

<span style="font-size: 90%;">ok for me</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:48 UTC</span>

<span style="font-size: 90%;">Anyways, let's close the formal part of the meeting. Thank you all for joining and maybe we need the timing constraint to make it as effective as tonight.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:32:51 UTC</span>

<span style="font-size: 90%;">I ran in this kind of bug when CT activates json or xml bodyprocessor, never thought the same for multipart :disappointed:</span>

**walter** <span style="color: grey; font-size: 90%;">19:33:01 UTC</span>

<span style="font-size: 90%;">I have to run! I will read up on what will be said tomorrow :slightly_smiling_face: good luck everyone and see you in 2 weeks hopefully</span>

**walter** <span style="color: grey; font-size: 90%;">19:33:33 UTC</span>

<span style="font-size: 90%;">and yes I would be all up for a timing constraint! maybe 60 is a little too short but 75 or 90 minutes is around the max before people start dozing out…</span>

**dune73** <span style="color: grey; font-size: 90%;">19:33:38 UTC</span>

<span style="font-size: 90%;">It's a super annoying bug. And I do not fully understand it. But you solved it for ModSec3, but not for 2?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:33:42 UTC</span>

<span style="font-size: 90%;">Thanks _@dune73_. I think it's better to keep it short</span>

**azurIt** <span style="color: grey; font-size: 90%;">19:33:50 UTC</span>

<span style="font-size: 90%;">Sorry friends, i have to go! Good night.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:34:41 UTC</span>

<span style="font-size: 90%;">Modsec3 does not have this problem</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:34:45 UTC</span>

<span style="font-size: 90%;">It works out of the box</span>

**airween** <span style="color: grey; font-size: 90%;">19:36:36 UTC</span>

<span style="font-size: 90%;">_@fzipitria_ I'll try to check this tomorrow</span>

**dune73** <span style="color: grey; font-size: 90%;">19:36:46 UTC</span>

<span style="font-size: 90%;">Thanks _@fzipitria_</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:36:46 UTC</span>

<span style="font-size: 90%;">if I’m not wrong _@airween_ analyzed the same bug times ago</span>

**dune73** <span style="color: grey; font-size: 90%;">19:36:56 UTC</span>

<span style="font-size: 90%;">Maybe one has to look into the code here.</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:40:27 UTC</span>

<span style="font-size: 90%;">nice chatting with you guys, ahve a good night!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:44:22 UTC</span>

<span style="font-size: 90%;">airween has the patch :wink:</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:46:02 UTC</span>

<span style="font-size: 90%;">he has always one</span>

**airween** <span style="color: grey; font-size: 90%;">19:48:32 UTC</span>

<span style="font-size: 90%;">ME? :open_mouth:</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:50:21 UTC</span>

<span style="font-size: 90%;">you’re the man who usually fix this kind of modsec-buggy-v3-compatibility things :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:50:55 UTC</span>

<span style="font-size: 90%;">Yes, but this time it's modsec2 that is buggy. It's a completely new situation. _@airween_'s head might explode.</span>

**airween** <span style="color: grey; font-size: 90%;">19:51:30 UTC</span>

<span style="font-size: 90%;">which issue is this?</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:52:38 UTC</span>

<span style="font-size: 90%;">bodyprocessor that flush the REQUEST_BODY var, if I’ve understood it well</span>

**airween** <span style="color: grey; font-size: 90%;">19:53:16 UTC</span>

<span style="font-size: 90%;">ahhhhh, yes</span>

**airween** <span style="color: grey; font-size: 90%;">19:53:49 UTC</span>

<span style="font-size: 90%;">that's not a real patch, just a "start a discussion about this bug with this ugly workaround"</span>

**airween** <span style="color: grey; font-size: 90%;">19:54:11 UTC</span>

<span style="font-size: 90%;">let me check it tomorrow</span>

**jptosso** <span style="color: grey; font-size: 90%;">21:50:25 UTC</span>

<span style="font-size: 90%;">Hey guys, I want to make it easier to implement Owasp CRS for golang projects and system administrators, that’s why I created this draft project: [https://github.com/jptosso/crsmon](https://github.com/jptosso/crsmon) I would be grateful to receive some ideas and thoughts.
I believe every configurable setting from CRS should be created as an argument or as a configuration file. I will be working strongly in this project for the next few weeks</span>

### Tue, Sep 7th, 2021

**maxleske** <span style="color: grey; font-size: 90%;">13:27:23 UTC</span>

<span style="font-size: 90%;">_@dune73_ I'm ok with the expenses policy, no comments.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:37 UTC</span>

<span style="font-size: 90%;">Thank you _@maxleske_.</span>

### Wed, Sep 8th, 2021

**dune73** <span style="color: grey; font-size: 90%;">09:14:53 UTC</span>

<span style="font-size: 90%;">Swiss Post has released a document where they describe the ModSec / CRS tuning process for their Online Voting system. This internal document was released as part of the transparency initiative that the government more or less forced them to take.
[https://gitlab.com/swisspost-evoting/e-voting/e-voting-documentation/-/blob/master/Operations/ModSecurity-CRS-Tuning-Concept.md](https://gitlab.com/swisspost-evoting/e-voting/e-voting-documentation/-/blob/master/Operations/ModSecurity-CRS-Tuning-Concept.md)
I am not saying that I wrote this document, but let's say there are a lot of things that sound as if taken straight out of my online tutorials. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">09:16:26 UTC</span>

<span style="font-size: 90%;">And before I forget: Swiss Post runs their online voting at PL4 with anomaly limits 5/5 and they declare that they aimed for zero false positives.</span>

### Thu, Sep 9th, 2021

**dune73** <span style="color: grey; font-size: 90%;">12:20:55 UTC</span>

<span style="font-size: 90%;">_@xanadu_ I'm a bit disappointed with your "Extending ModSec" article, since you hard-code the English letter values into the module. :sweat_smile:
 [https://www.loadbalancer.org/blog/extending-modsecurity-how-to-add-completely-custom-functionality/](https://www.loadbalancer.org/blog/extending-modsecurity-how-to-add-completely-custom-functionality/)
A running gag in my family (-> wife with Finnish ancestors) is to be stuck in a Finnish Summer House and there is only a Finnish Scrabble set to play. And the letter "Y" counts 1 ... (which would be super-tough for German speakers, since "Y" is very rare in German.)</span>

**xanadu** <span style="color: grey; font-size: 90%;">12:31:13 UTC</span>

<span style="font-size: 90%;">_@dune73_ Haha. That's an interesting point, I never considered that before: different letter frequencies for different languages…</span>

**xanadu** <span style="color: grey; font-size: 90%;">12:31:21 UTC</span>

<span style="font-size: 90%;">I guess German scrabble has umlaut tiles too</span>

**dune73** <span style="color: grey; font-size: 90%;">12:43:29 UTC</span>

<span style="font-size: 90%;">Every language has a different Scrabble. So yes, German gets Umlauts etc. One of each if I'm not mistaken. And they score quite high.
Another fun fact: There is a variant that is quite popular in France: Everybody meets at a large hall / restaurant and everybody brings their scrabble. The organiser draws the official start letters and everybody picks them same ones. Then everybody tries to lay a word. The highest scoring word in the room wins and everybody copies that word. Then the new official letters are drawn and the game continues. I never played it that way, but I imagine it must be very social that way.</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:55:56 UTC</span>

<span style="font-size: 90%;">I was reading the Swiss e-voting CRS tuning document, and it reminded me of something that I've never found a good explanation/answer for…</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">19:25:39 UTC</span>

<span style="font-size: 90%;">By default the modsec rule inheritance is on so they are almost equivalent, but if you turn it off you can keep different rule sets per location which would cause some rules to never execute in that context</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:56:22 UTC</span>

<span style="font-size: 90%;">If one is using Apache and one is writing a rule exclusion for a non-phase 1 rule, is there a reason to prefer writing a rule exclusion as a separate rule with a ctl: action:
SecRule REQUEST_URI "@beginsWith /foo/bar" \
    "id:10000,\
    phase:1,\
    pass,\
    nolog,\
    ctl:ruleRemoveTargetById=123;ARGS:param"
rather than using a SecRuleRemove/Update… directive inside a Location/LocationMatch container:
<LocationMatch "^/foo/bar">
    SecRuleUpdateTargetById 123 "!ARGS:param"
</LocationMatch>?</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:56:30 UTC</span>

<span style="font-size: 90%;">Is the appeal of using the 'separate rule' approach just that it's consistent across Apache and nginx, and that it works to exclude rules in any phase?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:57:24 UTC</span>

<span style="font-size: 90%;">I started using the LocationMatch, decades ago (literally)</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:57:43 UTC</span>

<span style="font-size: 90%;">But then with ctl: you have more power</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:58:54 UTC</span>

<span style="font-size: 90%;">Using Location/LocationMatch involves Context in apache</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:12:43 UTC</span>

<span style="font-size: 90%;">Is there a reason to avoid using Apache configuration contexts for rules and exclusions? Or is it just a good idea to avoid the complexity of context merging, rule inheritance, etc.? (I can imagine how it could become quite complex…)</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">19:28:20 UTC</span>

<span style="font-size: 90%;">it depends on your use case, if it make your life easier use apache context, but know that your rule set will be Apache specific, there is no context yet at phase 1</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">19:30:32 UTC</span>

<span style="font-size: 90%;">you may end up having a mix most stuff per location to simplify administration specially when different locations map to different applications or teams managing the rules and using ctl for specifi use cases non-related to context (maybe source, dynamic headers, risk values, etc)</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:47:44 UTC</span>

<span style="font-size: 90%;">Thanks, both! That clears up a question I'd been wondering for ages :slightly_smiling_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:50:13 UTC</span>

<span style="font-size: 90%;">I mostly used apache Locations/VirtualHost for SecWebAppId.</span>

### Fri, Sep 10th, 2021

**fzipitria** <span style="color: grey; font-size: 90%;">13:30:26 UTC</span>

<span style="font-size: 90%;">Don’t know if someone has this in front, but [https://www.haproxy.com/blog/september-2021-duplicate-content-length-header-fixed/](https://www.haproxy.com/blog/september-2021-duplicate-content-length-header-fixed/)</span>

**airween** <span style="color: grey; font-size: 90%;">13:35:14 UTC</span>

<span style="font-size: 90%;">If you are using HAProxy 2.0 or newer - uh, I calmed down, one of my server runs 1.4...

:smile:

(btw that's a heritage and actually it's under termination... finally...)</span>

### Thu, Sep 16th, 2021

**fzipitria** <span style="color: grey; font-size: 90%;">11:23:01 UTC</span>

<span style="font-size: 90%;">Be sure to upgrade you Apaches! [https://httpd.apache.org/security/vulnerabilities_24.html](https://httpd.apache.org/security/vulnerabilities_24.html)</span>

**dune73** <span style="color: grey; font-size: 90%;">12:49:59 UTC</span>

<span style="font-size: 90%;">Did not come this out in early Summer?</span>

**dune73** <span style="color: grey; font-size: 90%;">12:50:10 UTC</span>

<span style="font-size: 90%;">I patched and updated my tutorials months ago.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">13:19:08 UTC</span>

<span style="font-size: 90%;">Well, there was a new version today, 2.4.49:
moderate: Request splitting via HTTP/2 method injection and mod_proxy (CVE-2021-33193)

    A crafted method sent through HTTP/2 will bypass validation and be forwarded by mod_proxy, which can lead to request splitting or cache poisoning.

    This issue affects Apache HTTP Server 2.4.17 to 2.4.48.

    Acknowledgements: Reported by James Kettle of PortSwigger
    Reported to security team	2021-05-11
    Issue public	2021-08-06
    Update 2.4.49 released	2021-09-16
    Affects	<=2.4.48, !<2.4.17
moderate: NULL pointer dereference in httpd core (CVE-2021-34798)

    Malformed requests may cause the server to dereference a NULL pointer.

    This issue affects Apache HTTP Server 2.4.48 and earlier.

    Acknowledgements: The issue was discovered by the Apache HTTP security team
    Update 2.4.49 released	2021-09-16
    Affects	<=2.4.48
moderate: mod_proxy_uwsgi out of bound read (CVE-2021-36160)

    A carefully crafted request uri-path can cause mod_proxy_uwsgi to read above the allocated memory and crash (DoS).

    This issue affects Apache HTTP Server versions 2.4.30 to 2.4.48 (inclusive).

    Acknowledgements: LI ZHI XIN from NSFocus Security Team
    Reported to security team	2021-04-26
    Update 2.4.49 release	2021-09-16
    Affects	<=2.4.48, !<2.4.30
low: ap_escape_quotes buffer overflow (CVE-2021-39275)

    ap_escape_quotes() may write beyond the end of a buffer when given malicious input.

    No included modules pass untrusted data to these functions, but third-party / external modules may.

    This issue affects Apache HTTP Server 2.4.48 and earlier.

    Acknowledgements: ClusterFuzz
    Update 2.4.49 released	2021-09-16
    Affects	<=2.4.48
high: mod_proxy SSRF (CVE-2021-40438)

    A crafted request uri-path can cause mod_proxy to forward the request to an origin server choosen by the remote user.

    This issue affects Apache HTTP Server 2.4.48 and earlier.

    Acknowledgements: The issue was discovered by the Apache HTTP security team while analysing CVE-2021-36160
    Update 2.4.49 released	2021-09-16
    Affects	<=2.4.48</span>

**fzipitria** <span style="color: grey; font-size: 90%;">13:20:44 UTC</span>

<span style="font-size: 90%;">Apache HTTP Server 2.4.49 Released

September 15, 2021</span>

**dune73** <span style="color: grey; font-size: 90%;">14:32:20 UTC</span>

<span style="font-size: 90%;">Ah, so 49 is out? When I clicked on your link, I got the cached version with the 2.4.48 page. I had seen a new release was in the making, but did not see the announcement yet.</span>

### Fri, Sep 17th, 2021

**dune73** <span style="color: grey; font-size: 90%;">07:06:31 UTC</span>

<span style="font-size: 90%;">There is a new ELK integration for ModSec Audit Logs: [https://github.com/elastic/integrations/pull/1603/files](https://github.com/elastic/integrations/pull/1603/files)
Could somebody with an ELK at hand try this out and report back?</span>

**airween** <span style="color: grey; font-size: 90%;">07:37:52 UTC</span>

<span style="font-size: 90%;">hmm... the new design is very minimalist:
[https://www.modsecurity.org/](https://www.modsecurity.org/)</span>

**dune73** <span style="color: grey; font-size: 90%;">07:58:42 UTC</span>

<span style="font-size: 90%;">What framework did they use for the redesign? It also loads super-fast, I think.</span>

### Sat, Sep 18th, 2021

**dune73** <span style="color: grey; font-size: 90%;">07:19:13 UTC</span>

<span style="font-size: 90%;">We're hosting our next CRS issue chat on Monday. Here is the agenda. I'm a bit busy and therefore would not mind if somebody could look through the issues, do a status and list the ones we should cover on Monday.
[https://github.com/coreruleset/coreruleset/issues/2185](https://github.com/coreruleset/coreruleset/issues/2185)</span>

**maxleske** <span style="color: grey; font-size: 90%;">16:45:06 UTC</span>

<span style="font-size: 90%;">I've tried briefly but I really don't know which issues would qualify for discussion...</span>

### Sun, Sep 19th, 2021

**dune73** <span style="color: grey; font-size: 90%;">14:36:45 UTC</span>

<span style="font-size: 90%;">I see your point. :slightly_smiling_face: That is always hard to assess. It's important to bring up issues where it's time to take a decision as a group. Plus the ones nobody is taking care of. And then I often do the newest ones.</span>

### Mon, Sep 20th, 2021

**dune73** <span style="color: grey; font-size: 90%;">18:23:24 UTC</span>

<span style="font-size: 90%;">8min to the chat. Hope to see as many of you as possible. Agenda is at [https://github.com/coreruleset/coreruleset/issues/2185](https://github.com/coreruleset/coreruleset/issues/2185)</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:28:00 UTC</span>

<span style="font-size: 90%;">Hi all, sorry guys but i can't attend a meeting tonight.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:28:51 UTC</span>

<span style="font-size: 90%;">Hi everyone :wave:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:30:28 UTC</span>

<span style="font-size: 90%;">Hey _@azurIt_, thank you for letting us know.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:30:33 UTC</span>

<span style="font-size: 90%;">Hi _@maxleske_!</span>

**airween** <span style="color: grey; font-size: 90%;">18:30:39 UTC</span>

<span style="font-size: 90%;">hi there!</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:31:03 UTC</span>

<span style="font-size: 90%;">Hello!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:31:08 UTC</span>

<span style="font-size: 90%;">Hello _@airween_ & _@franbuehler_!</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:31:09 UTC</span>

<span style="font-size: 90%;">Good evening!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:31:23 UTC</span>

<span style="font-size: 90%;">Hi _@xanadu_, nice to see you!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:32:31 UTC</span>

<span style="font-size: 90%;">Let's see if _@fzipitria_ is around too. I see _@walter_ coming in.</span>

**walter** <span style="color: grey; font-size: 90%;">18:32:37 UTC</span>

<span style="font-size: 90%;">hi everybody! I’m feeling a bit under the weather and hanging behind my desktop is giving me a headache so I will try to hang on but might log off after an hour or so :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:08 UTC</span>

<span style="font-size: 90%;">Good plan. But this will be a fast one, anyways. (keeping my fingers crossed...)</span>

**walter** <span style="color: grey; font-size: 90%;">18:33:12 UTC</span>

<span style="font-size: 90%;">maybe an hour is a good aim, good meetings usually take an hour..</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:41 UTC</span>

<span style="font-size: 90%;">Paul has excused himself too, so I suggest we get started.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:34:06 UTC</span>

<span style="font-size: 90%;">Maybe first about Trustwave / ModSecurity.</span>

**walter** <span style="color: grey; font-size: 90%;">18:34:36 UTC</span>

<span style="font-size: 90%;">yes!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:18 UTC</span>

<span style="font-size: 90%;">OWASP HQ is interested to take over ModSecurity from Trustwave who made an announcement they would like to hand over development to "the" open source community. Executive director is being involved himself and our role more an assistance function.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:35:32 UTC</span>

<span style="font-size: 90%;">:wave:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:36:21 UTC</span>

<span style="font-size: 90%;">Lead developer Zimmerle is very much in favor of moving ModSec in the direction of OWASP, but we can not know if Trustwave has other plans. The next few weeks will show.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:37:07 UTC</span>

<span style="font-size: 90%;">If you are interested in the details, then please get in touch with _@walter_ , _@fzipitria_ or me via direct message.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:38:24 UTC</span>

<span style="font-size: 90%;">With that being said, let's not lose more time and head over to issues. We covered 10 issues last month. 4 of them are now closed, 6 are pending. Several ones are rescheduled for tonight.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:00 UTC</span>

<span style="font-size: 90%;">Let's look at [#2142](https://github.com/coreruleset/coreruleset/issues/#2142). I'm a bit at a loss here. It's complicated and I think we have hit a roadblock. What do we do?</span>

**walter** <span style="color: grey; font-size: 90%;">18:40:14 UTC</span>

<span style="font-size: 90%;">is there a roadblock, would the latest suggestion not solve it?</span>

**walter** <span style="color: grey; font-size: 90%;">18:40:33 UTC</span>

<span style="font-size: 90%;">it’s kind of a strange RE</span>

**walter** <span style="color: grey; font-size: 90%;">18:41:05 UTC</span>

<span style="font-size: 90%;">and I don’t really understand why the earlier suggestions wouldn’t work :thinking_face:</span>

**walter** <span style="color: grey; font-size: 90%;">18:41:12 UTC</span>

<span style="font-size: 90%;">almost suspecting a modsec3 bug..</span>

**dune73** <span style="color: grey; font-size: 90%;">18:41:37 UTC</span>

<span style="font-size: 90%;">A lot of contradicting statements and I have a hard time twisting my head around. A real PR would probably help. But maybe I've not followed closely enough. Pity Azurit is not around tonight.</span>

**walter** <span style="color: grey; font-size: 90%;">18:42:01 UTC</span>

<span style="font-size: 90%;">I would say assign to azurit and me and we’ll fry this chicken</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:27 UTC</span>

<span style="font-size: 90%;">Sounds like a plan. Thank you.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:45 UTC</span>

<span style="font-size: 90%;">Actually the two of you are already assigned.</span>

**walter** <span style="color: grey; font-size: 90%;">18:42:45 UTC</span>

<span style="font-size: 90%;">I would say it’s not a very high priority issue, the WP site health page is not super critical for running a WP site</span>

**dune73** <span style="color: grey; font-size: 90%;">18:43:17 UTC</span>

<span style="font-size: 90%;">So if you both continue with this, then we can consider this done for tonight. I would just like to get it off the list. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:44:32 UTC</span>

<span style="font-size: 90%;">[#2179](https://github.com/coreruleset/coreruleset/issues/#2179) is about backslash escaping inconsistencies that _@xanadu_ discovered. Two PRs exist (2183 + 2201) that are connected with this, if I am not mistaken.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:45:17 UTC</span>

<span style="font-size: 90%;">Could be close 2179 in favour of these two PRs, are is there more to 2179 that the two PRs can't solve?</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:46:09 UTC</span>

<span style="font-size: 90%;">I think the two PRs will resolve 2179</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:46:17 UTC</span>

<span style="font-size: 90%;">I was planning to re-test everything again to be certain</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:46:20 UTC</span>

<span style="font-size: 90%;">I think the same</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:46:28 UTC</span>

<span style="font-size: 90%;">But I think it is almost there</span>

**dune73** <span style="color: grey; font-size: 90%;">18:47:06 UTC</span>

<span style="font-size: 90%;">Good. I'm fine with leaving it open if you want to continue testing stuff. It's just good to know we have a solution and the issue is really addressed. Thank you for your work on this.</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:47:27 UTC</span>

<span style="font-size: 90%;">[#2201](https://github.com/coreruleset/coreruleset/issues/#2201) needs a second person to give it the okay, I think</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:47:43 UTC</span>

<span style="font-size: 90%;">And [#2183](https://github.com/coreruleset/coreruleset/issues/#2183) needs a tweak to one of the modifications, I think</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:47:49 UTC</span>

<span style="font-size: 90%;">And then it is finished, I hope :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:50 UTC</span>

<span style="font-size: 90%;">Sounds good. Please get in touch if you can't see a volunteer reviewer on these issues. Otherwise we'll assign somebody at the October chat at the latest.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:53 UTC</span>

<span style="font-size: 90%;">[#2167](https://github.com/coreruleset/coreruleset/issues/#2167): This has been lingering, Walter proposes to expand the WP REs a big deal during the retreat. I'm not convinced. So little interest from the WP community to support us in this direction.</span>

**walter** <span style="color: grey; font-size: 90%;">18:51:04 UTC</span>

<span style="font-size: 90%;">well we are running a LOT of wordpress sites, it’s part of my day job to create these exclusions, so for me keeping up-to-date with API changes is part of the day job and I’d love to upstream more of it</span>

**walter** <span style="color: grey; font-size: 90%;">18:51:51 UTC</span>

<span style="font-size: 90%;">but, I’m flexible in how we want to proceed</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:17 UTC</span>

<span style="font-size: 90%;">But would you also want to do this for many additional plugins. Do you use all the top plugins or would you simply add REs for those where you do the work anyways?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:43 UTC</span>

<span style="font-size: 90%;">Azurit seems to use these plugins as well. So he could contribute as well if he's interested.</span>

**walter** <span style="color: grey; font-size: 90%;">18:52:52 UTC</span>

<span style="font-size: 90%;">we could make a wishlist of plugins and it’s usually pretty easy to ‘exercise’ them and have them make all their calls</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:40 UTC</span>

<span style="font-size: 90%;">in any case, the offer stands to significantly expand the RE</span>

**dune73** <span style="color: grey; font-size: 90%;">18:53:59 UTC</span>

<span style="font-size: 90%;">Could this be a side-project that is being launched after we made the RE packages plugins?</span>

**walter** <span style="color: grey; font-size: 90%;">18:55:47 UTC</span>

<span style="font-size: 90%;">yes!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:55:48 UTC</span>

<span style="font-size: 90%;">The issue of 2167 is a PUT request that is kind of an exception when we usually don't allow PUT. So solving 2167 means we need to override the list of permitted http methods. Doing that is more welcome in a plugin than in an official CRS release... :wink:</span>

**walter** <span style="color: grey; font-size: 90%;">18:55:57 UTC</span>

<span style="font-size: 90%;">agreed</span>

**walter** <span style="color: grey; font-size: 90%;">18:56:17 UTC</span>

<span style="font-size: 90%;">I think we do it also for next cloud so there is precedent</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:56:25 UTC</span>

<span style="font-size: 90%;">Yes</span>

**dune73** <span style="color: grey; font-size: 90%;">18:56:28 UTC</span>

<span style="font-size: 90%;">Ah, I was not aware of that.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:56:31 UTC</span>

<span style="font-size: 90%;">Thanks.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:57:25 UTC</span>

<span style="font-size: 90%;">So the course of action could be:
</span>

**walter** <span style="color: grey; font-size: 90%;">18:57:32 UTC</span>

<span style="font-size: 90%;">yes!</span>

**walter** <span style="color: grey; font-size: 90%;">18:58:28 UTC</span>

<span style="font-size: 90%;">maybe a little survey on the modsec mailinglist to identify plugins that are not on my radar (but perhaps they should have, say, 100.000 installs)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:58:59 UTC</span>

<span style="font-size: 90%;">Think so too.</span>

**walter** <span style="color: grey; font-size: 90%;">18:59:02 UTC</span>

<span style="font-size: 90%;">after all there are a LOT of plugins and a lot of them are bad too</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:30 UTC</span>

<span style="font-size: 90%;">The modsec ML is just a very slow place. But maybe that combined with twitter and possibly also a  blog post...</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:58 UTC</span>

<span style="font-size: 90%;">Anyways, good to see we have a plan here now. And given you are assigned to 2167 already, we can expect a PR soon. :slightly_smiling_face:</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:00 UTC</span>

<span style="font-size: 90%;">good idea!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:00:23 UTC</span>

<span style="font-size: 90%;">Next one: [#2187](https://github.com/coreruleset/coreruleset/issues/#2187).</span>

**dune73** <span style="color: grey; font-size: 90%;">19:01:29 UTC</span>

<span style="font-size: 90%;">dev-on-duty has to repeat him-/her-self a lot. The documented 4 cases would probably be enough to address 80% of the questions / issues. So we want to prepare some default responses (in the wiki). That could then be copied / pasted / adjusted and save some time.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:02:11 UTC</span>

<span style="font-size: 90%;">All we need now is somebody to write a these 4 responses as a draft. I'd be happy to refine and finish them, but a draft would help me get going. And it's also better if there are more than 2 eyes working on this. Any volunteer?</span>

**walter** <span style="color: grey; font-size: 90%;">19:02:43 UTC</span>

<span style="font-size: 90%;">not all at once :blush: </span>

**dune73** <span style="color: grey; font-size: 90%;">19:03:39 UTC</span>

<span style="font-size: 90%;">We'll. Maybe need to get going myself here, nevertheless. :slightly_smiling_face: Nevermind.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:03:58 UTC</span>

<span style="font-size: 90%;">I can write drafts. Shouldn't be too much work.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:04:23 UTC</span>

<span style="font-size: 90%;">Thank you _@maxleske_. I agree. And thank you.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:04:44 UTC</span>

<span style="font-size: 90%;">The target audience would be Stackoverflow or similar, correct</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:04:46 UTC</span>

<span style="font-size: 90%;">?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:05:17 UTC</span>

<span style="font-size: 90%;">Primarily GH issues, but then SO and the like. SO questions tend to be more diverse, though.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:05:41 UTC</span>

<span style="font-size: 90%;">Anyways. Let's move on to [#2171](https://github.com/coreruleset/coreruleset/issues/#2171). This is the FP in question: (Condensing this was quite a bit of work ...)
curl [http://localhost](http://localhost) --data-raw 'foo=F%C3%BChrung%3E'</span>

**dune73** <span style="color: grey; font-size: 90%;">19:06:08 UTC</span>

<span style="font-size: 90%;">This is German Führung></span>

**walter** <span style="color: grey; font-size: 90%;">19:07:06 UTC</span>

<span style="font-size: 90%;">is this the same issue that haunted us with the Russian ц or what was it..</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:07:20 UTC</span>

<span style="font-size: 90%;">Isn't this the rule we (you!!) solved Max??</span>

**dune73** <span style="color: grey; font-size: 90%;">19:07:21 UTC</span>

<span style="font-size: 90%;">And somebody chimed in an stated Cambodian triggers this too. Not sure about the Russian letter.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:07:40 UTC</span>

<span style="font-size: 90%;">Yes, exactly Walter. I hope this one should be resolved now.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:08:04 UTC</span>

<span style="font-size: 90%;">Oh, awesome. That would be a relief. Would you mind testing this against the fix?</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:08:23 UTC</span>

<span style="font-size: 90%;">I can try to test it, yes.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:08:34 UTC</span>

<span style="font-size: 90%;">I self-assign it.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:09:03 UTC</span>

<span style="font-size: 90%;">The German, the Cambodian and Russian? (please)</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:09:52 UTC</span>

<span style="font-size: 90%;">I don't know if I can reproduce and test them.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:09:53 UTC</span>

<span style="font-size: 90%;">Not sure that's the same rule... Let me know what you find _@franbuehler_ and I can help.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:10:11 UTC</span>

<span style="font-size: 90%;">Ok. It's the same rule, yes:
[https://github.com/coreruleset/coreruleset/pull/2107](https://github.com/coreruleset/coreruleset/pull/2107)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:10:43 UTC</span>

<span style="font-size: 90%;">The cambodian / khmer has an example in the issue. The Russian stuff must be around somewhere ... _@walter_?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:11:52 UTC</span>

<span style="font-size: 90%;">Let's see what you can do and if we're lucky we can close the issue. Thank you.</span>

**walter** <span style="color: grey; font-size: 90%;">19:11:56 UTC</span>

<span style="font-size: 90%;">I can find some work on this same rule for Russian characters here: [https://github.com/coreruleset/coreruleset/commit/d7e0cf2e94db2700302609475f358e531a76df67](https://github.com/coreruleset/coreruleset/commit/d7e0cf2e94db2700302609475f358e531a76df67)</span>

**walter** <span style="color: grey; font-size: 90%;">19:12:18 UTC</span>

<span style="font-size: 90%;">so apparently, we’re not quite done yet with it :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:12:22 UTC</span>

<span style="font-size: 90%;">[#2170](https://github.com/coreruleset/coreruleset/issues/#2170): We have a solution and we only need a simple PR here. Volunteers?</span>

**walter** <span style="color: grey; font-size: 90%;">19:13:05 UTC</span>

<span style="font-size: 90%;">yes, the PR is simple, but its side effects could be tricky. we must make sure to test this for a long time on real traffic. (I can do that)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:52 UTC</span>

<span style="font-size: 90%;">So this PR is a candidate for the incubator as well?</span>

**walter** <span style="color: grey; font-size: 90%;">19:13:53 UTC</span>

<span style="font-size: 90%;">I would appreciate a ping on the PR so I can run it on my systems</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:28 UTC</span>

<span style="font-size: 90%;">Actually, I already have a note about 2170 and incubator.</span>

**walter** <span style="color: grey; font-size: 90%;">19:15:44 UTC</span>

<span style="font-size: 90%;">since there are no offers, shall I just make this PR then?</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:07 UTC</span>

<span style="font-size: 90%;">I’m overloaded but it’s a small one…</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:22 UTC</span>

<span style="font-size: 90%;">If you have time? But you have a ton of things assigned to you.... [https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Alifeforms](https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Alifeforms)</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:30 UTC</span>

<span style="font-size: 90%;">Yes, I know :disappointed:</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:16:31 UTC</span>

<span style="font-size: 90%;">Is it just writing a stricter sibling?</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:53 UTC</span>

<span style="font-size: 90%;">yes, a separate copy of the rule at paranoia level 2 that will inspect the REQUEST_FILENAME</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:17:19 UTC</span>

<span style="font-size: 90%;">That sounds doable. I am happy to take a look and create a PR</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:28 UTC</span>

<span style="font-size: 90%;">Thank you very much.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:37 UTC</span>

<span style="font-size: 90%;">2 more to go and 13 min on the clock.</span>

**walter** <span style="color: grey; font-size: 90%;">19:17:42 UTC</span>

<span style="font-size: 90%;">awesome! I will keep an eye on it and try it out when it’s ready</span>

**dune73** <span style="color: grey; font-size: 90%;">19:18:11 UTC</span>

<span style="font-size: 90%;">[#2166](https://github.com/coreruleset/coreruleset/issues/#2166): This is another issue currently assigned to Walter, but taking it from his shoulders might speed up other things. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:18:50 UTC</span>

<span style="font-size: 90%;">_@theMiddle_ added more bypasses here, but they are caught by other rules.</span>

**walter** <span style="color: grey; font-size: 90%;">19:18:58 UTC</span>

<span style="font-size: 90%;">oh. yeah, but I really think this is probably much harder for people who did not write this rule…</span>

**walter** <span style="color: grey; font-size: 90%;">19:19:08 UTC</span>

<span style="font-size: 90%;">but I have an idea of how I want to solve it</span>

**walter** <span style="color: grey; font-size: 90%;">19:19:11 UTC</span>

<span style="font-size: 90%;">I just need the time!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:32 UTC</span>

<span style="font-size: 90%;">That is correct. This issue is a tricky one.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:27 UTC</span>

<span style="font-size: 90%;">OK, maybe best to leave this in your capable hands then.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:52 UTC</span>

<span style="font-size: 90%;">Which brings us to [#1943](https://github.com/coreruleset/coreruleset/issues/#1943), which has been open for quite some time.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:21:21 UTC</span>

<span style="font-size: 90%;">_@maxleske_ and _@franbuehler_ have been working on these cyrillic letters. If we're lucky this is solved already, I did not check.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:22:03 UTC</span>

<span style="font-size: 90%;">This is an other rule, not 941130, unfortunately...</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:13 UTC</span>

<span style="font-size: 90%;">Too bad. :slightly_smiling_face:</span>

**walter** <span style="color: grey; font-size: 90%;">19:22:21 UTC</span>

<span style="font-size: 90%;">oh you are right! this is
941120</span>

**dune73** <span style="color: grey; font-size: 90%;">19:22:27 UTC</span>

<span style="font-size: 90%;">I was not sure if you had worked on more than one.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:22:36 UTC</span>

<span style="font-size: 90%;">O I did not see that people tagged me in the issue, sorry for that!!</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:23:03 UTC</span>

<span style="font-size: 90%;">ah these encoding issues are so painful</span>

**walter** <span style="color: grey; font-size: 90%;">19:23:46 UTC</span>

<span style="font-size: 90%;">`ONB =We could workaround this perhaps by being less strict, onXXX= event handlers will usually require more letters, so why would onB= match</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:23:56 UTC</span>

<span style="font-size: 90%;">That looks really weird... I'll self assign and take a look too. I have some experience with encoding issues</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:06 UTC</span>

<span style="font-size: 90%;">Yes, they really are. Or rather: We have regex nerds that know no pain when it comes to regexes, but we have yet to find an encoding afficionado.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:24 UTC</span>

<span style="font-size: 90%;">Thank you _@maxleske_!</span>

**walter** <span style="color: grey; font-size: 90%;">19:24:45 UTC</span>

<span style="font-size: 90%;">cool!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:25:43 UTC</span>

<span style="font-size: 90%;">This was the list of issues I put on the agenda... Anything else you want to cover? There are two new issues, just in case...</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:30 UTC</span>

<span style="font-size: 90%;">[#2205](https://github.com/coreruleset/coreruleset/issues/#2205) and [#2206](https://github.com/coreruleset/coreruleset/issues/#2206). One is the opportunity to create a new higher PL rule for SMTP injections ...</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:27:23 UTC</span>

<span style="font-size: 90%;">I will self-assign the Windows triple dot, ok??</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:38 UTC</span>

<span style="font-size: 90%;">:tada:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:27:45 UTC</span>

<span style="font-size: 90%;">Sure thing</span>

**dune73** <span style="color: grey; font-size: 90%;">19:28:32 UTC</span>

<span style="font-size: 90%;">Good. If there is nothing else, then I suggest we close this for tonight.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:28:48 UTC</span>

<span style="font-size: 90%;">:clap:</span>

**walter** <span style="color: grey; font-size: 90%;">19:28:51 UTC</span>

<span style="font-size: 90%;">this is a miracle - a CRS meeting that ended within the allotted time?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:04 UTC</span>

<span style="font-size: 90%;">Your headache does wonders...</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:13 UTC</span>

<span style="font-size: 90%;">haha yes</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:27 UTC</span>

<span style="font-size: 90%;">then I will sign off for a short evening walk catching pokemon and then off to bed early :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:38 UTC</span>

<span style="font-size: 90%;">In fact you remember the time where nobody took charge of the agenda (we did not have one!) and it would just linger for hours ...</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:29:41 UTC</span>

<span style="font-size: 90%;">get well soon :face_with_head_bandage:</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:47 UTC</span>

<span style="font-size: 90%;">yes, the agenda rocks</span>

**walter** <span style="color: grey; font-size: 90%;">19:29:56 UTC</span>

<span style="font-size: 90%;">a meeting is nothing without an agenda and meeting notes</span>

**walter** <span style="color: grey; font-size: 90%;">19:30:01 UTC</span>

<span style="font-size: 90%;">you might as well not hold it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:14 UTC</span>

<span style="font-size: 90%;">Absolutely. A meeting without notes never happened.</span>

**walter** <span style="color: grey; font-size: 90%;">19:30:20 UTC</span>

<span style="font-size: 90%;">thank you for setting them up so professionally</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:30:48 UTC</span>

<span style="font-size: 90%;">Yes, thank you!!</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:31:21 UTC</span>

<span style="font-size: 90%;">Good night everyone :wave:</span>

**walter** <span style="color: grey; font-size: 90%;">19:32:00 UTC</span>

<span style="font-size: 90%;">speak to you in 2 weeks! hopefully with lots of my issues closed :see_no_evil: I blocked 3 afternoons in my calendar so there will be time to kick ass!</span>

**walter** <span style="color: grey; font-size: 90%;">19:32:13 UTC</span>

<span style="font-size: 90%;">bye!</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:32:27 UTC</span>

<span style="font-size: 90%;">Good night!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:29 UTC</span>

<span style="font-size: 90%;">Awesome _@walter_</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:37 UTC</span>

<span style="font-size: 90%;">Good night everybody. Have a good day _@fzipitria_</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:32:40 UTC</span>

<span style="font-size: 90%;">Bye</span>

**airween** <span style="color: grey; font-size: 90%;">19:32:48 UTC</span>

<span style="font-size: 90%;">good night!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:34:59 UTC</span>

<span style="font-size: 90%;">good night!</span>

### Tue, Sep 21st, 2021

**airween** <span style="color: grey; font-size: 90%;">08:10:46 UTC</span>

<span style="font-size: 90%;">help this guy with bug reports, issues, ideas...

[https://gitlab.com/coroner/cryptolyzer](https://gitlab.com/coroner/cryptolyzer)

He is one of the author of the Zorp Firewall suite (it's released before a year of ModSecurity :slightly_smiling_face:)</span>

**xanadu** <span style="color: grey; font-size: 90%;">21:57:32 UTC</span>

<span style="font-size: 90%;">Hmm. I created a PR which modifies a rule and adds a new test. The new test works fine using the Python testing framework</span>

**xanadu** <span style="color: grey; font-size: 90%;">21:57:59 UTC</span>

<span style="font-size: 90%;">Now, for some reason I don't understand, the Go testing framework on GitHub is complaining, but for totally unrelated tests that I have not modified</span>

**xanadu** <span style="color: grey; font-size: 90%;">21:58:28 UTC</span>

<span style="font-size: 90%;">Would someone who understands the Go testing be happy to take a look? I'm not sure where to start in troubleshooting this</span>

**xanadu** <span style="color: grey; font-size: 90%;">21:58:30 UTC</span>

<span style="font-size: 90%;">[https://github.com/coreruleset/coreruleset/pull/2208](https://github.com/coreruleset/coreruleset/pull/2208)</span>

**fzipitria** <span style="color: grey; font-size: 90%;">22:05:04 UTC</span>

<span style="font-size: 90%;">Sure, will take a look</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:07:26 UTC</span>

<span style="font-size: 90%;">Thanks!</span>

### Wed, Sep 22nd, 2021

**fzipitria** <span style="color: grey; font-size: 90%;">15:52:26 UTC</span>

<span style="font-size: 90%;">Looks like both failed, go-ftw and ftw. Will see why</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:26:50 UTC</span>

<span style="font-size: 90%;">Ooh, interesting</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:48:09 UTC</span>

<span style="font-size: 90%;">_@fzipitria_ Okay: I just ran the entire set of regression tests locally using my branch, with ftw  (I only tested my new test last night, not everything).</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:48:55 UTC</span>

<span style="font-size: 90%;">All green, just a warning about a deprecated Python function
2510 passed, 1 warnings in 959.82 seconds</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:54:48 UTC</span>

<span style="font-size: 90%;">Excellent</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:58:22 UTC</span>

<span style="font-size: 90%;">I'm trying to test go-ftw locally, but I have never been able to make it work. Is there something obvious I'm missing?</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:58:36 UTC</span>

<span style="font-size: 90%;">➕ run 2510 total tests in 49.699491826s
⏭  skept 7 tests
👎 2244 test(s) failed to run: ["911100-5" "911100-6" "911100-7"…</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:59:06 UTC</span>

<span style="font-size: 90%;">Some tests work fine:
running 942190-39: ✔ passed in 9.90695ms</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:59:14 UTC</span>

<span style="font-size: 90%;">Try this</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:59:19 UTC</span>

<span style="font-size: 90%;">export TZ=</span>

**xanadu** <span style="color: grey; font-size: 90%;">17:59:24 UTC</span>

<span style="font-size: 90%;">Ooooooooh</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:59:45 UTC</span>

<span style="font-size: 90%;">Many times the problem is that most of the logs tests fail</span>

**fzipitria** <span style="color: grey; font-size: 90%;">17:59:52 UTC</span>

<span style="font-size: 90%;">Because it is checking timezone</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:00:06 UTC</span>

<span style="font-size: 90%;">But there apache logs in UTC always</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:00:58 UTC</span>

<span style="font-size: 90%;">➕ run 2510 total tests in 51.331539048s
⏭  skept 7 tests
🎉 All tests successful!</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:01:04 UTC</span>

<span style="font-size: 90%;">:smile:</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:01:08 UTC</span>

<span style="font-size: 90%;">Thank you!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:01:10 UTC</span>

<span style="font-size: 90%;">:thinking_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:01:17 UTC</span>

<span style="font-size: 90%;">I need to add a proper warning</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:01:22 UTC</span>

<span style="font-size: 90%;">I still fall there sometimes</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:01:25 UTC</span>

<span style="font-size: 90%;">That normally takes 13 minutes with ftw, this is so much better :smile:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:01:43 UTC</span>

<span style="font-size: 90%;">And you are probably in Mac + docker, right?</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:01:52 UTC</span>

<span style="font-size: 90%;">Linux + Docker</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:01:58 UTC</span>

<span style="font-size: 90%;">Huh</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:02:01 UTC</span>

<span style="font-size: 90%;">Weird</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:02:11 UTC</span>

<span style="font-size: 90%;">In my Linux was like ~ 23 secs</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:02:22 UTC</span>

<span style="font-size: 90%;">But Mac was a pain</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:02:32 UTC</span>

<span style="font-size: 90%;">Like 1 minute and a half :rolling_on_the_floor_laughing:</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:02:46 UTC</span>

<span style="font-size: 90%;">Ah, interesting</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:03:29 UTC</span>

<span style="font-size: 90%;">Will add something to go-ftw to check for this TZ problems and warn</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:06:00 UTC</span>

<span style="font-size: 90%;">So that's both ftw and go-ftw working (passing) locally for branch 941101_add_request_filename. I can only think, whatever is causing an error with the PR on GitHub must be a quirk with how the tests are run on GitHub</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:09:06 UTC</span>

<span style="font-size: 90%;">(P.s. that go-ftw test was against logs / Docker images sitting on an HDD. Maybe that's what makes it a lot slower.)</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:26:08 UTC</span>

<span style="font-size: 90%;">Ahhh</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:26:21 UTC</span>

<span style="font-size: 90%;">Maybe that’s why is “so” slow :wink:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:27:10 UTC</span>

<span style="font-size: 90%;">I don’t know if you rebased on top of latest v3.4/dev, but if not, maybe try that and push again</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:50:25 UTC</span>

<span style="font-size: 90%;">Hmm, I think there is something else wrong</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:51:05 UTC</span>

<span style="font-size: 90%;">The PR is based off of the current state of the v3.4/dev branch (commit [cf565f0](https://github.com/coreruleset/coreruleset/commit/cf565f05d543486ecbea989522ade1517ddadb86))</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:51:48 UTC</span>

<span style="font-size: 90%;">As a test, I modified the PR so that it only adds space characters to a couple of files, and otherwise nothing is changed (no rule changes, no test changes). A bunch of tests are still failing</span>

**fzipitria** <span style="color: grey; font-size: 90%;">23:03:25 UTC</span>

<span style="font-size: 90%;">That's why I was thinking on the containers</span>

### Fri, Sep 24th, 2021

**dune73** <span style="color: grey; font-size: 90%;">07:28:59 UTC</span>

<span style="font-size: 90%;">Could a modsec3 user please check out the following:

The libinjection operator (-> 942100) leaves msg and data empty according to a student in my class:

 ModSecurity: Warning. detected SQLi using libinjection. [file
"/etc/nginx/modsec/crs/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [line "45"] [id "942100"] [rev
""] [msg ""] [data ""] [severity "0"] [ver "OWASP_CRS/3.3.2"] [maturity "0"] [accuracy "0"] [hostname
"127.0.0.1"] [uri "/foo.html"] [unique_id "1632323627"] [ref "v18,6"]</span>

**airween** <span style="color: grey; font-size: 90%;">07:39:25 UTC</span>

<span style="font-size: 90%;">curl -v -X POST -d "var=1234 OR 1=1" '[http://localhost](http://localhost)'in the log:
$ grep 942100 /var/log/nginx/error.log 
2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. detected SQLi using libinjection. [file "/home/airween/src/coreruleset/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [line "46"] [id "942100"] [rev ""] [msg ""] [data ""] [severity "0"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref "v140,11"], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"

2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. detected SQLi using libinjection. [file "/home/airween/src/coreruleset/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [line "46"] [id "942100"] [rev ""] [msg ""] [data ""] [severity "0"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref "v140,11"], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"</span>

**airween** <span style="color: grey; font-size: 90%;">07:40:09 UTC</span>

<span style="font-size: 90%;">in case of other rules:
$ grep 949110 /var/log/nginx/error.log 
2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. Matched "Operator `Ge' with parameter `5' against variable `TX:ANOMALY_SCORE' (Value: `15' ) [file "/home/airween/src/coreruleset/rules/REQUEST-949-BLOCKING-EVALUATION.conf"] [line "139"] [id "949110"] [rev ""] [msg "Inbound Anomaly Score Exceeded (Total Score: 15)"] [data ""] [severity "2"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-generic"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref ""], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"

2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. Matched "Operator `Ge' with parameter `5' against variable `TX:ANOMALY_SCORE' (Value: `15' ) [file "/home/airween/src/coreruleset/rules/REQUEST-949-BLOCKING-EVALUATION.conf"] [line "139"] [id "949110"] [rev ""] [msg "Inbound Anomaly Score Exceeded (Total Score: 15)"] [data ""] [severity "2"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-generic"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref ""], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"</span>

**airween** <span style="color: grey; font-size: 90%;">07:40:24 UTC</span>

<span style="font-size: 90%;">msg is filled at other rule</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:41:39 UTC</span>

<span style="font-size: 90%;">_@dune73_ yes, I've the same problem in my prod</span>

**airween** <span style="color: grey; font-size: 90%;">07:41:49 UTC</span>

<span style="font-size: 90%;">okay, this was a wrong example, rule 942390 fills both field:
$ grep 942390  /var/log/nginx/error.log 

2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. Matched "Operator `Rx' with parameter `(?:\b(?:(?i:xor)\b\s+(?:'[^=]{1,10}'(?:\s*?[=<>])?|\d{1,10}(?:\s*?[=<>])?)|(?i:or)\b\s+(?:'[^=]{1,10}'(?:\s*?[=<>])?|\d{1,10}(?:\s*?[=<>])?))|(?i:\bor\b ?[\'\"][^=]{1,10}[\'\"] ?[=<>]+)|(?i:'\s+xor\s+ (79 characters omitted)' against variable `ARGS:var' (Value: `1234 OR 1=1' ) [file "/home/airween/src/coreruleset/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [line "1029"] [id "942390"] [rev ""] [msg "SQL Injection Attack"] [data "Matched Data: OR 1= found within ARGS:var: 1234 OR 1=1"] [severity "2"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-sqli"] [tag "OWASP_CRS"] [tag "capec/1000/152/248/66"] [tag "PCI/6.5.2"] [tag "paranoia-level/2"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref "o5,5v140,11t:urlDecodeUni"], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"

2021/09/24 09:37:03 [info] 101603[[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)](https://github.com/coreruleset/coreruleset/issues/[#101603](https://github.com/coreruleset/coreruleset/issues/#101603)): *1 ModSecurity: Warning. Matched "Operator `Rx' with parameter `(?:\b(?:(?i:xor)\b\s+(?:'[^=]{1,10}'(?:\s*?[=<>])?|\d{1,10}(?:\s*?[=<>])?)|(?i:or)\b\s+(?:'[^=]{1,10}'(?:\s*?[=<>])?|\d{1,10}(?:\s*?[=<>])?))|(?i:\bor\b ?[\'\"][^=]{1,10}[\'\"] ?[=<>]+)|(?i:'\s+xor\s+ (79 characters omitted)' against variable `ARGS:var' (Value: `1234 OR 1=1' ) [file "/home/airween/src/coreruleset/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [line "1029"] [id "942390"] [rev ""] [msg "SQL Injection Attack"] [data "Matched Data: OR 1= found within ARGS:var: 1234 OR 1=1"] [severity "2"] [ver "OWASP_CRS/3.4.0-dev"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-sqli"] [tag "OWASP_CRS"] [tag "capec/1000/152/248/66"] [tag "PCI/6.5.2"] [tag "paranoia-level/2"] [hostname "::1"] [uri "/"] [unique_id "1632469023"] [ref "o5,5v140,11t:urlDecodeUni"], client: ::1, server: _, request: "POST / HTTP/1.1", host: "localhost"</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:41:52 UTC</span>

<span style="font-size: 90%;">I didn't find a way to reproduce yet</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:42:36 UTC</span>

<span style="font-size: 90%;">But I've some empty message from time to time for 942100</span>

**dune73** <span style="color: grey; font-size: 90%;">07:46:16 UTC</span>

<span style="font-size: 90%;">Is this a known bug? Is there a bug report or should I file one?</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:48:52 UTC</span>

<span style="font-size: 90%;">to be honest idk, and I’ve not checked if with the latest commit it is solved, let me check on my logs</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:51:06 UTC</span>

<span style="font-size: 90%;">yep, still there</span>

**airween** <span style="color: grey; font-size: 90%;">07:51:22 UTC</span>

<span style="font-size: 90%;">there is a similar issue, but I do not think that is good for here:
[https://github.com/SpiderLabs/ModSecurity/issues/2573](https://github.com/SpiderLabs/ModSecurity/issues/2573)

because the issue reports only rules with multimatch action</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:51:30 UTC</span>

<span style="font-size: 90%;"></span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:51:47 UTC</span>

<span style="font-size: 90%;">no message, no data</span>

**dune73** <span style="color: grey; font-size: 90%;">07:57:27 UTC</span>

<span style="font-size: 90%;">Thank you guys for the quick reaction and checks. This helps. I'll file a bug report.</span>

**dune73** <span style="color: grey; font-size: 90%;">09:23:11 UTC</span>

<span style="font-size: 90%;">I'll be speaking about CRS later today at the free OWASP 20th anniversary event. Late registrations via: [https://www.eventbrite.com/e/owasps-20th-anniversary-event-celebration-tickets-152915084133](https://www.eventbrite.com/e/owasps-20th-anniversary-event-celebration-tickets-152915084133)</span>

**dune73** <span style="color: grey; font-size: 90%;">09:59:58 UTC</span>

<span style="font-size: 90%;">Love my latest slide :innocent:</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:55:45 UTC</span>

<span style="font-size: 90%;">Just got this!
User-Agent: () { :; }; echo 93e4r0-CVE-2014-6271: true;echo;echo;</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:55:52 UTC</span>

<span style="font-size: 90%;">Was catched on PL1.</span>

**azurIt** <span style="color: grey; font-size: 90%;">12:59:53 UTC</span>

<span style="font-size: 90%;">Referer: () { _; } >_[$($())] { echo 93e4r0-CVE-2014-6278: true; echo;echo; }</span>

**dune73** <span style="color: grey; font-size: 90%;">13:51:31 UTC</span>

<span style="font-size: 90%;">Going live in 10 minnutes on the OWASP anniversary event. You can still register if you want.</span>

### Sat, Sep 25th, 2021

**theMiddle** <span style="color: grey; font-size: 90%;">08:00:41 UTC</span>

<span style="font-size: 90%;">:+1::+1::+1: waiting for _@dune73_ talk at RomHack!!</span>

**dune73** <span style="color: grey; font-size: 90%;">08:06:11 UTC</span>

<span style="font-size: 90%;">And you're all so jealous because I'm the first CRS dev who has met theMiddle in real life. hehe.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">08:42:19 UTC</span>

<span style="font-size: 90%;">Ahahaha</span>

**dune73** <span style="color: grey; font-size: 90%;">15:50:05 UTC</span>

<span style="font-size: 90%;">Also lovely conference with lots of cheerful Italians that congratulate you for your talk afterwards. Very unlike other conferences, where you get zero feedback. Lots of ModSec users in the audience, many know CRS, very few are using the right approach to tuning, so they are stuck in monitoring mode forever... Invited them all to take a look at my tutorials which they did not know...</span>

### Wed, Sep 29th, 2021

**airween** <span style="color: grey; font-size: 90%;">13:07:41 UTC</span>

<span style="font-size: 90%;">[oh](https://github.com/SpiderLabs/ModSecurity-nginx/issues/228):

Bless the good people at DigitalWave, we now have a repository and a working ModSecuriy on our servers! Thanks Airween.

:heart:</span>

### Thu, Sep 30th, 2021

**Chris Holt** <span style="color: grey; font-size: 90%;">16:03:28 UTC</span>

<span style="font-size: 90%;">Hello everyone! I'm interested to learn about how the CRS team handles security bug submissions.
</span>

**Chris Holt** <span style="color: grey; font-size: 90%;">16:06:37 UTC</span>

<span style="font-size: 90%;">If there's someone or a group of folks I can speak to privately, I have a proposal I'd like to discuss that requires answers to these questions.</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">18:17:15 UTC</span>

<span style="font-size: 90%;">Hi Chris, you may find the info in GitHub [https://github.com/coreruleset/coreruleset/blob/v3.4/dev/SECURITY.md](https://github.com/coreruleset/coreruleset/blob/v3.4/dev/SECURITY.md) in general vulnerabilities can be reported at  [security@coreruleset.org](mailto:security@coreruleset.org) and non-vulnerability related issues via Github.
I don't know if there are stats on how many real vulnerabilities are reported per year, _@dune73_ may be able to elaborate further on that.
You may also search for CVE related to owasp core rule set, there are like 1 (2021), 2 (2020), 6 (2019), 1 (2018) . You can also look at the project blog [https://coreruleset.org/category/blog/](https://coreruleset.org/category/blog/).</span>

↳ **SpartanTri** <span style="color: grey; font-size: 90%;">18:18:19 UTC</span>

<span style="font-size: 90%;">Can you elaborate on what do you mean with surges and problems?</span>

↳ **Chris Holt** <span style="color: grey; font-size: 90%;">18:38:33 UTC</span>

<span style="font-size: 90%;">I mean that, if the standard time commitment available supports addressing 2 issues per month, at what point is there too much influx. 4/mo? 10/mo?

Is it OK if that kind of a surge appears for one or two months only/</span>

↳ **dune73** <span style="color: grey; font-size: 90%;">20:53:37 UTC</span>

<span style="font-size: 90%;">Hey _@Chris Holt_, could we discuss this via email perhaps?</span>

↳ **Chris Holt** <span style="color: grey; font-size: 90%;">20:53:49 UTC</span>

<span style="font-size: 90%;">sure thing!</span>

↳ **Chris Holt** <span style="color: grey; font-size: 90%;">20:54:08 UTC</span>

<span style="font-size: 90%;">[chris.holt@yahooinc.com](mailto:chris.holt@yahooinc.com) if you want to start a thread with me</span>

### Mon, Oct 4th, 2021

**dune73** <span style="color: grey; font-size: 90%;">05:40:47 UTC</span>

<span style="font-size: 90%;">Dear all, it's meeting time later today. Please find the agenda at
[https://github.com/coreruleset/coreruleset/issues/2197](https://github.com/coreruleset/coreruleset/issues/2197)
I'm teaching all day, hope I can still fill in the PRs.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:14:44 UTC</span>

<span style="font-size: 90%;">15min to the meeting. Prepared the agenda now. There seems to be a serious problems with many, many PRs failing the tests. We need to investigate this our the queue will be clogged. Also: The meeting seems to be a tough one. Quite a few intense discussions are waiting for us.</span>

**azurIt** <span style="color: grey; font-size: 90%;">18:30:07 UTC</span>

<span style="font-size: 90%;">Sorry friends, i cannot attend todays meeting.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:30:50 UTC</span>

<span style="font-size: 90%;">Good evening. I'm around for the next 90 minutes, but will have to dash away after that.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:31:02 UTC</span>

<span style="font-size: 90%;">Hello!</span>

**nerrehmit** <span style="color: grey; font-size: 90%;">18:31:22 UTC</span>

<span style="font-size: 90%;">Hi everybody! Glad to be able to join once again. Will mostly be listening in :slightly_smiling_face:</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:31:40 UTC</span>

<span style="font-size: 90%;">Good evening, all</span>

**walter** <span style="color: grey; font-size: 90%;">18:31:51 UTC</span>

<span style="font-size: 90%;">hello</span>

**csanders** <span style="color: grey; font-size: 90%;">18:31:51 UTC</span>

<span style="font-size: 90%;">howdy!</span>

**airween** <span style="color: grey; font-size: 90%;">18:31:55 UTC</span>

<span style="font-size: 90%;">hi all</span>

**theMiddle** <span style="color: grey; font-size: 90%;">18:32:10 UTC</span>

<span style="font-size: 90%;">hello!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:32:30 UTC</span>

<span style="font-size: 90%;">Hello everybody and hi _@nerrehmit_! Long time no see!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:33:41 UTC</span>

<span style="font-size: 90%;">The announcement by TW that they will be pulling out of ModSec has caused quite a bit of unrest and it killed a lot of my planning. So we're miles behind with the dev retreat.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:33:42 UTC</span>

<span style="font-size: 90%;">Hi</span>

**dune73** <span style="color: grey; font-size: 90%;">18:34:00 UTC</span>

<span style="font-size: 90%;">The most inportant infos are here: [https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2021-Infos](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2021-Infos)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:34:40 UTC</span>

<span style="font-size: 90%;">The program and all the rest is still in the making, thankfully _@fzipitria_ and _@airween_ are now taking the planning into their hands, since I seem to be overly occupied.</span>

**emphazer** <span style="color: grey; font-size: 90%;">18:34:58 UTC</span>

<span style="font-size: 90%;">good evening!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:20 UTC</span>

<span style="font-size: 90%;">The good news is that OWASP is seriously interested to work with TW on a TW->OWASP migration for ModSec. We will see how this pans out. Right now it's in the OWASP executive directors office.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:35:30 UTC</span>

<span style="font-size: 90%;">Hi _@emphazer_ and _@maxleske_!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:35:43 UTC</span>

<span style="font-size: 90%;">Hi all!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:37:01 UTC</span>

<span style="font-size: 90%;">So tonight's agenda is at [https://github.com/coreruleset/coreruleset/issues/2197](https://github.com/coreruleset/coreruleset/issues/2197)</span>

**dune73** <span style="color: grey; font-size: 90%;">18:37:43 UTC</span>

<span style="font-size: 90%;">There are quite a few open questions. Everybody seems to like sharp and short meetings. But tonight it's really challening to go under 1h.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:38:09 UTC</span>

<span style="font-size: 90%;">So we have TW's announcement. Link in the agenda. I reckon you are informed about this.</span>

**walter** <span style="color: grey; font-size: 90%;">18:38:10 UTC</span>

<span style="font-size: 90%;">I have a maintenance tonight so let’s try :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:38:32 UTC</span>

<span style="font-size: 90%;">I'm not betting on this, but OK. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:39:50 UTC</span>

<span style="font-size: 90%;">One thing that we should note is that _@zimmerle_ has been very forthcoming with this. He explained himself in several separate calls and he ensured we get his support for breathing new live into ModSec. Ideally within OWASP. Yet he also just left TW, so his influence is limited. Yet this support has been very valuable in getting this set up.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:40:53 UTC</span>

<span style="font-size: 90%;">Additional stuff: Swiss Post has published a very interesting doc about running CRS and tuning in for high security setups. The publication was kind of coordinated with a presentation I did at RomHack2021 10 days ago, where I gave additional context. The video is also linked.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:41:11 UTC</span>

<span style="font-size: 90%;">And then there seems to be a new pull request for better CRS / ModSec integration into ELK. Link provided.</span>

**walter** <span style="color: grey; font-size: 90%;">18:41:23 UTC</span>

<span style="font-size: 90%;">yeah I checked that out - very cool!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:41:33 UTC</span>

<span style="font-size: 90%;">Regarding this, I would like to say a public big thanks to _@zimmerle_</span>

**dune73** <span style="color: grey; font-size: 90%;">18:41:37 UTC</span>

<span style="font-size: 90%;">The ELK stuff?</span>

**walter** <span style="color: grey; font-size: 90%;">18:41:57 UTC</span>

<span style="font-size: 90%;">yes many thanks to _@zimmerle_ and well wishes on the next challenge :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">18:42:10 UTC</span>

<span style="font-size: 90%;">s/challenge/&s/</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:42:13 UTC</span>

<span style="font-size: 90%;">definitely the best for him in his next endeavours</span>

**dune73** <span style="color: grey; font-size: 90%;">18:44:11 UTC</span>

<span style="font-size: 90%;">With that being said, let's move in direction of our PRs. Quite a few would be ready to be merged, but we have some severe test issues. The tests are failing on several PRs.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:44:36 UTC</span>

<span style="font-size: 90%;">Does anybody have a clue what we can do about this. Without a solution there, the entire PR queue will be clogged very soon.</span>

**walter** <span style="color: grey; font-size: 90%;">18:45:11 UTC</span>

<span style="font-size: 90%;">I have no clue, but it’s very troubling</span>

**walter** <span style="color: grey; font-size: 90%;">18:45:47 UTC</span>

<span style="font-size: 90%;">are they also failing in go-ftw?</span>

**walter** <span style="color: grey; font-size: 90%;">18:46:03 UTC</span>

<span style="font-size: 90%;">as mentioned earlier, I can’t get to seem the vanilla FTW stable..</span>

**airween** <span style="color: grey; font-size: 90%;">18:46:23 UTC</span>

<span style="font-size: 90%;">_@fzipitria_ wrote me a few days ago that this PR solves this:
[https://github.com/coreruleset/coreruleset/pull/2188/files](https://github.com/coreruleset/coreruleset/pull/2188/files)</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">18:46:27 UTC</span>

<span style="font-size: 90%;">Are the tests failing locally or just in the automated PR test process?</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:46:39 UTC</span>

<span style="font-size: 90%;">Passing locally; failing in GitHub</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:46:49 UTC</span>

<span style="font-size: 90%;">For those who have pending PRs</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:46:59 UTC</span>

<span style="font-size: 90%;">Please rebase to latest, and push again</span>

**walter** <span style="color: grey; font-size: 90%;">18:47:11 UTC</span>

<span style="font-size: 90%;">awesome</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:47:30 UTC</span>

<span style="font-size: 90%;">I’ve merged that one after todays Franziska’s approval</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:03 UTC</span>

<span style="font-size: 90%;">Cool.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:48:14 UTC</span>

<span style="font-size: 90%;">So we rebase and we should be good to go. What a relief.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">18:48:19 UTC</span>

<span style="font-size: 90%;">maybe I’ll need some help with rebase :smile: but ok!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:48:37 UTC</span>

<span style="font-size: 90%;">Let me know!</span>

**theMiddle** <span style="color: grey; font-size: 90%;">18:48:41 UTC</span>

<span style="font-size: 90%;">thanks!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:02 UTC</span>

<span style="font-size: 90%;">_@fzipitria_ could you share the git command to rebase after said commit?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:49:23 UTC</span>

<span style="font-size: 90%;">Yup</span>

**dune73** <span style="color: grey; font-size: 90%;">18:49:24 UTC</span>

<span style="font-size: 90%;">Would be worth to have it hear and adding it to the protocol.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:49:38 UTC</span>

<span style="font-size: 90%;">git pull/fetch .. or whatever you normally use</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:50:05 UTC</span>

<span style="font-size: 90%;">My normal procedure is</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:50:48 UTC</span>

<span style="font-size: 90%;">git checkout v3.4/dev
git pull --rebase
git checkout my-other-branch
git rebase -S v3.4/dev</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:02 UTC</span>

<span style="font-size: 90%;">Thank you.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:51:43 UTC</span>

<span style="font-size: 90%;">I have also by default that git pull does rebase, not merge</span>

**dune73** <span style="color: grey; font-size: 90%;">18:51:54 UTC</span>

<span style="font-size: 90%;">Good. So let's look at [#2215](https://github.com/coreruleset/coreruleset/issues/#2215). New PR. _@maxleske_ asked for my review, but I guess this could be anybody.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:25 UTC</span>

<span style="font-size: 90%;">It also depends on [#2149](https://github.com/coreruleset/coreruleset/issues/#2149), so all we need to do is assign a reviewer.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:52:29 UTC</span>

<span style="font-size: 90%;">Yes, mainly because I decided to add another submodule</span>

**dune73** <span style="color: grey; font-size: 90%;">18:52:57 UTC</span>

<span style="font-size: 90%;">Submodule for the regex-assembly?</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:53:01 UTC</span>

<span style="font-size: 90%;">Yes</span>

**theMiddle** <span style="color: grey; font-size: 90%;">18:53:01 UTC</span>

<span style="font-size: 90%;">45 file changed? have we 45 files? :smile:</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:53:23 UTC</span>

<span style="font-size: 90%;">It's not that much :slightly_smiling_face:</span>

**walter** <span style="color: grey; font-size: 90%;">18:53:29 UTC</span>

<span style="font-size: 90%;">I love the changes to this utility and it will definitely help us develop faster and more bug free :slightly_smiling_face:</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:53:34 UTC</span>

<span style="font-size: 90%;">It's because I had to do it against my other open PR</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:53:49 UTC</span>

<span style="font-size: 90%;">Yeah, saw that one</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:53:58 UTC</span>

<span style="font-size: 90%;">I like it better that way</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:04 UTC</span>

<span style="font-size: 90%;">I think that's cool and once we get this merged, it's a very big step forward.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">18:54:16 UTC</span>

<span style="font-size: 90%;">But people need to be aware that submodules are in</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:37 UTC</span>

<span style="font-size: 90%;">Who could review this?</span>

**dune73** <span style="color: grey; font-size: 90%;">18:54:55 UTC</span>

<span style="font-size: 90%;">(Don't wait for me, I'm deep under water until the dev retreat)</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:54:57 UTC</span>

<span style="font-size: 90%;">I added setup instructions to the readme. I also don't like the submodule approach very much but it seemed the best option.</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:55:18 UTC</span>

<span style="font-size: 90%;">Unless someone already has access to CPAN...</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:56:41 UTC</span>

<span style="font-size: 90%;">So basically, the change is:
</span>

**maxleske** <span style="color: grey; font-size: 90%;">18:56:55 UTC</span>

<span style="font-size: 90%;">That's all there is to review. The rest is part or the other PR</span>

**franbuehler** <span style="color: grey; font-size: 90%;">18:57:40 UTC</span>

<span style="font-size: 90%;">I'll review it... It's time to learn more about git submodules...</span>

↳ **nerrehmit** <span style="color: grey; font-size: 90%;">18:59:06 UTC</span>

<span style="font-size: 90%;">ping me if you need help with the submodules. We've used those extensively with puppet before.</span>

↳ **fzipitria** <span style="color: grey; font-size: 90%;">18:59:40 UTC</span>

<span style="font-size: 90%;">Yeah, me too.</span>

↳ **franbuehler** <span style="color: grey; font-size: 90%;">19:00:38 UTC</span>

<span style="font-size: 90%;">Wonderful, thank you!</span>

**dune73** <span style="color: grey; font-size: 90%;">18:57:48 UTC</span>

<span style="font-size: 90%;">Thank you.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:58:21 UTC</span>

<span style="font-size: 90%;">[#2208](https://github.com/coreruleset/coreruleset/issues/#2208) is one of these PRs suffering from random failures. Hope _@xanadu_ can rebase it.</span>

**dune73** <span style="color: grey; font-size: 90%;">18:59:20 UTC</span>

<span style="font-size: 90%;">Also @Andrew: It would help if you could describe the PR a bit better. What it solves and if it links to any open issues. It is obvious after some thinking, but it's not obvious for everybody and people are left puzzling.</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:59:44 UTC</span>

<span style="font-size: 90%;">Agreed. I cannot remember which issue it is for…</span>

**xanadu** <span style="color: grey; font-size: 90%;">18:59:53 UTC</span>

<span style="font-size: 90%;">I'll look it up and add it in the description somewhere.</span>

**walter** <span style="color: grey; font-size: 90%;">19:00:00 UTC</span>

<span style="font-size: 90%;">yes I think it’s natural to describe ‘what’ a PR does, but a good title says why it does it</span>

**walter** <span style="color: grey; font-size: 90%;">19:01:01 UTC</span>

<span style="font-size: 90%;">but at least it’s better than my dayjob where ‘Update’ is considered a good commit message</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">19:05:46 UTC</span>

<span style="font-size: 90%;">Hi everyone, sorry to be late but I was on a meeting</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:05:56 UTC</span>

<span style="font-size: 90%;">We might have lost Christian... :smile:</span>

**walter** <span style="color: grey; font-size: 90%;">19:06:21 UTC</span>

<span style="font-size: 90%;">uh oh…</span>

**walter** <span style="color: grey; font-size: 90%;">19:06:46 UTC</span>

<span style="font-size: 90%;">meanwhile, whatsapp, instagram and FB are still down, what a day</span>

**walter** <span style="color: grey; font-size: 90%;">19:06:57 UTC</span>

<span style="font-size: 90%;">we could go on to the next issue?</span>

**airween** <span style="color: grey; font-size: 90%;">19:07:00 UTC</span>

<span style="font-size: 90%;">according to Slack, he is still online</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:07:05 UTC</span>

<span style="font-size: 90%;">lol I have none of those so this is the first I hear of that :smile:</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:07:15 UTC</span>

<span style="font-size: 90%;">Yes, let's move it</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:07:36 UTC</span>

<span style="font-size: 90%;">Oh wow! Didn't hear about that</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:07:40 UTC</span>

<span style="font-size: 90%;">Yup</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:07:42 UTC</span>

<span style="font-size: 90%;">DNS</span>

**walter** <span style="color: grey; font-size: 90%;">19:07:44 UTC</span>

<span style="font-size: 90%;">okay [#2201](https://github.com/coreruleset/coreruleset/issues/#2201) is the next one… also failing tests, so hopefully fixed with a rebase also?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:07:55 UTC</span>

<span style="font-size: 90%;">Yes, please everyone rebase</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:07:57 UTC</span>

<span style="font-size: 90%;">I think so</span>

**walter** <span style="color: grey; font-size: 90%;">19:08:18 UTC</span>

<span style="font-size: 90%;">I’ll make a note. let’s go to [#2207](https://github.com/coreruleset/coreruleset/issues/#2207)</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:08:26 UTC</span>

<span style="font-size: 90%;">Cool</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:09:09 UTC</span>

<span style="font-size: 90%;">Any comments?</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:12 UTC</span>

<span style="font-size: 90%;">nice how short it is!</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:09:18 UTC</span>

<span style="font-size: 90%;">:tada:</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:22 UTC</span>

<span style="font-size: 90%;">shall we try it? :smile:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:09:36 UTC</span>

<span style="font-size: 90%;">You bet</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:37 UTC</span>

<span style="font-size: 90%;">or did you need to make a last minute change?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:09:41 UTC</span>

<span style="font-size: 90%;">nope</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:43 UTC</span>

<span style="font-size: 90%;">great</span>

**walter** <span style="color: grey; font-size: 90%;">19:09:47 UTC</span>

<span style="font-size: 90%;">then let’s try it :partying_face:</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:10:03 UTC</span>

<span style="font-size: 90%;">I like it. I have one comment, which I'll put in the issue</span>

**airween** <span style="color: grey; font-size: 90%;">19:10:06 UTC</span>

<span style="font-size: 90%;">guys, have you seen my comment? :slightly_smiling_face:</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:10:10 UTC</span>

<span style="font-size: 90%;">Yes</span>

**walter** <span style="color: grey; font-size: 90%;">19:10:27 UTC</span>

<span style="font-size: 90%;">yes! I’m not quite sure if we can just ‘bless’ these releases as official releases. have to look into that</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:10:43 UTC</span>

<span style="font-size: 90%;">They will not be blessed</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:10:54 UTC</span>

<span style="font-size: 90%;">And they can fail and break your … facebook</span>

**walter** <span style="color: grey; font-size: 90%;">19:11:16 UTC</span>

<span style="font-size: 90%;">hahah true</span>

**walter** <span style="color: grey; font-size: 90%;">19:11:22 UTC</span>

<span style="font-size: 90%;">well, we’ll discuss it when the next release nears!</span>

**walter** <span style="color: grey; font-size: 90%;">19:11:28 UTC</span>

<span style="font-size: 90%;">i’ll make a note in the wiki to not forget it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:12:05 UTC</span>

<span style="font-size: 90%;">Let's see if this works again. Please give me a sign if you see this mesage.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:12:46 UTC</span>

<span style="font-size: 90%;">You do not know how lonely it feels to be locked out of a CRS meeting... :fearful:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:12 UTC</span>

<span style="font-size: 90%;">Should we move on?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:37 UTC</span>

<span style="font-size: 90%;">[#2207](https://github.com/coreruleset/coreruleset/issues/#2207) needs to be reviewed by _@walter_ if I read this correctly.</span>

**walter** <span style="color: grey; font-size: 90%;">19:13:46 UTC</span>

<span style="font-size: 90%;">no I just merged it :see_no_evil:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:13:50 UTC</span>

<span style="font-size: 90%;">From my point of view, we can give the nightly builds a go.</span>

**walter** <span style="color: grey; font-size: 90%;">19:14:06 UTC</span>

<span style="font-size: 90%;">next one is [#2183](https://github.com/coreruleset/coreruleset/issues/#2183)</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:23 UTC</span>

<span style="font-size: 90%;">Exactl.y</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:34 UTC</span>

<span style="font-size: 90%;">I'm a bit overwhelmed. Can we get a brief status?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:14:37 UTC</span>

<span style="font-size: 90%;">It's very complicated.</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:14:45 UTC</span>

<span style="font-size: 90%;">It's a mess</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:14:56 UTC</span>

<span style="font-size: 90%;">It now conflicts with two other PRs</span>

**dune73** <span style="color: grey; font-size: 90%;">19:15:30 UTC</span>

<span style="font-size: 90%;">That's unfortunately a frequent problem when we have lingering PRs and then something big like the regex assembly stuff comes in...</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:15:48 UTC</span>

<span style="font-size: 90%;">I can solve the conflicts</span>

**dune73** <span style="color: grey; font-size: 90%;">19:15:50 UTC</span>

<span style="font-size: 90%;">What you can do is postpone until the change-train is over, then rebase and we try to merge it afterwards.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:16:01 UTC</span>

<span style="font-size: 90%;">Let me know what’s best</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:16:10 UTC</span>

<span style="font-size: 90%;">I can do it know if we are ready to merge</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:16:26 UTC</span>

<span style="font-size: 90%;">_@franbuehler_ signed off on my PR  for regexp-assemble so I will merge it later</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:16:43 UTC</span>

<span style="font-size: 90%;">Was agreement reached over the [\\\\] vs \\\\ debate?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:16:46 UTC</span>

<span style="font-size: 90%;">Or I can wait...</span>

**dune73** <span style="color: grey; font-size: 90%;">19:16:51 UTC</span>

<span style="font-size: 90%;">Not sure 2183 is ready to be merged. I lost the overview a bit.</span>

**walter** <span style="color: grey; font-size: 90%;">19:16:58 UTC</span>

<span style="font-size: 90%;">I think I understood it but I was probably wrong</span>

**dune73** <span style="color: grey; font-size: 90%;">19:17:05 UTC</span>

<span style="font-size: 90%;">_@maxleske_: the sooner the better!</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:17:17 UTC</span>

<span style="font-size: 90%;">Yes, I also understood the point about the character class.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:17:21 UTC</span>

<span style="font-size: 90%;">Seems ok to me</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:17:55 UTC</span>

<span style="font-size: 90%;">So, wait for the conflicting PRs to be finished, then try again?</span>

**airween** <span style="color: grey; font-size: 90%;">19:17:56 UTC</span>

<span style="font-size: 90%;">I do not understand the difference between [\\\\] and [\\]</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:18:43 UTC</span>

<span style="font-size: 90%;">I’ve solved the conflict, just in case</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:18:46 UTC</span>

<span style="font-size: 90%;">[\\] only works with libmodsecurity, I believe</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:19:39 UTC</span>

<span style="font-size: 90%;">oh, yes, perhaps you are right - now I see</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:19:57 UTC</span>

<span style="font-size: 90%;">let me make some checks</span>

**dune73** <span style="color: grey; font-size: 90%;">19:18:54 UTC</span>

<span style="font-size: 90%;">_@xanadu_: _@fzipitria_ can fix the conflicts, then there is no need to wait.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:19:05 UTC</span>

<span style="font-size: 90%;">Already did</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:08 UTC</span>

<span style="font-size: 90%;">Apparently he did, then the remaining question is if we reached consensus.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:19:09 UTC</span>

<span style="font-size: 90%;">:wink:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:19:35 UTC</span>

<span style="font-size: 90%;">And it's such a complicated PR that the answer might be open for discussion. :slightly_smiling_face:</span>

**airween** <span style="color: grey; font-size: 90%;">19:19:39 UTC</span>

<span style="font-size: 90%;">oh, yes, perhaps you are right - now I see</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:19:39 UTC</span>

<span style="font-size: 90%;">oh, yes, perhaps you are right - now I see</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:19:57 UTC</span>

<span style="font-size: 90%;">let me make some checks</span>

**dune73** <span style="color: grey; font-size: 90%;">19:20:06 UTC</span>

<span style="font-size: 90%;">So [\\\\] works with ModSec 2.3 and 3.0 and the PR does this and we're ready to merge?</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:20:18 UTC</span>

<span style="font-size: 90%;">IMHO, yes</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:20:37 UTC</span>

<span style="font-size: 90%;">I think the character class is needed in 941170 and not needed in 932200, no?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:20:54 UTC</span>

<span style="font-size: 90%;">I think the modification to 932200 was already correct</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:21:04 UTC</span>

<span style="font-size: 90%;">Aside from the conflict</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:21:24 UTC</span>

<span style="font-size: 90%;">LGTM</span>

**dune73** <span style="color: grey; font-size: 90%;">19:21:44 UTC</span>

<span style="font-size: 90%;">_@airween_?</span>

**airween** <span style="color: grey; font-size: 90%;">19:22:37 UTC</span>

<span style="font-size: 90%;">uhm, yes, I'm just afraid there will be more FP's</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:22:54 UTC</span>

<span style="font-size: 90%;">[*?`[\\\\]']</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:22:56 UTC</span>

<span style="font-size: 90%;">But conceptually, it will do as intended, right?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:22:58 UTC</span>

<span style="font-size: 90%;">There will be, necessarily, right? Because of the hidden ones?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:23:09 UTC</span>

<span style="font-size: 90%;">Is the inner set of square brackets needed in that instance?</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:23:22 UTC</span>

<span style="font-size: 90%;">Nested character classes? Does that work?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:23:26 UTC</span>

<span style="font-size: 90%;">NO!</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:23:45 UTC</span>

<span style="font-size: 90%;">That doesn't look right...</span>

**xanadu** <span style="color: grey; font-size: 90%;">19:24:05 UTC</span>

<span style="font-size: 90%;">I think that should be
[*?`\\\\']</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:24:08 UTC</span>

<span style="font-size: 90%;">Unless it's an accident</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:11 UTC</span>

<span style="font-size: 90%;">OK. We need to get going.</span>

**fzipitria** <span style="color: grey; font-size: 90%;">19:24:34 UTC</span>

<span style="font-size: 90%;">Yes, let’s skip it and comment on the ticket</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:36 UTC</span>

<span style="font-size: 90%;">The PR is on good tracks, but we are really not sure of the exact syntax and of the effect.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:24:57 UTC</span>

<span style="font-size: 90%;">We need to postpone. If you guys come to an agreement, then feel free to merge.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:25:30 UTC</span>

<span style="font-size: 90%;">Next one is [#2163](https://github.com/coreruleset/coreruleset/issues/#2163). Unfortunately, this is equally troubling. We need to discuss this.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:32 UTC</span>

<span style="font-size: 90%;">I think FULL_REQUEST is worth a try. But I would not mind having this tested on ModSec 2.9 and 3.0 before we merge and getting some tests that cover this.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:26:40 UTC</span>

<span style="font-size: 90%;">Or am I getting something wrong here?</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:27:03 UTC</span>

<span style="font-size: 90%;">as is, AFAIK, it works only on v3</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:27:43 UTC</span>

<span style="font-size: 90%;">what? The FULL_REQUEST?</span>

**walter** <span style="color: grey; font-size: 90%;">19:27:40 UTC</span>

<span style="font-size: 90%;">I agree it’s worth a try..</span>

**airween** <span style="color: grey; font-size: 90%;">19:27:43 UTC</span>

<span style="font-size: 90%;">what? The FULL_REQUEST?</span>

↳ **airween** <span style="color: grey; font-size: 90%;">19:27:43 UTC</span>

<span style="font-size: 90%;">what? The FULL_REQUEST?</span>

**walter** <span style="color: grey; font-size: 90%;">19:27:56 UTC</span>

<span style="font-size: 90%;">no I think the current PR as is</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:28:02 UTC</span>

<span style="font-size: 90%;">no, I mean the current rule</span>

**airween** <span style="color: grey; font-size: 90%;">19:28:44 UTC</span>

<span style="font-size: 90%;">ah, thanks - that's why I suggested the FULL_REQUEST instead of REQUEST_BODY</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:29:38 UTC</span>

<span style="font-size: 90%;">I’ll push a commit for it</span>

**dune73** <span style="color: grey; font-size: 90%;">19:29:39 UTC</span>

<span style="font-size: 90%;">Because it should work on both versions then? So can we add some testing that proves that and try with FULL_REQUEST and then we're good to merge? Or is that too simple?</span>

**airween** <span style="color: grey; font-size: 90%;">19:29:55 UTC</span>

<span style="font-size: 90%;">Because it should work on both versions then? - yes, I think so.</span>

**airween** <span style="color: grey; font-size: 90%;">19:30:11 UTC</span>

<span style="font-size: 90%;">Or is that too simple? - no, it's just simple :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:36 UTC</span>

<span style="font-size: 90%;">Cool. Would you do the review afterwards together with the currently assigned _@fzipitria_, please _@airween_?</span>

**airween** <span style="color: grey; font-size: 90%;">19:30:42 UTC</span>

<span style="font-size: 90%;">sure</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:44 UTC</span>

<span style="font-size: 90%;">Afterwards we merge, I guess.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:30:46 UTC</span>

<span style="font-size: 90%;">Thanks.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:31:04 UTC</span>

<span style="font-size: 90%;">1h is over, let's get the meeting over quickly too. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:31:33 UTC</span>

<span style="font-size: 90%;">[#2149](https://github.com/coreruleset/coreruleset/issues/#2149) is the one that is has been signed off by _@franbuehler_, so I guess it's soon to be merged.</span>

**walter** <span style="color: grey; font-size: 90%;">19:32:07 UTC</span>

<span style="font-size: 90%;">it’s lovely!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:26 UTC</span>

<span style="font-size: 90%;">Agreed.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:40 UTC</span>

<span style="font-size: 90%;">If there is nothing more to be said on 2149, next one:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:32:54 UTC</span>

<span style="font-size: 90%;">2101 and that's a very ugly step child.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:33:30 UTC</span>

<span style="font-size: 90%;">It looked nice and beautiful in the beginning but the more we looked at broetli compression the harder it would get to remove the existing FPs.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:34:30 UTC</span>

<span style="font-size: 90%;">In fact there is no way to really detect broetli and if broetli is executed on the RP, we won't really know and it's all a mess and despite all the work that went into the review of this PR I think we have to close this. _@SpartanTri_ proposed to do this as a plugin.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:04 UTC</span>

<span style="font-size: 90%;">That idea has some merits, since the admin will know he has a broetli problem and will then install the plugin. So the whole bypass problem is solved.</span>

**walter** <span style="color: grey; font-size: 90%;">19:35:13 UTC</span>

<span style="font-size: 90%;">wouldn’t it still be useful to the users who can’t install plugins?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:22 UTC</span>

<span style="font-size: 90%;">The plugin woudl effectively be a broetli rule exclusion plugin.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:35:52 UTC</span>

<span style="font-size: 90%;">The problem I see with this PR is that it effectively kills the rule it tries to protect from FPs. One way or the other.</span>

**walter** <span style="color: grey; font-size: 90%;">19:36:00 UTC</span>

<span style="font-size: 90%;">true</span>

**dune73** <span style="color: grey; font-size: 90%;">19:36:18 UTC</span>

<span style="font-size: 90%;">We can not know in a consistent way if we're facing a broetli response or not.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:37:38 UTC</span>

<span style="font-size: 90%;">Do we have agreement we need to close this PR? That could also mean to re-open the issue and then wait for somebody to come up wtih a plugin, or we leave broetli users to fight the FPs themselves.</span>

**walter** <span style="color: grey; font-size: 90%;">19:38:00 UTC</span>

<span style="font-size: 90%;">I am in agreement</span>

**dune73** <span style="color: grey; font-size: 90%;">19:38:08 UTC</span>

<span style="font-size: 90%;">I see _@franbuehler_ already executed the PR.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:38:51 UTC</span>

<span style="font-size: 90%;">OK, then next one: [#2050](https://github.com/coreruleset/coreruleset/issues/#2050)</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:39:27 UTC</span>

<span style="font-size: 90%;">need a rebase</span>

**dune73** <span style="color: grey; font-size: 90%;">19:39:49 UTC</span>

<span style="font-size: 90%;">We have failing tests, so rebase, afterwards we're mostly done, are not we _@theMiddle_ / _@maxleske_?</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:39:59 UTC</span>

<span style="font-size: 90%;">I think yes</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:40:20 UTC</span>

<span style="font-size: 90%;">Yes.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:41:01 UTC</span>

<span style="font-size: 90%;">So you guys merge this, once the rebase is successful. And if I get the discussion correctly, there is a correlated problem that you'll address via a new issue then? Please confirm.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:42:20 UTC</span>

<span style="font-size: 90%;">yep, just to cover more XSS in CSS url() payloads… IDK if it worth, because it should be exploitable only on old IE or FireFox versions. No way to exploit it on modern browsers</span>

**dune73** <span style="color: grey; font-size: 90%;">19:43:01 UTC</span>

<span style="font-size: 90%;">That's not really worth it, since the usage numbers for these browsers are so low now.</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:43:22 UTC</span>

<span style="font-size: 90%;">I say: let it go. If it's a problem, we'll get a report. We probably have bigger fish to fry</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:43:35 UTC</span>

<span style="font-size: 90%;">k</span>

**dune73** <span style="color: grey; font-size: 90%;">19:43:36 UTC</span>

<span style="font-size: 90%;">And if you do a target attack on such a user, then there are better ways to pull it off.</span>

**walter** <span style="color: grey; font-size: 90%;">19:43:40 UTC</span>

<span style="font-size: 90%;">I think the IncludeOptional would still have to be changed to Include right? as Apache would then fail if no plugins were there, we  maybe should put dummy (empty) .conf files in the plugins dir?</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:44:19 UTC</span>

<span style="font-size: 90%;">Are you ahead of us @walter?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:44:27 UTC</span>

<span style="font-size: 90%;">Think so too ...</span>

**walter** <span style="color: grey; font-size: 90%;">19:44:41 UTC</span>

<span style="font-size: 90%;">oh maybe, sorry. I was already looking at [#1993](https://github.com/coreruleset/coreruleset/issues/#1993) :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:45:32 UTC</span>

<span style="font-size: 90%;">In fact [#1993](https://github.com/coreruleset/coreruleset/issues/#1993) is stalled because I need to communicate with azurit about this. It's all OK from his side, but it takes some adjustments how @Walter and I want the plugins to work.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:46:12 UTC</span>

<span style="font-size: 90%;">Do we think configuration from multiple plugins - potentially coming from multiple repos should all be in the same directories?</span>

**dune73** <span style="color: grey; font-size: 90%;">19:46:33 UTC</span>

<span style="font-size: 90%;">Are there any other PRs you would like to address. That ones we did not cover seem to be ni a draft state.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:46:41 UTC</span>

<span style="font-size: 90%;">Apologies if I've completely misunderstood the architecture proposal</span>

**dune73** <span style="color: grey; font-size: 90%;">19:47:24 UTC</span>

<span style="font-size: 90%;">_@Paul Beckett_: I did not really think about this very much, but AFAICS they should get along with each other if in the same directory or what problem do you expect?</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:47:59 UTC</span>

<span style="font-size: 90%;">I'm just imagining this being a pain to manage ..... if you're directly pulling from git repos.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:48:14 UTC</span>

<span style="font-size: 90%;">Apache does this via softlinks for example. So you have modules-availabe and modules-enabled. Enabling a module means to create a softline from the latter to the former folder.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:48:21 UTC</span>

<span style="font-size: 90%;">As you'd need to get multiple files from multiple repos all into 3 shared directoreis</span>

**dune73** <span style="color: grey; font-size: 90%;">19:49:17 UTC</span>

<span style="font-size: 90%;">Ah, I see. But what other options do you have unless you want to do 2 separate Includes for every plugin/repo you want to add - I think that's even worse.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:49:46 UTC</span>

<span style="font-size: 90%;">That would be my preference.... Then you can clone the repos repeatedly and independantly</span>

**dune73** <span style="color: grey; font-size: 90%;">19:49:51 UTC</span>

<span style="font-size: 90%;">So when working with git, I'd probably check them out separately and softlink from the plugin folder.</span>

**walter** <span style="color: grey; font-size: 90%;">19:50:53 UTC</span>

<span style="font-size: 90%;">That approach looks very nice to me. And those who are less educated on symlinks can still drop actual files into the plugins directory if they want.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:52:30 UTC</span>

<span style="font-size: 90%;">Adding more infos here. You could do this:
mkdir plugin-repos
cd plugin-repos
git clone ... 1
git clone ... 2
git clone ... 3
cd ../plugins
ln -s ../plugin-repos/1/dummy-config-before.conf
...</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:53:13 UTC</span>

<span style="font-size: 90%;">Fair enough.... that would work.... I just follow a RHEL style configuration (no sym-linking).</span>

**dune73** <span style="color: grey; font-size: 90%;">19:53:53 UTC</span>

<span style="font-size: 90%;">Welcome to the Debian world, then.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:54:31 UTC</span>

<span style="font-size: 90%;">No seriously, I see your concerns here, but I think the symlink approach allows for flexibility and maintains relatively clean config files.</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:54:46 UTC</span>

<span style="font-size: 90%;">I only use debian/ubuntu on some development boxes.... First thing I do on debian / ubuntu is wipe out all the config, and replace it with my own non-symlinked versions.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:56:12 UTC</span>

<span style="font-size: 90%;">My apache tutorial number 1, step 6, recommends a symlink from /apache to /opt/apache-2.4.x ... :innocent:</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:56:47 UTC</span>

<span style="font-size: 90%;">Might have skipped that step :smile:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:57:00 UTC</span>

<span style="font-size: 90%;">That way you install multiple apaches next to oneanother on a dev box and still maintain a single config file that only references /apache as server root.</span>

**dune73** <span style="color: grey; font-size: 90%;">19:57:34 UTC</span>

<span style="font-size: 90%;">But maybe we should end the meeting officially and continue that conversation without everybody falling asleep. :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:58:02 UTC</span>

<span style="font-size: 90%;">Thank you everybody for joining.</span>

**franbuehler** <span style="color: grey; font-size: 90%;">19:58:12 UTC</span>

<span style="font-size: 90%;">Thank you and bye bye, good night!</span>

**walter** <span style="color: grey; font-size: 90%;">19:58:14 UTC</span>

<span style="font-size: 90%;">yes…. then I can focus on my next challenge, migrating servers at night - jolly good</span>

**dune73** <span style="color: grey; font-size: 90%;">19:58:16 UTC</span>

<span style="font-size: 90%;">We'll be completing the dev-retreat infos in the next few days.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">19:58:20 UTC</span>

<span style="font-size: 90%;">thanks! bye!</span>

**walter** <span style="color: grey; font-size: 90%;">19:58:21 UTC</span>

<span style="font-size: 90%;">awesome</span>

**airween** <span style="color: grey; font-size: 90%;">19:58:26 UTC</span>

<span style="font-size: 90%;">good night!</span>

**dune73** <span style="color: grey; font-size: 90%;">19:58:30 UTC</span>

<span style="font-size: 90%;">Looking forward to meet almost all of you very soon!</span>

**Paul Beckett** <span style="color: grey; font-size: 90%;">19:58:31 UTC</span>

<span style="font-size: 90%;">Good night</span>

**walter** <span style="color: grey; font-size: 90%;">19:58:31 UTC</span>

<span style="font-size: 90%;">thanks everyone</span>

**walter** <span style="color: grey; font-size: 90%;">19:58:39 UTC</span>

<span style="font-size: 90%;">yes! it’s been too long :slightly_smiling_face:</span>

**dune73** <span style="color: grey; font-size: 90%;">19:58:48 UTC</span>

<span style="font-size: 90%;">Also : I checked out _@theMiddle_ for real in Rome and he is really a nice person. :slightly_smiling_face:</span>

##### Tue, Oct 5th, 2021

↳ **theMiddle** <span style="color: grey; font-size: 90%;">07:14:34 UTC</span>

<span style="font-size: 90%;">I closed slack before reading :joy: sorry! Really happy to have you at RomHack finally!</span>

### Mon, Oct 4th, 2021

**xanadu** <span style="color: grey; font-size: 90%;">19:59:17 UTC</span>

<span style="font-size: 90%;">Good night</span>

**maxleske** <span style="color: grey; font-size: 90%;">19:59:34 UTC</span>

<span style="font-size: 90%;">Bye</span>

**walter** <span style="color: grey; font-size: 90%;">19:59:36 UTC</span>

<span style="font-size: 90%;">bye!</span>

**nerrehmit** <span style="color: grey; font-size: 90%;">19:59:41 UTC</span>

<span style="font-size: 90%;">bye</span>

**emphazer** <span style="color: grey; font-size: 90%;">20:05:09 UTC</span>

<span style="font-size: 90%;">good night</span>

**SpartanTri** <span style="color: grey; font-size: 90%;">20:07:35 UTC</span>

<span style="font-size: 90%;">good night everyone!</span>

**xanadu** <span style="color: grey; font-size: 90%;">21:59:42 UTC</span>

<span style="font-size: 90%;">Hmm. Someone has asked on StackOverflow, why does rule 920100 (Validate request line against the format specified in the HTTP RFC) flag valid CONNECT requests? I'm not immediately sure.
([https://stackoverflow.com/questions/69434637/owasp-corerulet-warning-invalid-http-request-line-triggered-by-connect-method](https://stackoverflow.com/questions/69434637/owasp-corerulet-warning-invalid-http-request-line-triggered-by-connect-method))</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:01:28 UTC</span>

<span style="font-size: 90%;">The HTTP/1.1 RFC gives an example that uses a domain, like so:
CONNECT [server.example.com:80](http://server.example.com:80) HTTP/1.1
(see: [https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.6](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.6))</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:02:25 UTC</span>

<span style="font-size: 90%;">However, the part of rule 920100 that deals with validating CONNECT requests will only accept IPv4 addresses in the request line:
connect (?:\d{1,3}\.){3}\d{1,3}\.?(?::\d+)?</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:05:27 UTC</span>

<span style="font-size: 90%;">We even have a regression test which expects a false positive when a CONNECT request using a domain is submitted:
[https://github.com/coreruleset/coreruleset/blob/46563a10c4ad2ea86035cc00b4bd1e3e3a[…]s/regression/tests/REQUEST-920-PROTOCOL-ENFORCEMENT/920100.yaml](https://github.com/coreruleset/coreruleset/blob/46563a10c4ad2ea86035cc00b4bd1e3e3a669471/tests/regression/tests/REQUEST-920-PROTOCOL-ENFORCEMENT/920100.yaml#L100)</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:06:13 UTC</span>

<span style="font-size: 90%;">I'm a bit confused: is this an intentional/known limitation? If the CRS is going to the effort to validate CONNECT requests, why only validate requests that use IPv4 addresses?</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:07:43 UTC</span>

<span style="font-size: 90%;">I can replicate the behaviour myself using cURL against the regression test containers, like so:
curl -v -o/dev/null -p -x localhost:80 [http://test.com](http://test.com)
And using an IPv4 address does not set off rule 920100, as expected.</span>

**xanadu** <span style="color: grey; font-size: 90%;">22:16:57 UTC</span>

<span style="font-size: 90%;">If only my first Dev-on-Duty issue could have been a nice, easy rule exclusion :laughing:</span>

**zimmerle** <span style="color: grey; font-size: 90%;">22:44:03 UTC</span>

<span style="font-size: 90%;">_@dune73_ _@fzipitria_ _@walter_ thank you guys :smiling_face_with_3_hearts:</span>

### Tue, Oct 5th, 2021

**fzipitria** <span style="color: grey; font-size: 90%;">05:06:34 UTC</span>

<span style="font-size: 90%;">If anyone has still problems after rebasing, ping me tomorrow</span>

**dune73** <span style="color: grey; font-size: 90%;">05:35:08 UTC</span>

<span style="font-size: 90%;">_@xanadu_ I think it must be very rare for people to run Apache in (fwd) proxy mode and consequently, this CRS rule is hardly tested for CONNECT. I would suggest the user on stackexchange removes the rule and you open an issue where we investigate this some more / solve this. I agree with you, that CONNECT definitely does not limit itself to IP addresses, so an update is probably due.

For the record I was not aware we supported fwd proxying at all. I would have expected additional rules to go off when there is a FQDN in the request line.</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:14:34 UTC</span>

<span style="font-size: 90%;">I closed slack before reading :joy: sorry! Really happy to have you at RomHack finally!</span>

↳ **theMiddle** <span style="color: grey; font-size: 90%;">07:14:34 UTC</span>

<span style="font-size: 90%;">I closed slack before reading :joy: sorry! Really happy to have you at RomHack finally!</span>

**theMiddle** <span style="color: grey; font-size: 90%;">07:59:32 UTC</span>

<span style="font-size: 90%;">_@fzipitria_ I think I managed to rebase (at least I guess… after years I’m still a complete noob with git). I’ve done the following on my fork:

git checkout v3.4/dev
git fetch upstream # -> coreruleset git
git merge upstream/v3.4/dev
git checkout <my-PR-branch>
git rebase v3.4/dev
git push -f
is it ok?</span>
