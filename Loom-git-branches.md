# Git branches

The Loom development team follows the [successful git  branching model](http://nvie.com/posts/a-successful-git-branching-model/) described by Vincent Driessen

* **master** represents the latest stable release
* **development** represents the latest development version, which might not yet be released. Unit tests should run and pass on every development commit.
* feature branches are used for developing new features, and are eventually merged back into development. They can be named anything.
* release branches are created to prepare release candidates for release. They are named with the release version being prepared, followed by "-prerelease", e.g. 0.1.1-prerelease
