### Mon, Feb 21st, 2022

**dune73** <span style="color:grey; font-size: -1pt;">19:31:38 UTC</span>

&nbsp;&nbsp;Hey, hey, it's CRS meeting time. Welcome everybody.

**airween** <span style="color:grey; font-size: -1pt;">19:31:44 UTC</span>

&nbsp;&nbsp;hi there!

**xanadu** <span style="color:grey; font-size: -1pt;">19:31:47 UTC</span>

&nbsp;&nbsp;Hello!

**dune73** <span style="color:grey; font-size: -1pt;">19:32:02 UTC</span>

&nbsp;&nbsp;Hi _@airween_, hello _@xanadu_. Good to see you!

**Paul Beckett** <span style="color:grey; font-size: -1pt;">19:32:09 UTC</span>

&nbsp;&nbsp;Good evening

**dune73** <span style="color:grey; font-size: -1pt;">19:32:22 UTC</span>

&nbsp;&nbsp;Hey @Paul Beckett, how is it going?

**fzipitria** <span style="color:grey; font-size: -1pt;">19:32:24 UTC</span>

&nbsp;&nbsp;:wave: all!

**dune73** <span style="color:grey; font-size: -1pt;">19:32:39 UTC</span>

&nbsp;&nbsp;Hi there @fzipitria! Awesome news on the status page!

**fzipitria** <span style="color:grey; font-size: -1pt;">19:32:52 UTC</span>

&nbsp;&nbsp;:bender:

**Paul Beckett** <span style="color:grey; font-size: -1pt;">19:32:56 UTC</span>

&nbsp;&nbsp;Life is still pretty hectic here

**franbuehler** <span style="color:grey; font-size: -1pt;">19:34:08 UTC</span>

&nbsp;&nbsp;Hello

**walter** <span style="color:grey; font-size: -1pt;">19:34:13 UTC</span>

&nbsp;&nbsp;hello!

**dune73** <span style="color:grey; font-size: -1pt;">19:34:27 UTC</span>

&nbsp;&nbsp;Hi @franbuehler, hello @walter!

**dune73** <span style="color:grey; font-size: -1pt;">19:34:57 UTC</span>

&nbsp;&nbsp;I could not make it to the skiing @franbuehler. Saara caught Corona and then everything became a bit difficult.

**franbuehler** <span style="color:grey; font-size: -1pt;">19:35:37 UTC</span>

&nbsp;&nbsp;Oh, yes! I asked myself why I did not see you there....

**maxleske** <span style="color:grey; font-size: -1pt;">19:35:58 UTC</span>

&nbsp;&nbsp;hey

**dune73** <span style="color:grey; font-size: -1pt;">19:36:22 UTC</span>

&nbsp;&nbsp;Hey Max!

**dune73** <span style="color:grey; font-size: -1pt;">19:37:09 UTC</span>

&nbsp;&nbsp;So nice to see you all again. Emphazer is on holiday and I guess @azurIt is still training his daughter to go to sleep earlier. :slightly_smiling_face:

**dune73** <span style="color:grey; font-size: -1pt;">19:37:41 UTC</span>

&nbsp;&nbsp;Let's start, so we don't take too long.

**dune73** <span style="color:grey; font-size: -1pt;">19:37:52 UTC</span>

&nbsp;&nbsp;So you saw that we applied for the Google Summer of Code.

**dune73** <span style="color:grey; font-size: -1pt;">19:38:39 UTC</span>

&nbsp;&nbsp;All depends on the potential students. It's bigger than previous years, so there is a chance we'll get somebody to work for us. But from what we know, the experience can be differ a lot with GSoC.

**dune73** <span style="color:grey; font-size: -1pt;">19:39:12 UTC</span>

&nbsp;&nbsp;With the Bug Bounty trial, we did not get a single report. There is going to be a meeting to sort out the WHY question on Wednesday.

**dune73** <span style="color:grey; font-size: -1pt;">19:39:38 UTC</span>

&nbsp;&nbsp;My best guess is: Serious misalignment of CRS knowhow and what elite bounty hunters want to do (-> earn money fast).

**dune73** <span style="color:grey; font-size: -1pt;">19:40:47 UTC</span>

&nbsp;&nbsp;Other than that a lot of issues have now been tagged for the 4.0.0 release.

**dune73** <span style="color:grey; font-size: -1pt;">19:40:58 UTC</span>

&nbsp;&nbsp;So that's basically what stands between us and the release.

**dune73** <span style="color:grey; font-size: -1pt;">19:41:10 UTC</span>

&nbsp;&nbsp;Can you all confirm that everything has been tagged?

**maxleske** <span style="color:grey; font-size: -1pt;">19:42:33 UTC</span>

&nbsp;&nbsp;I didn't go through everything but I've tagged the ones that came to mind

**fzipitria** <span style="color:grey; font-size: -1pt;">19:43:08 UTC</span>

&nbsp;&nbsp;Just reviewed all, yes. At least from the ones I think we _need_ for v4.

**dune73** <span style="color:grey; font-size: -1pt;">19:43:41 UTC</span>

&nbsp;&nbsp;I get the feeling the PRs have not been covered / tagged completely, though.

**fzipitria** <span style="color:grey; font-size: -1pt;">19:43:49 UTC</span>

&nbsp;&nbsp;Oh, PRs

**fzipitria** <span style="color:grey; font-size: -1pt;">19:43:53 UTC</span>

&nbsp;&nbsp;give me a sec

**fzipitria** <span style="color:grey; font-size: -1pt;">19:44:37 UTC</span>

&nbsp;&nbsp;Ok

**fzipitria** <span style="color:grey; font-size: -1pt;">19:44:39 UTC</span>

