Mostly following these instructions: http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#uploading-your-project-to-pypi

1. Create a PyPI user
2. Create a ~/.pypirc
3. Ask to be added as a maintainer for loomengine on PyPI 
4. Install Loom in editable mode: https://github.com/StanfordBioinformatics/loom/wiki/Installation#installation-with-editable-git-repository
  - This will install twine and setuptools-git, which are used for packaging
  - This will also clone Loom as a Git checkout, which is used to detect which files to include in the package
5. Make your changes
6. Increment VERSION according to PEP 0440: https://www.python.org/dev/peps/pep-0440/
  - Note: PyPI will only let you upload a given version number once, so use post-release version numbers to reupload packaging/metadata changes with no code changes
7. From root of Loom repo:

    `python setup.py sdist`

    `twine upload dist/loomengine-<version>.tar.gz`
