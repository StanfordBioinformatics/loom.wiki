# Git branches

The Loom development team follows the [successful git  branching model](http://nvie.com/posts/a-successful-git-branching-model/) described by Vincent Driessen

* **master** represents the latest stable release
* **development** represents the latest development version, which might not yet be released. Unit tests and integration tests should run and pass on every development commit.
* feature branches are used for developing new features, and are eventually merged back into development. They can be named anything, and tests aren't necessarily expected to pass on every commit.
* release branches are used if needed to isolate release candidates from from new changes going into development branch. They are named "prerelease-" followed by the release version being prepared, e.g. "prerelease-0.1.1". Releases on this branch will be tagged "0.1.1rc0, 0.1.1rc1, ... " up to the final release with tag "0.1.1"