&nbsp;&nbsp;Added one more

**dune73** <span style="color:grey; font-size: -1pt;">19:44:50 UTC</span>

&nbsp;&nbsp;@xanadu: You volunteered to migrate RE packages to plugins. Is that still on your plate?

**dune73** <span style="color:grey; font-size: -1pt;">19:44:55 UTC</span>

&nbsp;&nbsp;Thanks @fzipitria

**xanadu** <span style="color:grey; font-size: -1pt;">19:45:35 UTC</span>

&nbsp;&nbsp;I can do.

**xanadu** <span style="color:grey; font-size: -1pt;">19:45:47 UTC</span>

&nbsp;&nbsp;DoS rules still need moving, too.

**xanadu** <span style="color:grey; font-size: -1pt;">19:45:53 UTC</span>

&nbsp;&nbsp;I will do that first, I think.

**dune73** <span style="color:grey; font-size: -1pt;">19:46:48 UTC</span>

&nbsp;&nbsp;If you want, you can ping me and we can look at that particular rule set together. The REs should be easy afterwards.

**xanadu** <span style="color:grey; font-size: -1pt;">19:46:58 UTC</span>

&nbsp;&nbsp;Ok, cool.

**dune73** <span style="color:grey; font-size: -1pt;">19:47:18 UTC</span>

&nbsp;&nbsp;Azurit is also very good with plugins by now.

**dune73** <span style="color:grey; font-size: -1pt;">19:47:22 UTC</span>

&nbsp;&nbsp;Just in case.

**dune73** <span style="color:grey; font-size: -1pt;">19:47:49 UTC</span>

&nbsp;&nbsp;FYI: We got the first issues on the fake-bot-plugin by a user yesterday.

**dune73** <span style="color:grey; font-size: -1pt;">19:48:18 UTC</span>

&nbsp;&nbsp;The lua script did not work properly with remote_ip. But I think Azurit was able to fix it.

**dune73** <span style="color:grey; font-size: -1pt;">19:48:32 UTC</span>

&nbsp;&nbsp;So this start to be used.

**dune73** <span style="color:grey; font-size: -1pt;">19:49:00 UTC</span>

&nbsp;&nbsp;So let's look at the issues.

**dune73** <span style="color:grey; font-size: -1pt;">19:50:09 UTC</span>

&nbsp;&nbsp;With #2319 (-> Scoring variables) we have found a reasonable solution I think. This took ages, but I'm really pleased with the result. Contributor Studersi has promised to provide a PR. He is aware that this will take some planning / scheduling since we need to get it merged quickly, since it affects everything.

**dune73** <span style="color:grey; font-size: -1pt;">19:50:58 UTC</span>

&nbsp;&nbsp;The big backslash hunt in #2332.

**dune73** <span style="color:grey; font-size: -1pt;">19:51:16 UTC</span>

&nbsp;&nbsp;I did not follow this very closely. How realistic is it we get this done for 4.0?

**xanadu** <span style="color:grey; font-size: -1pt;">19:51:28 UTC</span>

&nbsp;&nbsp;How soon is 4.0?

**dune73** <span style="color:grey; font-size: -1pt;">19:51:58 UTC</span>

&nbsp;&nbsp;What was the date again?

**fzipitria** <span style="color:grey; font-size: -1pt;">19:52:04 UTC</span>

&nbsp;&nbsp;I don’t think we have a date, right?

**dune73** <span style="color:grey; font-size: -1pt;">19:52:10 UTC</span>

&nbsp;&nbsp;I think the feature freeze is in March.

**walter** <span style="color:grey; font-size: -1pt;">19:52:17 UTC</span>

&nbsp;&nbsp;ow damn

**fzipitria** <span style="color:grey; font-size: -1pt;">19:52:19 UTC</span>

&nbsp;&nbsp;MARCH?

**walter** <span style="color:grey; font-size: -1pt;">19:52:25 UTC</span>

&nbsp;&nbsp;that’s quick

**xanadu** <span style="color:grey; font-size: -1pt;">19:52:25 UTC</span>

&nbsp;&nbsp;Hmm. Maybe not, then.

**fzipitria** <span style="color:grey; font-size: -1pt;">19:52:31 UTC</span>

&nbsp;&nbsp;We can’t

**fzipitria** <span style="color:grey; font-size: -1pt;">19:52:42 UTC</span>

&nbsp;&nbsp;EOM?

**fzipitria** <span style="color:grey; font-size: -1pt;">19:52:50 UTC</span>

&nbsp;&nbsp;Or March 1st?

**airween** <span style="color:grey; font-size: -1pt;">19:53:32 UTC</span>

&nbsp;&nbsp;I'm not sure we had any date

**xanadu** <span style="color:grey; font-size: -1pt;">19:53:34 UTC</span>

&nbsp;&nbsp;End of March, might be workable.

**maxleske** <span style="color:grey; font-size: -1pt;">19:53:35 UTC</span>

&nbsp;&nbsp;I can pitch in @xanadu, if you want

**dune73** <span style="color:grey; font-size: -1pt;">19:53:46 UTC</span>

&nbsp;&nbsp;Look up the notes: We defined it at the January meeting, but did not write it into the minutes.

**xanadu** <span style="color:grey; font-size: -1pt;">19:54:24 UTC</span>

&nbsp;&nbsp;Thanks @maxleske. I think I need a feature change in regexp-assemble to complete the backslash issue, so help would be great :slightly_smiling_face:

**dune73** <span style="color:grey; font-size: -1pt;">19:54:25 UTC</span>

&nbsp;&nbsp;I have mid-march for feature freeze in my head, then RC 1 in April, release in May or June.

