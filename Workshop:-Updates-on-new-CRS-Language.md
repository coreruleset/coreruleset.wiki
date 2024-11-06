# Updates on new CRS Language

Presentation on the state of the art on https://github.com/coreruleset/seclang_parser:

- It is already able to parse all the constructs used by CRS, plus most of the Seclang defined in the modsecurity webpage
- There is an additional project (not yet published) for obtaining YAML (and Go structs) from this parser
- There is a simple converter back to Seclang that does a decent job in going back to .conf files again

:point_right: With this we enable people to start digging into the parser and complete what's needed.

Next steps for the base tooling:
- Splitting rules in files.
- Join the splitted files back in structured files based on metadata.

## Presentation on a new Rust (tokio/hyper) WAF using CRS

We had a visit from Ismail Abdul Ghafoor and Talha Abdul Ghafoor and they showed us their development on a new Rust based WAF they are developing.

They talked about the problems they faced while using CRS on their engine, based on Cloudflare's Wirefilter (but highly modified by then) and using CRS + msc_pyparser solution to generate new rules.