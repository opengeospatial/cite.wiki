# Test suite development using TestNG

## Contents
### Introduction
### Test suite definition & conformance classes (testng.xml)
### Test fixtures
### Test listeners (preprocessing)
### Test methods
#### Custom assertions
#### Assertion error messages
### Test preconditions
### Test suite documentation (site, Javadocs)
### Unit tests

## Prerequisites

Need maven 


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