**fzipitria** <span style="color:grey; font-size: -1pt;">19:55:07 UTC</span>

&nbsp;&nbsp;Well, that puts some pressure. But then I can stop working on the status page if needed.

**dune73** <span style="color:grey; font-size: -1pt;">19:55:27 UTC</span>

&nbsp;&nbsp;Which would be a pity, to be honest. :slightly_smiling_face:

**dune73** <span style="color:grey; font-size: -1pt;">19:56:01 UTC</span>

&nbsp;&nbsp;Should we say Feature Freeze in April then, release late June / early July?

**maxleske** <span style="color:grey; font-size: -1pt;">19:56:29 UTC</span>

&nbsp;&nbsp;I say: let's try to make it. If there are things that don't make the cut we can reevaluate

**maxleske** <span style="color:grey; font-size: -1pt;">19:56:40 UTC</span>

&nbsp;&nbsp;But I don't like pushing things back in advance

**walter** <span style="color:grey; font-size: -1pt;">19:56:43 UTC</span>

&nbsp;&nbsp;I think that could be doable!

**dune73** <span style="color:grey; font-size: -1pt;">19:57:03 UTC</span>

&nbsp;&nbsp;Max is in favor of March, you opt for April, Walter?

**walter** <span style="color:grey; font-size: -1pt;">19:57:37 UTC</span>

&nbsp;&nbsp;I am so busy my head is turning, so the mention of April made my brain jump with joy. I think we should have a somewhat long-ish RC phase too, because we have made biggest changes since 3.0 probably.

**dune73** <span style="color:grey; font-size: -1pt;">19:57:53 UTC</span>

&nbsp;&nbsp;Yes.

**dune73** <span style="color:grey; font-size: -1pt;">19:58:12 UTC</span>

&nbsp;&nbsp;And we need to find ways to get people to run the RCs. This has been seriously lacking in the past.

**walter** <span style="color:grey; font-size: -1pt;">19:58:17 UTC</span>

&nbsp;&nbsp;Yep….

**franbuehler** <span style="color:grey; font-size: -1pt;">19:58:43 UTC</span>

&nbsp;&nbsp;I found what we discussed in January:

<https://app.slack.com/team/UBN5JP44W|dune73>
[21:55 Uhr] What about we try to freeze by Mid-February. Or Mid-March and then 2 months to the release, roughly.


*walter*  [21:55 Uhr]
mid-march sounds more reasonable…


*dune73*  [21:55 Uhr]
And
 maybe Federico is right that we should do annual releases with a clear
rhythm instead of release "when we have all the features we want"
[21:56 Uhr] That would allow us to talk about the last features in the March issue chat and then 10 days to merge them.

**walter** <span style="color:grey; font-size: -1pt;">19:59:09 UTC</span>

&nbsp;&nbsp;well I can run it no problem. as the CTO, if something breaks I just can say there was no reasonable way to prevent it and people can’t really talk back

**walter** <span style="color:grey; font-size: -1pt;">19:59:59 UTC</span>

&nbsp;&nbsp;but that won’t happen because it will be a success!

**fzipitria** <span style="color:grey; font-size: -1pt;">20:00:16 UTC</span>

&nbsp;&nbsp;If we can go early April, I think we’ll have better quality

**dune73** <span style="color:grey; font-size: -1pt;">20:00:25 UTC</span>

&nbsp;&nbsp;Thank you @franbuehler

**fzipitria** <span style="color:grey; font-size: -1pt;">20:00:28 UTC</span>

&nbsp;&nbsp;We still need to write documentation for all the changes

**dune73** <span style="color:grey; font-size: -1pt;">20:00:46 UTC</span>

&nbsp;&nbsp;You mean sombody has to write the 3.3.2->4.0.0 Changelog?

**dune73** <span style="color:grey; font-size: -1pt;">20:01:01 UTC</span>

&nbsp;&nbsp;Now THAT would be a GSoC project for a master student!

**walter** <span style="color:grey; font-size: -1pt;">20:01:13 UTC</span>

&nbsp;&nbsp;We need to modify the installation instructions too. A good explanation of the plugins is also essential.

**dune73** <span style="color:grey; font-size: -1pt;">20:01:20 UTC</span>

&nbsp;&nbsp;And the release notes!

**dune73** <span style="color:grey; font-size: -1pt;">20:01:34 UTC</span>

&nbsp;&nbsp;The plugin docs are done and ready.

**walter** <span style="color:grey; font-size: -1pt;">20:01:40 UTC</span>

&nbsp;&nbsp;yes, I usually get those from git, I will make sure I will put them in the RC1.

**dune73** <span style="color:grey; font-size: -1pt;">20:01:59 UTC</span>

&nbsp;&nbsp;What is lacking is the early blocking and what it means for webserver configuration if you work with <Location>.

**walter** <span style="color:grey; font-size: -1pt;">20:02:25 UTC</span>

&nbsp;&nbsp;oh my mind is not so fresh about that, I hope someone else can jump in

**dune73** <span style="color:grey; font-size: -1pt;">20:02:57 UTC</span>

&nbsp;&nbsp;I might have to do that, also because I am sitting on a perfect Early-Blocking use case to fight simple scanners!

**dune73** <span style="color:grey; font-size: -1pt;">20:03:35 UTC</span>

&nbsp;&nbsp;@xanadu could you create an issue and assign it to me? -> Early Blocking documentation with emphasis on webserver configuration.

**xanadu** <span style="color:grey; font-size: -1pt;">20:03:58 UTC</span>

&nbsp;&nbsp;Early blocking mode? There's an open PR :slightly_smiling_face:

**xanadu** <span style="color:grey; font-size: -1pt;">20:04:02 UTC</span>

