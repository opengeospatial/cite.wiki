# Conformance Testing with TestNG

## Getting started

The purpose of conformance testing is to determine the extent to which a product satisfies 
the requirements stipulated in the relevant specifications. In the context of the Open 
Geospatial Consortium's (OGC) [compliance program](http://cite.opengeospatial.org/), it is 
a kind of "black box" testing that examines the externally visible characteristics or 
behaviors of the implementation under test (IUT).

The OGC maintains a [testing facility](http://cite.opengeospatial.org/te2/) for its members
that currently provides access to test suites for more than 20 OGC specifications; some of 
these specifications are international standards that have been jointly produced with ISO 
([TC 211: Geographic information/Geomatics](http://www.isotc211.org/)). Every OGC specification 
includes an _abstract test suite_ (ATS) that describes the conformance requirements. The 
ATS--which generally appears in Annex A--establishes a basis for developing an _executable 
test suite_ (ETS) that is run to perform a conformity assessment.

The official OGC test harness ([TEAM Engine](https://github.com/opengeospatial/teamengine)) 
can execute test suites written using [TestNG](http://testng.org/), a popular Java-based 
testing framework. A Maven [archetype](http://maven.apache.org/archetype/maven-archetype-plugin/)
is available that provides a template for creating a new ETS; it quickly generates a 
rudimentary test suite that can be run immediately. The [source code](https://github.com/opengeospatial/ets-archetype-testng) 
is hosted at GitHub. Project releases are available in the [central Maven repository](http://search.maven.org/) 
with these coordinates (using the [latest version](https://repo1.maven.org/maven2/org/opengis/cite/ets-archetype-testng/) 
is always recommended):

    groupId: org.opengis.cite
    artifactId: ets-archetype-testng
    version: 2.4

In order to use the archetype and build the resulting test suite a [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/) 
(JDK) and Apache Maven must be installed:

* JDK 7 or higher
* [Apache Maven](https://maven.apache.org/) 3.0 or higher

To create a new test suite just call the interactive __archetype:generate__ goal and specify 
the required `ets-code` property, the value of which must be a legal Java package name. For 
OGC test suites the convention is to identify the principal specification by major and minor 
version (e.g. wfs20, cat30). For example:

    mvn archetype:generate -Dfilter=org.opengis.cite:ets-archetype-testng -Dets-code=alpha10

Several prompts will ask for various property values in order to generate the 
test suite project. The suggested default values may be modified if desired. 


## Test suite definition (testng.xml)
- conformance classes

## Test fixtures

## Test listeners 
- built-in listeners 
- custom listeners (pre-/post-processing, reporting, etc.)

## Test methods
- Implementation
- Custom assertions
- Assertion error messages 

## Test preconditions

## Test suite documentation
- README
- Javadoc overview
- site content
- CTL wrapper script 
- TE config file

## Unit tests


## Steps

1. Determine the name of the test.
   See [guide for naming a repository](https://github.com/opengeospatial/cite/wiki/OGC-Compliance-Testing-Tools)

1. Run the following command (from a local git repository). It will create a 'ets-{name}' folder that can then be committed to github:
 
         mvn archetype:generate -DarchetypeGroupId=org.opengis.cite -DarchetypeArtifactId=ets-archetype-testng -Dets-code={name}
   
   so for waterml 2.0 will be:
   
         mvn archetype:generate -DarchetypeGroupId=org.opengis.cite -DarchetypeArtifactId=ets-archetype-testng -Dets-code=waterml20

   Answer the questions. Use the defaults.
   
1. If not using an interactive mode, the following can be run (using the waterml 2.0.1 example):

         mvn archetype:generate \
         -DinteractiveMode=false \
         -DarchetypeGroupId=org.opengis.cite \
         -DarchetypeArtifactId=ets-archetype-testng \
         -DarchetypeVersion=2.1 \
         -Dets-code=waterml20 \
         -DartifactId=ets-waterml20 \
         -Dversion=2.0.1-r1-SNAPSHOT \
         -Dpackage=org.opengis.cite.waterml20 \
         -Dets-title="WaterML 2.0 Executable Test Suite" 

1. Edit the README file adding the link to the specifications and listing the conformance classes.