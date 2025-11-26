# Introduction
Over the past few weeks, we began to question why the quantitative testing in go-ftw consistently reported zero false positives. Since this testing relies on a large corpus of natural [language sourced from the University of Leipzig](https://wortschatz.uni-leipzig.de/en/download/eng), the absence of any detected false positives seemed unusual. As a result, part of this project now focuses on investigating the underlying reasons behind these results and fixing them.

# Results and Pull Requests

1. We realized the comparison was made between main and main instead of against the PR, which is why no diff showed up. This was fixed in PR [#4352](https://github.com/coreruleset/coreruleset/pull/4352).

2. We upgraded the checkout action to the latest version in PR [#4353](https://github.com/coreruleset/coreruleset/pull/4353).

3. We decided that the pipeline shouldn’t fail when new false positives appear. Instead, it will pause and require an additional approval. From now on, adding new false positives will need explicit approval. This was implemented in PR [#4358](https://github.com/coreruleset/coreruleset/pull/4358).