&nbsp;&nbsp;It needs reviewing.

**dune73** <span style="color:grey; font-size: -1pt;">20:04:34 UTC</span>

&nbsp;&nbsp;That's cool, but probably incomplete. But let's link to that PR from the new issue. :slightly_smiling_face:

**fzipitria** <span style="color:grey; font-size: -1pt;">20:04:38 UTC</span>

&nbsp;&nbsp;We can get additional tooling to get plugins

**fzipitria** <span style="color:grey; font-size: -1pt;">20:04:50 UTC</span>

&nbsp;&nbsp;I mean, some shell scripts or python

**dune73** <span style="color:grey; font-size: -1pt;">20:04:51 UTC</span>

&nbsp;&nbsp;I get the feeling we can rally behind a feature freeze in early April.

**fzipitria** <span style="color:grey; font-size: -1pt;">20:04:51 UTC</span>

&nbsp;&nbsp;¯\\\_(ツ)\_/¯

**dune73** <span style="color:grey; font-size: -1pt;">20:05:09 UTC</span>

&nbsp;&nbsp;"Get plugins"?

**dune73** <span style="color:grey; font-size: -1pt;">20:05:43 UTC</span>

&nbsp;&nbsp;April meeting is on April 4.

**dune73** <span style="color:grey; font-size: -1pt;">20:06:06 UTC</span>

&nbsp;&nbsp;Shall we make April 5 the feature freeze and from then on all decisions in the hand of the release manager?

**dune73** <span style="color:grey; font-size: -1pt;">20:06:26 UTC</span>

&nbsp;&nbsp;(Not sure, but did we assign @walter as release manager again?)

**walter** <span style="color:grey; font-size: -1pt;">20:06:35 UTC</span>

&nbsp;&nbsp;I assumed so :slightly_smiling_face:

**dune73** <span style="color:grey; font-size: -1pt;">20:07:44 UTC</span>

&nbsp;&nbsp;Good, so new stuff has to be merged by early April and afterwards we concentrate on regressions until the release.

**dune73** <span style="color:grey; font-size: -1pt;">20:08:32 UTC</span>

&nbsp;&nbsp;The backslash hunt would be cool, but I think the RE->plugins are really essential. As is cleaning up the anomaly scoring. But I will make sure Simon meets that date.

**dune73** <span style="color:grey; font-size: -1pt;">20:09:41 UTC</span>

&nbsp;&nbsp;\#2318 has been tagged for 4.0. The issue is stuck waiting for examples of FP. I wonder if we can still do this, or if we skip it for the release. It's not the most important thing in the world, anyway (-> as compared to getting the log4j stuff done).

**fzipitria** <span style="color:grey; font-size: -1pt;">20:10:28 UTC</span>

&nbsp;&nbsp;No

**fzipitria** <span style="color:grey; font-size: -1pt;">20:10:30 UTC</span>

&nbsp;&nbsp;Sorry

**fzipitria** <span style="color:grey; font-size: -1pt;">20:10:34 UTC</span>

&nbsp;&nbsp;:man-facepalming:

**walter** <span style="color:grey; font-size: -1pt;">20:10:38 UTC</span>

&nbsp;&nbsp;oh yeah, damn, I didn’t do anything about that issue yet

**walter** <span style="color:grey; font-size: -1pt;">20:11:02 UTC</span>

&nbsp;&nbsp;do we want it? I can push for it on a weekend day

**walter** <span style="color:grey; font-size: -1pt;">20:11:14 UTC</span>

&nbsp;&nbsp;not really sure how much we can do against it, I really haven’t looked

**dune73** <span style="color:grey; font-size: -1pt;">20:11:50 UTC</span>

&nbsp;&nbsp;You have an awful amount of issues and PRs to work on @walter. I would rather cut it down and keep some of your energy for the release.

**maxleske** <span style="color:grey; font-size: -1pt;">20:12:04 UTC</span>

&nbsp;&nbsp;I think it's a nice to have. With the workload you have I would drop this one

**walter** <span style="color:grey; font-size: -1pt;">20:12:23 UTC</span>

&nbsp;&nbsp;OK thanks. but I love new rules so much

**walter** <span style="color:grey; font-size: -1pt;">20:12:29 UTC</span>

&nbsp;&nbsp;we are doing so many other things than writing rules :slightly_smiling_face:

**fzipitria** <span style="color:grey; font-size: -1pt;">20:12:43 UTC</span>

&nbsp;&nbsp;My problem is that I can’t test it

**fzipitria** <span style="color:grey; font-size: -1pt;">20:12:49 UTC</span>

&nbsp;&nbsp;Otherwise, glad to push it

**walter** <span style="color:grey; font-size: -1pt;">20:13:25 UTC</span>

&nbsp;&nbsp;if you can, that would be great

**dune73** <span style="color:grey; font-size: -1pt;">20:13:39 UTC</span>

&nbsp;&nbsp;Let's remove the 4.0 label and then it's best effort!

**walter** <span style="color:grey; font-size: -1pt;">20:13:53 UTC</span>

&nbsp;&nbsp;ok

**maxleske** <span style="color:grey; font-size: -1pt;">20:13:58 UTC</span>

&nbsp;&nbsp;done

**dune73** <span style="color:grey; font-size: -1pt;">20:15:14 UTC</span>

&nbsp;&nbsp;Now #2322 is an important one and it's almost done. @SpartanTri self-assigned in early January, but then he disappeared.

**dune73** <span style="color:grey; font-size: -1pt;">20:15:32 UTC</span>

&nbsp;&nbsp;@fzipitria what do you need to finish the PR / have it reviewed properly?

**dune73** <span style="color:grey; font-size: -1pt;">20:16:24 UTC</span>

