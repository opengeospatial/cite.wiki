This manual applies to all CITE projects using Maven.

# How to configure and use the Maven release plugin

## Configure Maven release plugin

Following is a recommended Maven release plugin configuration for all projects:
```xml
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-release-plugin</artifactId>
        <version>2.5.3</version>
        <configuration>
          <autoVersionSubmodules>true</autoVersionSubmodules>
          <tagNameFormat>@{project.version}</tagNameFormat>
          <releaseProfiles>release</releaseProfiles>
        </configuration>
      </plugin>
```

## Create signed artefacts (optional, also see [How-to-deploy-on-Central-Maven-Repository](https://github.com/opengeospatial/cite-private/wiki/How-to-deploy-on-Central-Maven-Repository))

Add ```maven-gpg-plugin``` to ```pom.xml``` of project to be deployed:
```xml
  <profiles>
    <profile>
      <id>release</id>
      <build>
        <plugins>
          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-gpg-plugin</artifactId>
            <version>1.6</version>
            <executions>
              <execution>
                <id>sign-artifacts</id>
                <phase>verify</phase>
                <goals>
                  <goal>sign</goal>
                </goals>
                <configuration>
                  <!-- Enable if GPG 2.1+ is used -->
                  <!--<gpgArguments>
                    <arg>&#45;&#45;pinentry-mode</arg>
                    <arg>loopback</arg>
                  </gpgArguments>-->
                </configuration>
              </execution>
            </executions>
          </plugin>
        </plugins>
      </build>
    </profile>
  </profiles>
```

## Deploy artefacts to staging repository (optional, also see [How-to-deploy-on-Central-Maven-Repository](https://github.com/opengeospatial/cite-private/wiki/How-to-deploy-on-Central-Maven-Repository))

Add staging repository to ```pom.xml``` of project to be deployed:
```xml
  <distributionManagement>
    <repository>
      <id>sonatype-nexus-staging</id>
      <url>https://oss.sonatype.org/service/local/staging/deploy/maven2/</url>
    </repository>
  </distributionManagement>
```

## Execute release with Maven release plugin

Execute followings commands to create a release:
```
mvn -Dresume=false -DdryRun=true release:prepare
mvn -Dresume=false release:prepare
```
If optional steps were executed (signing and deploying artefacts to staging repository), second command should be replaced by:
```
mvn -Dresume=false release:prepare release:perform -Psign-artifacts-with-ogc
```

# How to publish sites

## Configure Maven scm publish plugin

Following is a recommended Maven configuration for all projects:
```xml
...
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-scm-publish-plugin</artifactId>
        <version>1.1</version>
        <configuration>
          <scmBranch>gh-pages</scmBranch>
        </configuration>
      </plugin>
...
  <distributionManagement>
    <site>
      <id>site</id>
      <url>[SCM_URL]</url>
    </site>
  </distributionManagement>
...
```
[SCM_URL] has to be replaced with the URL of the project repository (e.g. scm:git:git@github.com:opengeospatial/ets-gpkg12.git)

## Publish sites with Maven scm publish plugin

Execute following commands to publish sites:
```
mvn clean install site site:stage scm-publish:publish-scm
```
If a release shall be deployed, check out the tag of the release first.