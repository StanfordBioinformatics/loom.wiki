Mostly following these instructions: http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#uploading-your-project-to-pypi

1. Create a PyPI user
2. Create a `~/.pypirc`
3. Ask to be added as a maintainer for loomengine on PyPI 
4. Install Loom in editable mode: https://github.com/StanfordBioinformatics/loom/wiki/Installation#installation-with-editable-git-repository
  - This will install twine and setuptools-git, which are used for packaging
  - This will also clone Loom as a Git checkout, which is used to detect which files to include in the package
5. Make your changes
6. Increment loom/VERSION according to PEP 0440: https://www.python.org/dev/peps/pep-0440/
  - Note that PyPI will only let you upload a given version number once.
  - Use post-release version numbers (for example, 0.1.2.post1) to reupload packaging/metadata changes with no code changes.
  - Use pre-release version numbers (for example, 0.1.3rc1) for development builds. These will not be installed by users running `pip install loomengine` unless they specify the `--pre` option.
7. From the root of the Loom repo:

  ```
  $ python setup.py sdist
  $ twine upload dist/loomengine-<version>.tar.gz
  ```
8. PyPI and pip can take a while to update their package list. To verify that pip sees your uploaded version without actually installing, try to install a large version number:

  ```
  $ pip install loomengine==999
  Collecting loomengine==999
    Could not find a version that satisfies the requirement loomengine==999 (from versions: 0.1.1a1, 0.1.1a2, 0.1.1a3, 0.1.1a4, 0.1.1a5, 0.1.1a6, 0.1.1a7)
  No matching distribution found for loomengine==999 
  ```