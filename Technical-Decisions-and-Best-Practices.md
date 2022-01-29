## Avoiding negative look-behind in regular expressions
Negative look-behind is a feature of backtracking regular expression engines like *PCRE2*. Non-backtracking engines like *re2* generally don't support look-around (i.e. look-ahead, look-behind, negative look-behind, etc.). In addition, there is a performance cost associated with look-around, which can be significant (for a better understanding of the drawbacks of backtracking I highly recommend reading [Russ Cox's articles on *re2*](https://github.com/google/re2/wiki/WhyRE2)).

The CRS project aims to leave the choice of regular expression engine up to the user and, therefore, we want to avoid look-around expressions.  We used to have a script that converted a negative look-behind expression into an equivalent form without negative look-behind but requiring users to convert rule expressions with a script before installing rules isn't good practice. Beside that, the equivalent form had its own performance drawbacks.

We recently succeeded in removing the last negative look-behind from the rules. While the solution was simple it took a while to get there. Here's a shortened version of the expression before the change:

```
SecRule FILES_NAMES|FILES "@rx (?<!&amp|&nbsp|&apos);|['\"=]"
```

The expression looks for any `;` that are **not** part of some known HTML entities, or some other meta characters. In short, the character class `[;'"=]` is not allowed to appear inside `name` or `filename` of a `multipart/form-data` request body.

The first thing to realise is, that in order to get rid of the negative look-behind we can simply invert the regular expression:

```
(?:&(?amp|nbsp|apos);|[^;'\"=]
```

Now, instead of looking for a "malicious" match, we've simply defined the legal format of the `filename` and `name` fields. But that means we now need to block a request when the expression **doesn't** match, so how can we do that? There are two parts to the answer. First, we need to adjust the expression slightly, because we now need to match the full string instead of searching for an occurrence:

```
^(?(?:&(?amp|nbsp|apos);|[^;'\"=])*$
```

With that in place we turn to a badly documented feature of ModSecurity, the rule inversion operator `!`. The exclamation mark will change the way the rule engine processes the operator (in our case `@rx`): the operator will be required to match **for all** variables and the rule action will be executed if that fails. It is important to realise that the inversion operator **does not** simply negate the regular expression match. Think about what it means to match all variables: before, we were looking for a match in **either** `FILES` or `FILES_NAMES`; now we are **requiring** a match **in both** `FILES` **and** `FILES_NAMES`.

With that out of the way, here's the final version of the rule:

```
SecRule FILES_NAMES|FILES "!@rx ^(?(?:&(?amp|nbsp|apos);|[^'\"=])*$"
```