&nbsp;&nbsp;Oops, just noticed I have to PRs (vs issues) in the agenda. sorry.

**fzipitria** <span style="color:grey; font-size: -1pt;">20:16:36 UTC</span>

&nbsp;&nbsp;Well, a massive rebase probably

**dune73** <span style="color:grey; font-size: -1pt;">20:17:42 UTC</span>

&nbsp;&nbsp;Is that doable?

**fzipitria** <span style="color:grey; font-size: -1pt;">20:17:50 UTC</span>

&nbsp;&nbsp;It is

**maxleske** <span style="color:grey; font-size: -1pt;">20:17:51 UTC</span>

&nbsp;&nbsp;I can try to take care of the rebase

**dune73** <span style="color:grey; font-size: -1pt;">20:18:07 UTC</span>

&nbsp;&nbsp;Thank you @maxleske

**dune73** <span style="color:grey; font-size: -1pt;">20:19:00 UTC</span>

&nbsp;&nbsp;\#2109 is a bit of an ugly step child where we try to bring coverage for matomo cookies that trigger FPs at PL2/3. The idea was to have @Walter write a blog post ...

**dune73** <span style="color:grey; font-size: -1pt;">20:19:49 UTC</span>

&nbsp;&nbsp;I suggest we drop this for now. It's only PL2/3 after all and there are more important things to do. Also: Matomo is very stupid to work with dynamic cookie names and I hate to clean up after people doing silly things.

**walter** <span style="color:grey; font-size: -1pt;">20:21:39 UTC</span>

&nbsp;&nbsp;Maybe it would be a good thing to have in our docs a “Compatibility” section or something, where we guide people with specific setups. For instance, we could have a Matomo page, where we explain how to exclude their cookies. We could do the same for WordPress where I rant about the various plugins (which are not covered by our RE) and give a few examples for people who want their plugins to run.

**walter** <span style="color:grey; font-size: -1pt;">20:22:07 UTC</span>

&nbsp;&nbsp;“Gotchas” seem better to have it in the docs as a reference, than in a blog post.

**xanadu** <span style="color:grey; font-size: -1pt;">20:22:20 UTC</span>

&nbsp;&nbsp;That would be good content to have under the "Operation" section.

**dune73** <span style="color:grey; font-size: -1pt;">20:22:20 UTC</span>

&nbsp;&nbsp;That's like practical FP guidance for well-known offenders where we do not want to do RE packages?

**xanadu** <span style="color:grey; font-size: -1pt;">20:22:28 UTC</span>

&nbsp;&nbsp;How to operate CRS for specific web apps.

**walter** <span style="color:grey; font-size: -1pt;">20:22:30 UTC</span>

&nbsp;&nbsp;A good example is the Bing bot which came from a reverse proxy. That is the kind of thing you need to watch for if you use that plugin.

**walter** <span style="color:grey; font-size: -1pt;">20:22:56 UTC</span>

&nbsp;&nbsp;yes, this would be sweet IMHO

**dune73** <span style="color:grey; font-size: -1pt;">20:23:09 UTC</span>

&nbsp;&nbsp;Hmm. The Bing bot is simply something that the plugin needs to do right.

**dune73** <span style="color:grey; font-size: -1pt;">20:23:34 UTC</span>

&nbsp;&nbsp;And if we can describe how to work around certain FPs, then it's actually something we should write in code into an RE plugin, is not it?

**walter** <span style="color:grey; font-size: -1pt;">20:23:36 UTC</span>

&nbsp;&nbsp;Yes, we had a bug, but even if we didn’t have that bug, your reverse proxy trust settings is something you need to configure right if you want to use that rule.

**dune73** <span style="color:grey; font-size: -1pt;">20:24:15 UTC</span>

&nbsp;&nbsp;Generally yes. But it takes a lot of knowledge to understand such documentation.

**walter** <span style="color:grey; font-size: -1pt;">20:24:59 UTC</span>

&nbsp;&nbsp;Yes, we could expand the RE - I’m not against that, especially with WordPress. Some plugins are now really popular and I have a ton of exclusions in my private repo that I can donate to the project. The big question is where do we stop though? We should have a criterion, like: 100.000+ installs, and the plugin needs to be unabandoned, at least something, or we get swamped. (The WordPress plugin directory shows how many installs a plugin has.)

**dune73** <span style="color:grey; font-size: -1pt;">20:26:15 UTC</span>

&nbsp;&nbsp;That's an important discussion, yes.

**dune73** <span style="color:grey; font-size: -1pt;">20:26:36 UTC</span>

&nbsp;&nbsp;I'd be open to define some criteria. (But maybe not tonight. :slightly_smiling_face:

**dune73** <span style="color:grey; font-size: -1pt;">20:27:12 UTC</span>

&nbsp;&nbsp;But as for 2109, do we want to conclude that we give up on this for the time being?

**walter** <span style="color:grey; font-size: -1pt;">20:27:33 UTC</span>

&nbsp;&nbsp;Yes, we could do an inventory, it could be a separate project. But, as the plugins will evolve in themselves, they don’t have to be part of the 4.0 “waterfall”.

**walter** <span style="color:grey; font-size: -1pt;">20:27:49 UTC</span>

&nbsp;&nbsp;Well for 2109 I can write a simple exclusion for him.

**maxleske** <span style="color:grey; font-size: -1pt;">20:27:50 UTC</span>

&nbsp;&nbsp;By "giving up" do you mean "close the issue" or just "postpone to after 4.0"?

**dune73** <span style="color:grey; font-size: -1pt;">20:28:29 UTC</span>

