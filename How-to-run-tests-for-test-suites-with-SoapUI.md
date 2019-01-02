**Attention**: Parts of this manual are outdated. Please use https://github.com/opengeospatial/ets-wfs20/ as reference instead.

# Create SoapUI test suite

Create SoapUI project file for target test suite and push it to ```src/test/resources/soapui/[TEST_SUITE_ID]-soapui-project.xml```.

Hints:

* All custom configuration variables should be defined on project level. Otherwise, Maven cannot modify them.
* Use custom configuration variables which are described below.

# System tests

## Update Maven configuration

Add following to pom.xml.

```xml
...
  <properties>
    <soapui.teamengine.endpoint>[ADD_CONTENT]</soapui.teamengine.endpoint>
    <soapui.ets.version>[ADD_CONTENT]</soapui.ets.version>
    <soapui.iut>[ADD_CONTENT]</soapui.iut>
    <soapui.tests.passed>[ADD_CONTENT]</soapui.tests.passed>
    <soapui.tests.skipped>[ADD_CONTENT]</soapui.tests.skipped>
    <soapui.tests.failed>[ADD_CONTENT]</soapui.tests.failed>
  </properties>
...
      <plugin>
        <groupId>com.smartbear.soapui</groupId>
        <artifactId>soapui-maven-plugin</artifactId>
        <version>5.4.0</version>
        <inherited>false</inherited>
        <dependencies>
          <dependency>
            <groupId>com.jgoodies</groupId>
            <artifactId>forms</artifactId>
            <version>1.0.7</version>
          </dependency>
        </dependencies>
        <configuration>
          <projectFile>src/test/resources/soapui/[TEST_SUITE_ID]-soapui-project.xml</projectFile>
          <junitReport>true</junitReport>
          <testFailIgnore>true</testFailIgnore>
          <projectProperties>
            <value>teamengine.endpoint=${soapui.teamengine.endpoint}</value>
            <value>ets.version=${soapui.ets.version}</value>
            <value>iut=${soapui.iut}</value>
            <value>tests.passed=${soapui.tests.passed}</value>
            <value>tests.skipped=${soapui.tests.skipped}</value>
            <value>tests.failed=${soapui.tests.failed}</value>
          </projectProperties>
        </configuration>
      </plugin>
...
  <pluginRepositories>
    <pluginRepository>
      <id>smartbear-sweden-plugin-repository</id>
      <url>http://www.soapui.org/repository/maven2/</url>
    </pluginRepository>
  </pluginRepositories>
...
```

Caution: All place holders (```[...]```) must be replaced.

## Create Jenkinsfile

Create Jenkinsfile with path ```jenkinsfiles/test/Jenkinsfile``` and add following content.

```
pipeline {
  agent any
  tools {
    maven 'mvn'
    jdk 'JDK 8'
  }
  stages {
    stage('Preparation') {
      steps{
        deleteDir()
        sh 'git clone git@github.com:opengeospatial/[TEST_SUITE_ID].git .'
      }
    }
    stage('Test') {
      steps{
        sh 'mvn --version'
        sh 'mvn clean com.smartbear.soapui:soapui-maven-plugin:test -Dsoapui.teamengine.endpoint=${teamengineEndpoint} -Dsoapui.ets.version=${etsVersion} -Dsoapui.iut=${iut} -Dsoapui.tests.passed=${testsPassed} -Dsoapui.tests.skipped=${testsSkipped} -Dsoapui.tests.failed=${testsFailed}'
      }
    }
    stage('Results') {
      steps{
        junit 'TEST-*.xml'
      }
    }
  }
}
```

Caution: All place holders (```[...]```) must be replaced.

Now, SoapUI tests can be executed with any Jenkins instance by using the Jenkinsfile.

## Run system tests

### Requirements

* Maven, Java and Git must be installed.
* Target test suite must be cloned.

### Run tests manually

# Integration tests

## Preconditions

During integration-test Maven phase a running instance of target test suite must be available via REST interface.

This can be accomplished by using Docker.
Following configuration must be done: [How to create Docker Images of test suites](https://github.com/opengeospatial/cite/wiki/How-to-create-Docker-Images-of-test-suites)

## Update Maven configuration

## Create or update Jenkinsfile

Now, SoapUI tests can be executed with any Jenkins instance by using the Jenkinsfile.

## Run integration tests

### Requirements

* Maven, Java and Git must be installed.
* Docker must be installed and must be executable by user running the build.
* Target test suite must be cloned.

### Run tests manually
