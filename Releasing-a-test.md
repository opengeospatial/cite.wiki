## Releasing a test
The lead developer of the test is responsible for releasing a test.

The process to release a test has two processes. One process is done by the test lead while the next process is done by OGC staff.

### The test lead should do the following:

- The master branch should contain the latests "stable" version. Make sure to run `git pull origin master` to make sure local master has the latest.
- Make sure it builds properly running `mvn clean install`
- Test locally the master branch with reference implementation (if there is one) or an available server (e.g. link reported in CITE Forum or issue tracker).
- If it is OK, continue, if not create or update the issue. 
- Review closed issues to be included in the release. 
	- Update title if appropriate
	- Tag, if they are not tagged with the milestone number
- Update release notes, usually the file is at src/site/markdown/relnotes.md
	- Add a new title for the revision, if there is not one already
	- Copy the issues to be included in the release, link and title
	- Add any other highlights
- Commit to master.
- Do release. Run this [script](https://github.com/opengeospatial/cite/blob/master/build/build_release.sh) to release and create the GitHub pages.
- Create an issue in the [OGC release tracker](https://github.com/opengeospatial/te-releases/issues). Title should contain: [Abbreviation] [version] revision [revision] in Beta. For example: WFS 1.1 revision 1.23 in production
	

### OGC Staff should do the following:

- In the [OGC release tracker](https://github.com/opengeospatial/te-releases/issues) assign the issue to a milestone
- Update the release file csv
- Create a new issue in the tracker for releasing in production the revision stated in the issue. For example if the original issue is **WMS 1.3 revision 1.15 in Beta**, then the new issue is **WMS 1.3 revision 1.15 in Production**

### When will OGC release the test in the OGC testing infrastructure?

There is one release in beta and one release in production every month. They should happen in the last week of the month. If there are any changes on a test the test lead should have the test ready by the first 3 weeks.

If there is an issue (representing a release) in the OGC release tracker for a test, then it will be released in the month indicated by the milestone. For example the following test and revision was released in beta in 2015-06
- issue: WMS 1.1 revision 1.10 in beta 
- milestone: 2015-06 beta

[See link to 2015-06 beta release](https://github.com/opengeospatial/te-releases/issues?q=milestone%3A%222015-06+beta%22)


	