&nbsp;&nbsp;\#2240: This is a feature request by @azurIt. I think it would be a nice experiment and I would love to hear who it works in production. But I am no longer sure how serious he is about this. He wrote that he has a working implementation though. Either way, unlikely to be in a 4.0 release and he's not around, so let's move on.

**dune73** <span style="color:grey; font-size: -1pt;">20:29:10 UTC</span>

&nbsp;&nbsp;\#2109 is not tagged for 4.0 so technically we do not have to do anything. I've put it on the agenda, so we can take some weight from the shoulders of @walter

**maxleske** <span style="color:grey; font-size: -1pt;">20:29:21 UTC</span>

&nbsp;&nbsp;++

**dune73** <span style="color:grey; font-size: -1pt;">20:29:23 UTC</span>

&nbsp;&nbsp;-> <https://github.com/coreruleset/coreruleset/issues?q=is%3Aopen+assignee%3Alifeforms>

**maxleske** <span style="color:grey; font-size: -1pt;">20:29:52 UTC</span>

&nbsp;&nbsp;That's only 4... :stuck_out_tongue:

**dune73** <span style="color:grey; font-size: -1pt;">20:30:54 UTC</span>

&nbsp;&nbsp;\#2367 is also not overly important, but the reporter did not a proper response so far. Could somebody take a closer look? It seems Azurit was too busy.

**fzipitria** <span style="color:grey; font-size: -1pt;">20:30:58 UTC</span>

&nbsp;&nbsp;I can take #2070, if we have an update there

**dune73** <span style="color:grey; font-size: -1pt;">20:31:39 UTC</span>

&nbsp;&nbsp;The javascript PR?

**dune73** <span style="color:grey; font-size: -1pt;">20:31:50 UTC</span>

&nbsp;&nbsp;@walter: What do you think?

**walter** <span style="color:grey; font-size: -1pt;">20:32:49 UTC</span>

&nbsp;&nbsp;no, I have actually gotten farther with this. I wanted to make a new PR last weekend, but I lost my weekend to a PHP vulnerability. I plan to finish #2070 on 26 feb.

**walter** <span style="color:grey; font-size: -1pt;">20:33:21 UTC</span>

&nbsp;&nbsp;I think it’s not a hard issue, but it will probably be most efficient if I finish it.

**dune73** <span style="color:grey; font-size: -1pt;">20:33:34 UTC</span>

&nbsp;&nbsp;Cool. OK with you @fzipitria?

**fzipitria** <span style="color:grey; font-size: -1pt;">20:34:21 UTC</span>

&nbsp;&nbsp;Yup

**dune73** <span style="color:grey; font-size: -1pt;">20:34:25 UTC</span>

&nbsp;&nbsp;Thanks

**walter** <span style="color:grey; font-size: -1pt;">20:34:29 UTC</span>

&nbsp;&nbsp;There is a nice page with payloads so I basically just have to write a lot of tests.

**dune73** <span style="color:grey; font-size: -1pt;">20:34:48 UTC</span>

&nbsp;&nbsp;Any takers for #2367?

**walter** <span style="color:grey; font-size: -1pt;">20:35:34 UTC</span>

&nbsp;&nbsp;looks like a good first issue!

**walter** <span style="color:grey; font-size: -1pt;">20:35:55 UTC</span>

&nbsp;&nbsp;it’s a free text field, so it will trigger all kind of things. We can just exclude the field.

**maxleske** <span style="color:grey; font-size: -1pt;">20:36:16 UTC</span>

&nbsp;&nbsp;oh no... that's the US-ASCII rule...

**maxleske** <span style="color:grey; font-size: -1pt;">20:36:18 UTC</span>

&nbsp;&nbsp;I'll take it

**dune73** <span style="color:grey; font-size: -1pt;">20:36:31 UTC</span>

&nbsp;&nbsp;Thank you!

**dune73** <span style="color:grey; font-size: -1pt;">20:37:13 UTC</span>

&nbsp;&nbsp;I think #2329 is not really worth our time, which brings us closer to the end, but there is still #2390: Our own recommended rules.

**dune73** <span style="color:grey; font-size: -1pt;">20:37:32 UTC</span>

&nbsp;&nbsp;I think it is important we make up our mind if we are able to do this for the release.

**dune73** <span style="color:grey; font-size: -1pt;">20:37:49 UTC</span>

&nbsp;&nbsp;I'm tempted, but then I am also very busy on too many fronts.

**xanadu** <span style="color:grey; font-size: -1pt;">20:37:59 UTC</span>

&nbsp;&nbsp;No. That's at least as much work as the scoring reorganisation, right?

**xanadu** <span style="color:grey; font-size: -1pt;">20:38:07 UTC</span>

&nbsp;&nbsp;And that took a few months to get finished?

**xanadu** <span style="color:grey; font-size: -1pt;">20:38:44 UTC</span>

&nbsp;&nbsp;And it would need tonnes of testing, presumably.

**walter** <span style="color:grey; font-size: -1pt;">20:38:48 UTC</span>

&nbsp;&nbsp;if we don't do it in 4.0 it might have to wait for 5.0 because this also can be a change with unexpected results 

**xanadu** <span style="color:grey; font-size: -1pt;">20:39:23 UTC</span>

&nbsp;&nbsp;Important enough to push back 4.0, then? Just throwing out ideas :slightly_smiling_face:

**walter** <span style="color:grey; font-size: -1pt;">20:39:29 UTC</span>

&nbsp;&nbsp;or am I too scared?

**walter** <span style="color:grey; font-size: -1pt;">20:40:25 UTC</span>

&nbsp;&nbsp;I think 4.0 is the perfect time but we have to get it right the first time!

**dune73** <span style="color:grey; font-size: -1pt;">20:41:04 UTC</span>

