# Git branching model

In general we follow the model outlined in this blog post: [a successful git branching model](http://nvie.com/posts/a-successful-git-branching-model/)

In particular, this means that:

* Every commit to master should be a tagged release.
* New features should always be merged into development, never a release branch or master
* Commits to release branches should only be bug fixes. (Be sure to merge these back to the development branch as well)
* For bugfixes in master, use a hotfix branch. (Be sure to merge these back to the development branch as well)
* The major/minor versions are incremented upon creation of a new release branch. The patch version is incremented after a hotfix. (major.minor.patch)
* In development and feature branches, the version file has little meaning. Depend on git commit id instead.
* In release and hotfix branches, the version file represents the planned version number, but many commits may share a single version. A commit is the official release of a particular version number only if it is assigned that tag.
* Branches should follow this naming convention: master, development, release-\*, hotfix-\*, or \* (feature branches can have any descriptive name)
* Always use annotated tags, e.g. "git tag -a 1.2". This adds tagger and tag date information.

Open questions:

* How to handle a stable version of an old release? e.g. say we have a minor release 1.5.0 to master, followed by major release 2.0.0. We then find a bug in 1.5 and wish to patch it with release 1.5.1. Does that tag reside in a hotfix branch or the 1.5 release branch? Is it never merged back into master?

# Versioning

Follow the (http://semver.org/)[semantic versioning] convention: major.minor.patch

Open questions:

* Is semver compatible with pypi?
  * Yes: http://python-packaging-user-guide.readthedocs.io/en/latest/distributing/#choosing-a-versioning-scheme

# Releases

Release means three things:
* Tagging a commit
* Merging to master
* Releasing to pypi

All 3 should be done for every release. (Exception: when a bugfix for an old version follows a new major or minor release, do not merge the fixed old version to master.)