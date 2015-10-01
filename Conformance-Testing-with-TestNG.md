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
testing framework. A Maven [archetype](http://maven.apache.org/archetype/) is available that 
provides a template for creating a new ETS; it quickly generates a rudimentary test suite that 
can be run immediately. The [source code](https://github.com/opengeospatial/ets-archetype-testng) 
is hosted at GitHub. Project releases are available in the [central Maven repository](http://search.maven.org/) 
with these coordinates (using the [latest version](https://repo1.maven.org/maven2/org/opengis/cite/ets-archetype-testng/) 
is always recommended):

    groupId: org.opengis.cite
    artifactId: ets-archetype-testng
    version: 2.4

In order to use the archetype and build the resulting test suite a [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/) 
(JDK) and [Apache Maven](https://maven.apache.org/) must be installed:

* JDK 7 or higher
* Apache Maven 3.0 or higher

To create a new test suite open a command shell and invoke the interactive __archetype:generate__ 
goal. It is necessary to specify the `ets-code` property at this point, the value of which must 
be a legal Java package name. For OGC test suites the convention is to identify the principal 
specification by major and minor version (wfs20, cat30, etc.). See Listing 1 for an example 
(note that long lines are broken in code listings using the '\' character).

**Listing 1: Using the archetype interactively**

    mvn archetype:generate \
        -Dfilter=org.opengis.cite:ets-archetype-testng \
        -Dets-code=alpha10

Several prompts will ask for various property values in order to generate the test suite 
project. The suggested default values may be modified if desired. It is also possible to 
create a test suite non-interactively in "batch" mode by using the -B flag as shown in 
Listing 2.

**Listing 2: Using the archetype in batch mode**

    mvn archetype:generate -B \
        -DarchetypeGroupId=org.opengis.cite \
        -DarchetypeArtifactId=ets-archetype-testng \
        -DarchetypeVersion=2.4 \
        -Dets-code=alpha10 \
        -DartifactId=ets-alpha10 \
        -Dpackage=org.opengis.cite.alpha10


## Defining a test suite

The TestNG framework offers considerable flexibility regarding the overall organization 
of a test suite. A test suite can be conveniently defined by an [XML file](http://testng.org/doc/documentation-main.html#testng-xml). 
Listing 3 shows the test suite definition produced when creating a new test suite from 
the Maven archetype (it's located at `src/main/resources/org/opengis/cite/${ets-code}/testng.xml`).

**Listing 3: A test suite definition file**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<suite name="${ets-code}-${version}" verbose="0" configfailurepolicy="continue">
  <parameter name="iut"  value=""/>

  <listeners>
    <listener class-name="org.opengis.cite.alpha10.TestRunListener" />
    <listener class-name="org.opengis.cite.alpha10.SuiteFixtureListener" />
    <listener class-name="org.opengis.cite.alpha10.TestFailureListener" />
  </listeners>

  <test name="Conformance Level 1">
    <packages>
      <package name="org.opengis.cite.alpha10.level1" />
    </packages>
  </test>
  <test name="Conformance Level 2">
    <packages>
      <package name="org.opengis.cite.alpha10.level2" />
    </packages>
  </test>
</suite>
```

Each &lt;test&gt; element occurring within a top-level &lt;suite&gt; element denotes 
a set of tests that corresponds to a conformance class or level. Each set contains 
one or more test classes that focus on particular capabilities or a functional area. 
A test class contains test methods that implement the actual test cases. In Listing 
3 the test classes are identified implicitly by package name. It is strongly 
recommended that each conformance class have a corresponding package that contains 
its constituent test classes. Keep in mind that the test sets (&lt;test&gt; elements) 
comprising a suite are executed in document order as they occur in the XML 
suite definition.

It is also possible to incorporate tests implemented in other test suites. This is 
accomplished by simply referring to the external packages or classes in the test 
suite definition. For example, the WFS 2.0 test suite includes several test classes 
from the GML 3.2 suite (see Listing 4).

**Listing 4: Incorporating tests from other suites**

```xml
<test name="All GML application schemas">
  <classes>
    <class name="org.opengis.cite.iso19136.general.XMLSchemaTests" />
    <class name="org.opengis.cite.iso19136.general.GeneralSchemaTests" />
    <class name="org.opengis.cite.iso19136.general.ModelAndSyntaxTests" />
    <class name="org.opengis.cite.iso19136.general.ComplexPropertyTests" />
  </classes>
</test>

<test name="Simple WFS">
  <packages>
    <package name="org.opengis.cite.iso19142.simple" />
  </packages>
</test>
```

Each test suite is packaged as a standard JAR file. All classes must be available 
on the classpath when a test suite is executed.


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

