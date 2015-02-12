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

The revision number uses a single number that is augmented by one when a new revision comes available. Itfollows this convention:

		 [Number]

For Example:
		
		15

The master branch contains the latest code, not stable and not always fully tested. The version in master is:
		
		[Number]-SNAPSHOT
	
For Example:
		
		15-SNAPSHOT

Every time there is a new release of the test, the test is tagged following the [Number] convention.

The version matches the milestone in the tracker.


## Issues Management

Issues are capture for each test in their own repository. Once they are closed they are assigned a milestone. Issues are prioritize in weekly meeting with developers and OGC staff.


## Code Conventions