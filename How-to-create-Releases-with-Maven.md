This manual applies to all CITE projects using Maven.

# How to configure and use the Maven release plugin (recommended workflow)

## Configure Maven release plugin

Following is a recommended Maven release plugin configuration for all projects:
```
      <plugin>
        <artifactId>maven-release-plugin</artifactId>
        <version>2.5.3</version>
        <configuration>
          <autoVersionSubmodules>true</autoVersionSubmodules>
          <tagNameFormat>@{project.version}</tagNameFormat>
        </configuration>
      </plugin>
```

## Execute release with Maven release plugin

Execute followings commands to create a release:
```
mvn -Dresume=false -DdryRun=true release:prepare
mvn -Dresume=false release:prepare
```
When remote artefact repository is available (e.g. Nexus), second command should be replaced by:
```
mvn -Dresume=false release:prepare release:perform
```

# How to publish sites (recommended workflow)

## Configure Maven scm publish plugin

Following is a recommended Maven configuration for all projects:
```
...
      <plugin>
        <artifactId>maven-site-plugin</artifactId>
        <configuration>
          <skipDeploy>true</skipDeploy>
        </configuration>
      </plugin>
...
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-scm-publish-plugin</artifactId>
        <version>1.1</version>
        <configuration>
          <content>${project.reporting.outputDirectory}</content>
          <scmBranch>gh-pages</scmBranch>
        </configuration>
        <executions>
          <execution>
            <id>scm-publish</id>
            <phase>site-deploy</phase>
            <goals>
              <goal>publish-scm</goal>
            </goals>
          </execution>
        </executions>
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

Execute followings command to publish sites:
```
mvn clean install site-deploy
```
If a release shall be deployed, check out the tag of the release first.