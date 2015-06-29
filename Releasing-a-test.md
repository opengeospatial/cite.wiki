## Releasing a test
The lead developer of the test is responsible for releasing a test.

The process to release a test is as follows has two parts. One part is done by the test lead while the next part is sone by OGC staff.

Test lead should do the following:

- Master should contain the latests "stable" version. Make sure to run `git pull origin master` to make sure local master has the latest.
- Make sure it builds properly running `mvn clean install`
- Test locally the master branch with reference implementation (if there is one) or an available server (e.g. link reported in CITE Forum or issue tracker).
- If it is OK, continue, if not create or update the issue. 
- Review issues to be included in the release. 
	- Update title if appropriate
	- Tag, if they are not tagged
- Update release notes, usually the file is at src/site/markdown/relnotes.md
	- Add a new title for the revision, if there is not one already
	- Copy the issues to be included in the release, link and title
	- Add any other highlight
- Commit to master.
- Do release. Run this [script](https://github.com/opengeospatial/cite/blob/master/build/build_release.sh) to release and create the GitHub pages.
- Create an issue in the [teamengine issue tracker](https://github.com/opengeospatial/te-releases/issues). Title should contain: [Abbreviation] [version] revision [revision] in Beta. For example: WFS 1.1 revision 1.23 in production
	

OGC Staff should do the following:

- Assign the issue to a milestone
- Update the release file csv
- Create an issue for release in production the revision stated in the issue
	
