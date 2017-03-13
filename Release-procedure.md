# Release procedure
Loom typically issues a release every 2 weeks. To create a new release:

1. Designate the new release version number x.y.z according to the [semantic versioning](http://semver.org/) standard. (For backward-compatible changes to API, increment x. For backward-compatible changes, increment y. For patches, increment z.)
2. Create a release branch "x.y.z-prerelease",  Typically you will branch from the tip of the development branch, but you should branch from an old release if you are creating a patch for that release.
3. Increment the version in "doc/conf.py" and "loomengine/VERSION", update release notes in "doc/releasenotes.rst", and commit changes to the release branch.
4. Ensure that documentation is up to date.
5. Perform all non-functional tests and verify passing.
6. If testing reveals problems, submit changes and repeat tests.
8. Update the docker tag in all versions of stock settings to the release version number. (This docker image won't exist until after you create the release.)
7. Once a release is created, it must not be changed, so be sure that you are ready before proceeding! 

## If this is the highest available release version:

1. Merge the prerelease branch into master. 
2. Make an annotated tag on the final commit on the master branch, with the message "Release {your version}", e.g. git tag -a 0.5.3 -m 'Release 0.5.3'
3. Push the tagged commit: "git push origin master --tags"
4. Verify a corresponding Docker image is built and published on [Dockerhub](https://hub.docker.com/r/loomengine/loom/tags/).
5. Verify that documentation was published to [readthedocs](http://loom.readthedocs.io).
6. Merge master into development branch. (In this merge, you should keep the "development" docker image tag in the default settings rather than the release tag.)

## If this is NOT the highest available version but a patch release on an older version

1. Make an annotated tag on the final commit on the prerelease branch, with the message "Release {your version}", e.g. git tag -a 0.5.3 -m 'Release 0.5.3'
2. Push the tagged commit: "git push origin master --tags"
3. Verify a corresponding Docker image is built and published on [Dockerhub](https://hub.docker.com/r/loomengine/loom/tags/).
4. Verify that documentation was published to [readthedocs](http://loom.readthedocs.io).
5. In order to capture useful bugfixes and release notes, merge the prerelease branch into development branch. (In this merge, you should keep the "development" docker image tag in the default settings rather than the release tag.)
