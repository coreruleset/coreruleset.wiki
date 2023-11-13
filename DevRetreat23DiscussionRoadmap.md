# Roadmap

Date: 2023-11-06<br/>

Participants: FIXME Dev Retreat participants

This was a FIXME minute group discussion.


## Links

* [Roadmap 2022](https://github.com/coreruleset/coreruleset/wiki/DevRetreat22WorkshopRoadmap)

## Discussion

* FIXME

## Decisions

- Move away from using plain _SecRule_ language and use a structured format
  - This implies we are going to generate the CRS in the future based in this format
  - We need to have a parser to read the actual conf files, and write the CRS in the original format
  
- After the major v4.0 release, we want to have a minor version where we focus on:
  - Cleanup old rules
  - Have each rule better documented
  - Performance tests included

### Release cycle
  - From BB, we learned that we should not postpone releases
  - We'll have an LTS release for the v4 major releases. See [semantic versioning](https://semver.org/). MAJOR.MINOR.PATCH
  - We cut monthly releases (if there were changes)
 
Here is a scheme with example release numbers:

```
			Standard Releases	LTS1		LTS2
			[new rules]		[no new rules]	[no new rules]
	December	4.0.0					3.3.6 LTS
	January		4.1.0			4.0.1 LTS
	February	4.2.0			
	March		4.3.0			4.0.2 LTS	
	April		4.4.0			4.0.3 LTS	3.3.7 LTS
	...
	March 2024	4.15.0			4.15.0 LTS	4.0.8 LTS         (The 3.3.x release is now EOL)

In this scheme, the first digit represents the major release, 
the 2nd digit the monthly minor release, the 3rd digit 
the patch release where we fix false positive and breaking bugs.

```

### Meetings

- The second meeting of the month will address stale PRs. They could be tagged or filtered by TTL.

### Subprojects

Besides the listed in the previous edition, we add:

- Rule Language
  - Decision: A new repo was created and once the initial information is gathered, it will be made public.
- DevOnDuty

### Project Management

- We still pay the full amount to Christian, taking into account that the mean in the past 2 years is more than the threshold.
- We need support from OWASP for fundraising (they have stated in their September 2023 meeting that they will be having a fundraising subproject/committee)