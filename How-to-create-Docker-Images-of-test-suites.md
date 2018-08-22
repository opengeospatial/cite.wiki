# Create Dockerfile

Create Dockerfile for target test suite and push it to ```src/main/docker/Dockerfile```:

```
FROM tomcat:7.0-jre8

# add TEAM Engine webapp
ADD maven/dependency/teamengine-web-*.war /root/
RUN cd /root/ && unzip -q teamengine-web-*.war -d /usr/local/tomcat/webapps/teamengine

# add TEAM Engine common libs
ADD maven/dependency/teamengine-web-*-common-libs.zip /root/
RUN cd /root/ && unzip -q teamengine-web-*-common-libs.zip -d /usr/local/tomcat/lib

# add TEAM Engine console
ADD maven/dependency/teamengine-console-*-base.zip /root/
RUN cd /root/ && unzip -q teamengine-console-*-base.zip -d /root/te_base

# set TE_BASE
ENV JAVA_OPTS="-Xms1024m -Xmx2048m -DTE_BASE=/root/te_base"

# add ETS
ADD maven/[TEST_SUITE_ID]-*-ctl.zip /root/
RUN cd /root/ && unzip -q [TEST_SUITE_ID]-*-ctl.zip -d /root/te_base/scripts
ADD maven/[TEST_SUITE_ID]-*-deps.zip /root/
RUN cd /root/ && unzip -q -o [TEST_SUITE_ID]-*-deps.zip -d /usr/local/tomcat/webapps/teamengine/WEB-INF/lib

# run tomcat
CMD ["catalina.sh", "run"]
```

Caution: All place holders (```[...]```) must be replaced.

# Update Maven configuration

# Create Docker Image and create and start Docker Containers

## Requirements

* Maven, Java and Git must be installed.
* Docker must be installed and must be executable by user running the build.
* Target test suite must be cloned.

## Build Docker Image

* Command (executed in main directory of target test suite):
```
mvn clean install -Pdocker
```
* Result: Docker Image with Name ```opengeospatial/[TEST_SUITE_ID]``` is created.

## Build Docker Image and create and start Docker Container

* Command (executed in main directory of target test suite):
```
mvn clean install docker:run -Pdocker
```
* Result: Test suite can be accessed via http://localhost:8081/teamengine.