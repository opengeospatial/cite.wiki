# Conformance Testing with TestNG Cookbook

## Contents

1. [Introduction](#s1)
2. [Add a dependency on a third-party library](#s2)
3. [Process test run arguments](#s3)
4. [Create a common test fixture](#s4)

-----

## <a name="s1">1</a> Introduction

This guide assumes you have read _Conformance Testing with TestNG_ and have generated 
a new test suite using the Maven archetype as described in that document. This document 
presents some recipes for modifying a pristine test suite in order to implement specific 
test requirements. The OGC [GeoPackage](http://www.geopackage.org/) specification will 
be used to provide concrete examples.

## <a name="s2">2</a> Add a dependency on a third-party library

It is common to make use of external libraries in order to implement new test methods.
In this case we need a JDBC driver to access a SQLite database. This is accomplished by 
simply adding the following dependency to the project POM file:

```xml
<dependency>
  <groupId>org.xerial</groupId>
  <artifactId>sqlite-jdbc</artifactId>
  <version>3.8.11.2</version>
</dependency>
```

The driver will be available in the classpath as a compile dependency (the default scope).


## <a name="s3">3</a> Process test run arguments

The conformance test suite will accept one or more arguments that identify the 
test subject, or implementation under test (IUT). The value of the _iut_ argument 
is expected to be an absolute URI that refers to the IUT; in our example this 
should be a GeoPackage file. The built-in listener `PrimarySuiteListener` (provided 
by the teamengine-spi module) adds the supplied test run arguments to the collection 
of suite-level parameters. The arguments can then be validated and processed by
the `SuiteFixtureListener` in the root package. In the processSuiteParameters method 
the _iut_ argument value is dereferenced and the resulting entity is saved to a 
local file. The File object is set as the value of the suite attribute named 
"testSubjectFile"; it can then be accessed as needed.

```java
void processSuiteParameters(ISuite suite) {
    Map<String, String> params = suite.getXmlSuite().getParameters();
    TestSuiteLogger.log(Level.CONFIG, "Suite parameters\n" + params.toString());
    String iutParam = params.get(TestRunArg.IUT.toString());
    if ((null == iutParam) || iutParam.isEmpty()) {
        throw new IllegalArgumentException("Required test run parameter not found: " + TestRunArg.IUT.toString());
    }
    URI iutRef = URI.create(iutParam.trim());
    File gpkgFile = null;
    try {
        gpkgFile = URIUtils.dereferenceURI(iutRef);
    } catch (IOException iox) {
        throw new RuntimeException("Failed to dereference resource located at " + iutRef, iox);
    }
    TestSuiteLogger.log(Level.FINE, String.format("Wrote test subject to file: %s (%d bytes)",
            gpkgFile.getAbsolutePath(), gpkgFile.length()));
    suite.setAttribute(SuiteAttribute.TEST_SUBJ_FILE.getName(), gpkgFile);
}
```


## <a name="s4">4</a> Create a common test fixture

It is often convenient to create a shared test fixture, and the `CommonFixture` class 
in the root package may be used for this purpose. In this test suite a shared fixture 
contains the following elements:

* a SQLite database file containing a GeoPackage;
* a JDBC DataSource for accessing the SQLite database.

```java
/** A SQLite database file containing a GeoPackage. */
protected File gpkgFile;
/** A JDBC DataSource for accessing the SQLite database. */
protected DataSource dataSource;

/**
 * Initializes the common test fixture. The fixture includes the following
 * components:
 * <ul>
 * <li>a File representing a GeoPackage;</li>
 * <li>a DataSource for accessing a SQLite database.</li>
 * </ul>
 * 
 * @param testContext
 *            The test context that contains all the information for a test
 *            run, including suite attributes.
 */
@BeforeClass
public void initCommonFixture(ITestContext testContext) {
    Object testFile = testContext.getSuite().getAttribute(SuiteAttribute.TEST_SUBJ_FILE.getName());
    if (null == testFile || !File.class.isInstance(testFile)) {
        throw new IllegalArgumentException(
                String.format("Suite attribute value is not a File: %s", SuiteAttribute.TEST_SUBJ_FILE.getName()));
    }
    this.gpkgFile = File.class.cast(testFile);
    SQLiteConfig dbConfig = new SQLiteConfig();
    dbConfig.setSynchronous(SynchronousMode.OFF);
    dbConfig.setJournalMode(JournalMode.MEMORY);
    dbConfig.enforceForeignKeys(true);
    SQLiteDataSource sqliteSource = new SQLiteDataSource(dbConfig);
    sqliteSource.setUrl("jdbc:sqlite:" + this.gpkgFile.getPath());
    this.dataSource = sqliteSource;
}
```

