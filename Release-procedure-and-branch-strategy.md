# Branches

The Loom development team follows the [successful git  branching model](http://nvie.com/posts/a-successful-git-branching-model/) described by Vincent Driessen

* **master** represents the latest stable release
* **development** represents the latest development version, which may not be released. Unit tests should run and pass on every development commit.
* feature branches are used for developing new features, and are eventually merged back into development. They can be named anything.
* release branches are created to prepare release candidates for release. They are named with the release version being prepared, followed by "-prerelease", e.g. 0.1.1-prerelease

# Semantic versioning
Loom uses the [semantic versioning](http://semver.org/) standard for release version numbers.

# Release procedure
Loom typically issues a release every 2 weeks. To create a new release:

1. Designate the new release version number x.y.z according to Semantic Versioning. (For backward-compatible changes to API, increment x. For backward-compatible changes, increment y. For patches, increment z.)
2. Create a release branch "x.y.z-prerelease",  Typically you will branch from the tip of the development branch, but you should branch from an old release if you are creating a patch for that release.
2. Increment the version in "doc/conf.py" and "loomengine/VERSION", update release notes in "doc/releasenotes.rst", and commit changes to the release branch.
3. Perform non-functional tests.
4. Verify that documentation is up to date.
5. Once a release is created, it must not be changed, so be sure that you are ready! To create the release, tag the final commit on the prerelease branch with the release version number (e.g. 0.5.3). 
6. Verify a corresponding Docker image is built and published on [Dockerhub](https://hub.docker.com/r/loomengine/loom/tags/).
6. Verify that documentation was published to [readthedocs](http://loom.readthedocs.io).
7. If this release is the highest available version, merge it into Master. (Skip this step if this was a patch release on an older version.)
8. If there were useful changes on the release branch, merge these back into development.