&nbsp;&nbsp;Actually, I believe it does not really have to be tied to a specific release. The recommended rules are independent from CRS so far and by providing them on our own, we bring them closer to CRS, but I think we should be able to run / optimize them on their own.

**dune73** <span style="color:grey; font-size: -1pt;">20:41:40 UTC</span>

&nbsp;&nbsp;If I am correct, we could start to work on it _after_ 4.0 is out and guide people to adopt it as we move along and improve it.

**dune73** <span style="color:grey; font-size: -1pt;">20:41:56 UTC</span>

&nbsp;&nbsp;But of course it would be sweet do be done by 4.0 but I think it might be risky.

**walter** <span style="color:grey; font-size: -1pt;">20:42:06 UTC</span>

&nbsp;&nbsp;I agree

**dune73** <span style="color:grey; font-size: -1pt;">20:43:55 UTC</span>

&nbsp;&nbsp;The problem is this:
200005: Leave it intact and add new, second internal error (PCRE match limit error) detection rule in the 949xxx range/file as a scoring rule (Probably 949040; it is not really a detection rule and we want to make sure it really happens right before 949110).

**dune73** <span style="color:grey; font-size: -1pt;">20:45:32 UTC</span>

&nbsp;&nbsp;But honestly this can be done after 4.0 and if people want to roll with it, then they can always patch. (A plugin is not a solution, since the rule really has to sit between 94xxxx and 949110.)

**dune73** <span style="color:grey; font-size: -1pt;">20:46:31 UTC</span>

&nbsp;&nbsp;I do not see anybody super-eager to push this at all costs, so we agree it's gone for 4.0?

**fzipitria** <span style="color:grey; font-size: -1pt;">20:46:36 UTC</span>

&nbsp;&nbsp;Yes

**dune73** <span style="color:grey; font-size: -1pt;">20:47:42 UTC</span>

&nbsp;&nbsp;Good. So the case is closed.

**dune73** <span style="color:grey; font-size: -1pt;">20:47:56 UTC</span>

&nbsp;&nbsp;Is there anything else to talk about for the meeting tonight?

**maxleske** <span style="color:grey; font-size: -1pt;">20:48:01 UTC</span>

&nbsp;&nbsp;I didn't put the PR for test suite performance improvement into 4.0 because it doesn't really need to be there. However, we've already added a ton of tests and @walter is going to add a bunch more it seems. This means, test run times will go up further.
What do you think? Should we try to get the performance improvement in to 4.0 too (it will require a version update to ftw)?

**dune73** <span style="color:grey; font-size: -1pt;">20:48:42 UTC</span>

&nbsp;&nbsp;Is this ftw or go-ftw?

**maxleske** <span style="color:grey; font-size: -1pt;">20:48:46 UTC</span>

&nbsp;&nbsp;ftw

**dune73** <span style="color:grey; font-size: -1pt;">20:49:10 UTC</span>

&nbsp;&nbsp;I seem to remember next release was supposed to run with ftw and afterwards we abandon it in favor or go-ftw?

**maxleske** <span style="color:grey; font-size: -1pt;">20:49:11 UTC</span>

&nbsp;&nbsp;We use ftw to run tests on GitHub

**dune73** <span style="color:grey; font-size: -1pt;">20:49:48 UTC</span>

&nbsp;&nbsp;That means if we need the performance improvement for the release (bc it makes life and release easier), then let's push it.

**dune73** <span style="color:grey; font-size: -1pt;">20:50:00 UTC</span>

&nbsp;&nbsp;Afterwards, I do not see much need anymore.

**dune73** <span style="color:grey; font-size: -1pt;">20:50:05 UTC</span>

&nbsp;&nbsp;Or am I wrong?

**maxleske** <span style="color:grey; font-size: -1pt;">20:50:39 UTC</span>

&nbsp;&nbsp;I mean, the tests work and finish eventually. So I'm not sure how much of a painpoint this is.

**maxleske** <span style="color:grey; font-size: -1pt;">20:50:58 UTC</span>

&nbsp;&nbsp;@fzipitria @walter you usually use go-ftw. What's your opinion?

**fzipitria** <span style="color:grey; font-size: -1pt;">20:51:29 UTC</span>

&nbsp;&nbsp;¯\\\_(ツ)\_/¯

**fzipitria** <span style="color:grey; font-size: -1pt;">20:51:44 UTC</span>

&nbsp;&nbsp;I asked Federico to get a review

**walter** <span style="color:grey; font-size: -1pt;">20:51:53 UTC</span>

&nbsp;&nbsp;I have never gotten FTW to work properly on my machine. It fails tests randomly. Never been able to figure this out. Go-FTW worked for me. So now I use that.

**fzipitria** <span style="color:grey; font-size: -1pt;">20:51:55 UTC</span>

&nbsp;&nbsp;The problem is that the ftw might be used by other people

**fzipitria** <span style="color:grey; font-size: -1pt;">20:52:13 UTC</span>

&nbsp;&nbsp;I’ll try to help you push that one

**dune73** <span style="color:grey; font-size: -1pt;">20:52:20 UTC</span>

&nbsp;&nbsp;OK

**fzipitria** <span style="color:grey; font-size: -1pt;">20:52:29 UTC</span>

&nbsp;&nbsp;But in the end, we will be removing the ftw tests

**fzipitria** <span style="color:grey; font-size: -1pt;">20:52:45 UTC</span>

&nbsp;&nbsp;Now that we know that go-ftw does the same

**fzipitria** <span style="color:grey; font-size: -1pt;">20:52:58 UTC</span>

&nbsp;&nbsp;But way faster

**maxleske** <span style="color:grey; font-size: -1pt;">20:53:07 UTC</span>

