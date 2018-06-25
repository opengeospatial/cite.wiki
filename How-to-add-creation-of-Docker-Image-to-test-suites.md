# Configure Maven

# Create Docker Image and create and start Docker Containers

## Requirements

* Maven, Java and Git must be installed.
* Docker must be installed on OS and must be executable by user running the build.
* Target test suite must be cloned.

## Build Docker Image

* Command: ```mvn clean install -Pdocker```
* Result: Docker Image with Name ```opengeospatial/[TEST_SUITE_ID]``` is created.

## Build Docker Image and create and start Docker Containers

* Command: ```mvn clean install docker:run -Pdocker```
* Result: Test suite can be accessed via http://localhost:8081/teamengine