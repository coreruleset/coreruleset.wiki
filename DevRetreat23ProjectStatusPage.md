## Status Page

### Description / Goals

* See [discussion in 2021](https://github.com/coreruleset/coreruleset/wiki/DevRetreat21StatusPage)

### Participants

* fzipi
* redxanadu
* airween
* franbuehler
* dune73

### Links

* Previous work at dev retreat 2021: https://github.com/coreruleset/coreruleset/wiki/DevRetreat21StatusPage
* Status Page repo: https://github.com/coreruleset/status-page
* New issue with missing tests: https://github.com/coreruleset/coreruleset/issues/3351
* Old issue with missing tests: https://github.com/coreruleset/coreruleset/issues/2953

### Tasks

* [x] Do the math with regards to test coverage
* [x] Implement missing tests
* [x] Get pipeline / terraform up and running 
* [x] Get Azure setup up and running
* [x] Define report JSON
* [x] Run tests
* [x] Minimal display


## Report JSON

The report JSON is a concatenated JSON file that contains static items that we define by hand and the dynamic test run. That means we run the dynamic test and take the results and concatenate with a set of static entries where we assess the target platform ourselves from time to time. This means we get a single comprehensive json record for a platform on a given day. We can then archive this json record and track changes over time.

```
{ 
  "static-description": {
    "metadata": {
      "platform": "<string>",
      "crs-version": "<string>",
      "paranoia-level": "<string>"
    }
    "paranoia-levels": {
      "blocking-paranoia-level": "(full|limited|none)",
      "detection-paranoia-level": "(full|limited|none)"
    },
    "anomaly-scoring": {
      "dynamic-inbound-threshold": "(yes|no)",
      "dynamic-outbound-threshold": "(yes|no)"
    },
    "body": {
      "request-body-acccess": "(yes|no)",
      "response-body-acccess": "(yes|no)"
    },
    "rule-exclusions": {
      "exclude-rule-at-configtime": "(yes|partial|no)",
      "exclude-parameter-per-rule-at-configtime": "(yes|partial|no)",
      "exclude-rule-at-runtime": "(yes|partial|no)",
      "exclude-parameter-per-rule-at-runtime": "(yes|partial|no)",
      "exclude-tag-at-configtime": "(yes|partial|no)",
      "exclude-parameter-per-tag-at-configtime": "(yes|partial|no)",
      "exclude-tag-at-runtime": "(yes|partial|no)",
      "exclude-parameter-per-tag-at-runtime": "(yes|partial|no)",
    },
    "variables": {
      "tx_allowed_methods": "(yes|no)",
      "tx_allowed_request_content_type": "(yes|no)",
      "tx_allowed_http_versions": "(yes|no)",
      "tx_restricted_extensions": "(yes|no)",
      "tx_restricted_headers": "(yes|no)",
      "tx_allowed_request_content_type_charset": "(yes|no)",
      "tx_max_num_args": "(yes|no)",
      "tx_arg_name_length": "(yes|no)",
      "tx_arg_length": "(yes|no)",
      "tx_total_arg_length": "(yes|no)",
      "tx_max_file_size": "(yes|no)",
      "tx_combined_file_sizes": "(yes|no)"
    },
    "logging": {
      "alert-message": "(full|partial|none)",
      "debug": "(full|partial|none)"
    }
  },
  "live-tests": {
    "metadata": {
      "commit": "foo",
      "date": "2023-11-09 17:52:43",
      "success": 75,
      "fail": 44,
      "total": 119
    },
    "success": [
      "911100",
      "913100",
      "920120",
      "920170",
      ...
    ],
    "failed": [
      "920100",
      "920180",
      "920210",
      "920250",
      "920280",
      ...
    ]
  }
}

```

### Azure static-description.json

* https://github.com/coreruleset/coreruleset/wiki/DevRetreat23ProjectStatusPageAzureStaticDescription


## Display

For the MVP, we will be working with a static page or set of pages. The access will be top down / hierarchical. You enter on the platform overview and you can then drill down and eventuall jump to the rules or test repo.

### Views

The target is probably a page with 3 hierarchical views:

* Platform Overview
* Individual Platform 
* Tests of the Platform

For the the MVP, we have the view of the individual platform including the list of tests.

### Implementation

* Hugo rendering the JSON via the hugo `range` function within a layout.
* Saved in the status page repo in subfolder `display`
* Hugo setup following the quickstart tutorial: https://gohugo.io/getting-started/quick-start/
* Minimal page `test.md`
```
+++
title = 'CRS Support on Azure'
layout = 'crs-status-page'
date = 2023-11-11T08:47:34+01:00
draft = false
+++
```
* Layout in layout folder `layout/page/crs-status-page.html`
```
        ...

	{{ range $.Site.Data.crsstatus }}
	  <div>
	    <h3>Overview</h3>
	    <div>Paranoia level support (blocking): {{ .staticdescription.paranoialevels.blockingparanoialevel }}</div>
	    <div>Paranoia level support (detection): {{ .staticdescription.paranoialevels.detectionparanoialevel }}</div>
	    <div>Anomaly scoring (inbound): {{ .staticdescription.anomalyscoring.dynamicinboundthreshold }}</div>
	    <div>Anomaly scoring (outbound): {{ .staticdescription.anomalyscoring.dynamicoutboundthreshold }}</div>
	    <div>CRS version (commit): {{ .livetests.metadata.commit }}</div>
	    <div>Date of testrun: {{ .livetests.metadata.date }}</div>
	    <div>Total number of tests executed: {{ .livetests.metadata.total }}</div>
	    <div>Number of successful tests: {{ .livetests.metadata.success }}</div>
	    <div>Number of fail tests: {{ .livetests.metadata.fail }}</div>
	  </div>
	  <h3>Individual Tests</h3>
	{{ end }}

	{{ range $v := $.Site.Data.crsstatus }}
		<ul>
		{{ range $key, $value := .livetests.tests }}
			<li>
				{{ $key }} 
				{{ if ( eq $value "success" ) }} 
					{{ emojify ":check_mark_button:" }} 
				{{ else }}
					{{ emojify ":fire:" }} 
				{{ end }}
			</li>
		{{ end }}
		</ul>
	{{ end }}

        {{ .Content }}

        ...

```

### Launch of local hugo

```
$ git clone git@github.com:coreruleset/status-page.git crs-status-page
$ cd crs-status-page
$ git submodule update --init --recursive
$ cd display
$ hugo server --config hugo.toml
```
To access this PoC use: http://localhost:1313/test/

http://localhost:1313/azure/
http://localhost:1313/cloudflare/