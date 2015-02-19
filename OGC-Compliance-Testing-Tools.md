This wiki provides guidance on developing OGC Compliance tools.

## Projects:
Various [projects](projects) are part of the OGC Compliance Program. These projects are composed of a test harness (TEAM Engine) and test scripts (in CTL and TestNG) and utility tools.

## Management of Releases
Every test suite for an OGC standard has its own repository. 

## Naming

Tests Suites names follow this convention: 

	ets-[Abbreviation][MajorNumber][MinorNumber]

For example: 

	ets-gml32


- **Abbreviation**: Is the abbreviation of the standard. For example gml, wfs, wms
- **Major Number**: Is the Major version number of the main specification. For example for GML 3.2.1 is 3 and for WFS 2.0 is 2
- **Minor Number**: Is the Minor version number of the main specification. For example for GML 3.2.1 is 2 and for WFS 2.0 is 0

A test suite should apply to any m.n implementation. Test suites in GitHub can be found by following this URL:

	https://github.com/opengeospatial/[name]

For example:	

	https://github.com/opengeospatial/ets-wcs10

## Versioning of test suites

Every time there is a new release of the test, the code should be tagged following the convention explained in this section.

The revision number uses a double digit number, where m and n are non-negative integers:

        m.n

The version depends on the state of the test:

- In development: 0.n (e.g. 0.2,0.3,..)
- Submitted for OGC voting approval: m.0-rc (e.g. 1.0-rc) 
- Approved (for compliance certification): m.n (e.g. 1.0)

```
Question: Are new conformance classes added after a test suite is initially approved also subject to approval?
```

n is incremented whenever:

- a bug is fixed
- an existing test is refactored or enhanced

m is incremented whenever:

- new tests are added (either to existing conformance classes or in new ones)

The master branch contains the latest code; it must _always_ build and should be stable enough that the test suite is runnable (even if not all tests have been fully verified). The version in master is:
		
		m.n-SNAPSHOT
	
For Example:
		
		1.0-SNAPSHOT

The version matches the milestone in the tracker.


## Issues Management

Issues are capture for each test in their own repository. Once they are closed they are assigned a milestone. Issues are prioritize in weekly meeting with developers and OGC staff.


## Code Conventions