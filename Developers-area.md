This page contains some information for getting started developing pyQode (for contributors or new members of the team)

## General considerations

pyQode is a namespace package. You should always use the same method for installing those package. E.g. you cannot install a package with your distribution's package manager and install another one using pip. You cannot install a package in develop mode and the others as regular packages.

For developing pyQode, we recommend running ``pip install -e .`` on each namespace package. This will install the package in development mode so that you can just pull the repository to get the latest changes. We also recommend working with a virtual environment isolated from the system site-packages. That way you develop new features in pyqode and keep a clean system to test the release or for developing another application which requires a stable version of pyQode.

## Versioning

We are using [semantic versioning](http://semver.org/) for versioning pyqode packages: ``MAJOR.MINOR.PATCH``. 

The MAJOR and MINOR version numbers are what we call the master pyQode version. The master version of a package guarantees its compatibility with other packages that have the same master version.

## Coding guidelines

pyQode is mainly written in python and closely follows the [PEP8 guidelines and naming conventions](http://legacy.python.org/dev/peps/pep-0008/).

Existing packages already test pep8 compliance using the [pytest-pep8](https://pypi.python.org/pypi/pytest-pep8) plugin.

If you are a contributor to an existing package, you should always try to check your code by running the PEP8 tests. Each repository contains information on how to run those tests. **Read the README!**

It is OK to follow the Qt conventions when working with Qt Designer *.ui files.

## Git workflow

We are using a light distributed git workflow. The master branch of the official repositories always reflects the latest state of the development. New features and bug fixes are made on a separate branch and submitted as pull request for review. Stable releases can be found in the tags or release sections of each repository. Those tags are then published to pypi.

## Testing

Every pyQode package has a test suite. We are always using [pytest](http://pytest.org/latest/) for running the test suite. Packages which supports different version of python (such as pyqode.core and pyqode.python) are using [tox](https://tox.readthedocs.org/en/latest/) to automate the test suite. Please refer to the README of each project to know how to run the test suite.

All tests are running automatically after every push on [Travis-CI](https://travis-ci.org/)