&nbsp;&nbsp;Ok. In that case I don't really see any reason to include this in 4.0

**maxleske** <span style="color:grey; font-size: -1pt;">20:53:19 UTC</span>

&nbsp;&nbsp;I'll focus my energy on go-ftw instead

**maxleske** <span style="color:grey; font-size: -1pt;">20:53:40 UTC</span>

&nbsp;&nbsp;(maybe it can make use of my log marker idea)

↳ **fzipitria** <span style="color:grey; font-size: -1pt;">20:54:33 UTC</span>
&nbsp;&nbsp;&nbsp;&nbsp;Definitely!!!!!!
↳ **maxleske** <span style="color:grey; font-size: -1pt;">20:55:07 UTC</span>
&nbsp;&nbsp;&nbsp;&nbsp;:slightly_smiling_face:
**dune73** <span style="color:grey; font-size: -1pt;">20:54:14 UTC</span>

&nbsp;&nbsp;Anything else?

**dune73** <span style="color:grey; font-size: -1pt;">20:54:55 UTC</span>

&nbsp;&nbsp;Thank you for the protocol @franbuehler

**dune73** <span style="color:grey; font-size: -1pt;">20:55:13 UTC</span>

&nbsp;&nbsp;So let's close this for tonight then. Thank you all for your participation and support!

**walter** <span style="color:grey; font-size: -1pt;">20:55:23 UTC</span>

&nbsp;&nbsp;Yayy! Until next time!

**maxleske** <span style="color:grey; font-size: -1pt;">20:55:27 UTC</span>

&nbsp;&nbsp;Does anyone run Nextcloud?

↳ **fzipitria** <span style="color:grey; font-size: -1pt;">20:55:54 UTC</span>
&nbsp;&nbsp;&nbsp;&nbsp;I think it is in the University
**fzipitria** <span style="color:grey; font-size: -1pt;">20:55:39 UTC</span>

&nbsp;&nbsp;:wave:

**walter** <span style="color:grey; font-size: -1pt;">20:55:42 UTC</span>

&nbsp;&nbsp;Not me, but maybe they have a nice docker container?

↳ **xanadu** <span style="color:grey; font-size: -1pt;">20:56:15 UTC</span>
&nbsp;&nbsp;&nbsp;&nbsp;They do. I've used it for CRS testing before. It's easy to set up, IIRC.
↳ **maxleske** <span style="color:grey; font-size: -1pt;">20:57:01 UTC</span>
&nbsp;&nbsp;&nbsp;&nbsp;ok, maybe I'll try that
**franbuehler** <span style="color:grey; font-size: -1pt;">20:55:53 UTC</span>

&nbsp;&nbsp;Yes, we do, but without CRS I think. :see_no_evil:

**maxleske** <span style="color:grey; font-size: -1pt;">20:56:46 UTC</span>

&nbsp;&nbsp;Hm. I need to know what kind of templates the guy from the PR is talking about. There are `<daten>`  tags in there, which looks weird (he says it's markdown...)

**maxleske** <span style="color:grey; font-size: -1pt;">20:57:07 UTC</span>

&nbsp;&nbsp;Thanks!

**maxleske** <span style="color:grey; font-size: -1pt;">20:57:11 UTC</span>

&nbsp;&nbsp;Good night!

**maxleske** <span style="color:grey; font-size: -1pt;">20:57:21 UTC</span>

&nbsp;&nbsp;(or other time of day :D)

**dune73** <span style="color:grey; font-size: -1pt;">20:57:23 UTC</span>

&nbsp;&nbsp;Good night everybody!

**walter** <span style="color:grey; font-size: -1pt;">20:57:27 UTC</span>

&nbsp;&nbsp;good day!

**franbuehler** <span style="color:grey; font-size: -1pt;">20:57:36 UTC</span>

&nbsp;&nbsp;Good night and good day for Felipe

**Paul Beckett** <span style="color:grey; font-size: -1pt;">20:57:37 UTC</span>

&nbsp;&nbsp;Good night

**airween** <span style="color:grey; font-size: -1pt;">20:58:18 UTC</span>

&nbsp;&nbsp;good night!

**xanadu** <span style="color:grey; font-size: -1pt;">20:58:21 UTC</span>

&nbsp;&nbsp;Good night

**dune73** <span style="color:grey; font-size: -1pt;">21:20:11 UTC</span>

&nbsp;&nbsp;For those interested in the perfect early blocking use case.

**dune73** <span style="color:grey; font-size: -1pt;">21:24:58 UTC</span>

&nbsp;&nbsp;Step 1: Vuln scanner does HTTP request for IP address port 443. Host header numeric.
Step 2: Server catches request and redirects to application under /appl, Location header is FQDN. Redirect happens before CRS numeric host header rule has been executed (phase 2 in CRS 3.3) or the rule has triggered, but blocking only happens in phase 2 (-> CRS 3.4-dev)
Step 3: Scanner follows redirect and does a new HTTP request, this time with FQDN in the host header
Step 4: Nothing to complain about anymore for CRS

Now with early blocking enabled and anomaly threshold down to 3 (-> numeric host header rule only scores 3), the scanner would not get the redirect, but a 403 and it would be blocked.

I get so many of these numeric host header requests on the default www service on a given IP address. And I would like to block them before they continue with more and more requests. Tell them 403 and go away, fail2ban if it has to be.

**Paul Beckett** <span style="color:grey; font-size: -1pt;">21:48:58 UTC</span>

&nbsp;&nbsp;I always bind default host to a dummy site that bins request which solves that particular problem

**dune73** <span style="color:grey; font-size: -1pt;">22:38:18 UTC</span>

&nbsp;&nbsp;That's also a great technique!

