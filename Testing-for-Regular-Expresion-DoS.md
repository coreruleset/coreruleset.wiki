One critical flaw that the PCRE library has is that regular expressions might introduce exponential time on the complexity of the text evaluated, hence the WAF engine will suffer from DoS. ReDoS is a fastastic but complex topic, you can read more about in these links:
- https://www.regular-expressions.info/redos.html
- https://github.com/engn33r/awesome-redos-security

For CRS, it means that we need to craft regular expressions without this problem. There are some tools that can help you verify your regular expression isn't going to be a problem:

- [regexploit](https://github.com/doyensec/regexploit)
- [msc_retest](https://github.com/digitalwave/msc_retest)

## Example 1: using regexploit

This tool is designed to:

- find regular expressions which are vulnerable to ReDoS
- give an example malicious string which will cause catastrophic backtracking

[Insert Example]

## Example 2: using msc_retest

[Insert Example]