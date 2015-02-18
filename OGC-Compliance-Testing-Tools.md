This wiki provides guidance on developing OGC Compliance tools.

## Projects:
Various [projects](projects) are part of the OGC Compliance Program. These projects are composed of a test harness (TEAM Engine) and test scripts (in CTL and TestNG) and utility tools.

## Management of Releases
Every test suite for an OGC standard has its own repository. 

## Naming

Tests Suites names follow this convention: 

	ets-[Abbreviation][MayorNumber][MinorNumber]

For example: 

	ets-gml32


- **Abbreviation**: Is the abbreviation of the standard. For example gml, wfs, wms
- **Mayor Number**: Is the Mayor Number of the standard version. For example for GML 3.2.1 is 3 and for WFS 2.0 is 2
- **Minor Number**: Is the Minor Number of the standard version. For example for GML 3.2.1 is 2 and for WFS 2.0 is 0

Test suites in GitHub can be found by following this URL:

	https://github.com/opengeospatial/[name]

For example:	

	https://github.com/opengeospatial/ets-wcs10

## Versioning of revisions

Every time there is a new release of the test, the code should be tagged following the convention explained in this section.

The revision number uses a double digit number, where m and n are non negative numbers:

        m.n

The version depends on the state of the test:

- In development: 0.n (e.g. 0.2)
- Submitted for OGC voting approval m.0RC (e.g. 2.0RC) 
- Approved m.n (e.g. 2.0)

n increments whenever:

- bug fix
- minor enhancement of the test

m increments whenever:

- new conformance class is added


The master branch contains the latest code, not stable and not always fully tested. The version in master is:
		
		m.n-SNAPSHOT
	
For Example:
		
		1.0-SNAPSHOT



The version matches the milestone in the tracker.


## Issues Management

Issues are capture for each test in their own repository. Once they are closed they are assigned a milestone. Issues are prioritize in weekly meeting with developers and OGC staff.


## Code Conventions