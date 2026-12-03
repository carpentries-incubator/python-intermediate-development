---
title: 4.3 Packaging Code for Release and Distribution
teaching: 0
exercises: 20
---

::::::::::::::::::::::::::::::::::::::: objectives

- Describe the steps necessary for sharing Python code as installable packages.
- Use Poetry to prepare an installable package.
- Explain the differences between runtime and development dependencies.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How do we prepare our code for sharing as a Python package?
- How do we release our project for other people to install and reuse?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Why Package our Software?

We have now got our software ready to release -
the last step is to package it up so that it can be distributed.

For very small pieces of software,
for example a single source file,
it may be appropriate to distribute to non-technical end-users as source code,
but in most cases we want to bundle our application or library into a package.
A package is typically a single file which contains within it our software
and some metadata which allows it to be installed and used more simply -
e.g. a list of dependencies.
By distributing our code as a package,
we reduce the complexity of fetching, installing and integrating it for the end-users.

In this session we will introduce
one widely used method for building an installable package from our code.
There are range of methods in common use,
so it is likely you will also encounter projects which take different approaches.

There is some confusing terminology in this episode around the use of the term "package".
This term is used to refer to both:

- A directory containing Python files / modules and an `__init__.py` - a "module package"
- A way of structuring / bundling a project for easier distribution and installation -
  a "distributable package"

## Choosing a build backend

Python packages use a modern build system. The build backend determines how your project will specify its configuration, including metadata (information about the project, for example, the name and tags that are displayed on PyPI) and input files.

You can choose from a number of backends; we will use Hatchling by default, but it will work identically with Setuptools, Flit, PDM, and others that support the [project] table for metadata.

The pyproject.toml tells build frontend tools like pip and build which backend to use for your project. Below are some examples for common build backends

```yaml
[build-system]
requires = ["hatchling >= 1.26"]
build-backend = "hatchling.build"
```
We will use **pyproject.toml** file to describe
the build system and requirements of the distributable package.
This file format was introduced to solve problems with bootstrapping packages
(the processing we do to prepare to process something)
using the older convention with **setup.py** files and to support a wider range of build tools.
It is described in
[PEP 518 (Specifying Minimum Build System Requirements for Python Projects)](https://www.python.org/dev/peps/pep-0518/).

Make sure you are in the root directory of your software project
and have activated your virtual environment,
then we are ready to begin.

## Configuring metadata

### pyproject.toml: build-system

Open `pyproject.toml` and enter the following content. Change the ``name``
to include your username; this ensures that you have a unique
package name that doesn't conflict with packages uploaded by other people
following this tutorial.

```yaml

    [project]
    name = "example_package_YOUR_USERNAME_HERE"
    version = "0.0.1"
    authors = [
      { name="Example Author", email="author@example.com" },
    ]
    description = "A small example package"
    readme = "README.md"
    requires-python = ">=3.9"
    classifiers = [
        "Programming Language :: Python :: 3",
        "Operating System :: OS Independent",
    ]
    license = "MIT"
    license-files = ["LICEN[CS]E*"]

    [project.urls]
    Homepage = "https://github.com/pypa/sampleproject"
    Issues = "https://github.com/pypa/sampleproject/issues"
```

- ``name`` is the *distribution name* of your package. This can be any name as
  long as it only contains letters, numbers, ``.``, ``_`` , and ``-``. It also
  must not already be taken on PyPI. **Be sure to update this with your
  username** for this tutorial, as this ensures you won't try to upload a
  package with the same name as one which already exists.
- ``version`` is the package version. (Some build backends allow it to be
  specified another way, such as from a file or Git tag.)
- ``authors`` is used to identify the author of the package; you specify a name
  and an email for each author. You can also list ``maintainers`` in the same
  format.
- ``description`` is a short, one-sentence summary of the package.
- ``readme`` is a path to a file containing a detailed description of the
  package. This is shown on the package detail page on PyPI.
  In this case, the description is loaded from :file:`README.md` (which is a
  common pattern). There also is a more advanced table form described in the
  :ref:`pyproject.toml guide <writing-pyproject-toml>`.
- ``requires-python`` gives the versions of Python supported by your
  project. An installer like :ref:`pip` will look back through older versions of
  packages until it finds one that has a matching Python version.
- ``classifiers`` gives the index and :ref:`pip` some additional metadata
  about your package. In this case, the package is only compatible with Python
  3 and is OS-independent. You should
  always include at least which version(s) of Python your package works on
  and which operating systems
  your package will work on. For a complete list of classifiers, see
  https://pypi.org/classifiers/.
- ``license`` is the :term:`SPDX license expression <License Expression>` of
  your :term:`Distribution Archive` files.
- ``license-files`` is the list of glob paths to the license files,
  relative to the directory where :file:`pyproject.toml` is located.
- ``urls`` lets you list any number of extra links to show on PyPI.
  Generally this could be to the source, documentation, issue trackers, etc.

See the [TODO] pyproject.toml guide for details
on these and other fields that can be defined in the ``[project]``
table. Other common fields are ``keywords`` to improve discoverability
and the ``dependencies`` that are required to install your package.

### Project Dependencies

Previously, we looked at using a `requirements.txt` file to define the dependencies of our software.
Here, Poetry takes inspiration from package managers in other languages,
particularly NPM (Node Package Manager),
often used for JavaScript development.

Tools like Poetry and NPM understand that there are two different types of dependency:
runtime dependencies and development dependencies.
Runtime dependencies are those dependencies that
need to be installed for our code to run, like NumPy.
Development dependencies are dependencies which
are an essential part of your development process for a project,
but are not required to run it.
Common examples of developments dependencies are linters and test frameworks,
like `pylint` or `pytest`.

When we add a dependency using Poetry,
Poetry will add it to the list of dependencies in the `pyproject.toml` file,
add a reference to it in a new `poetry.lock` file,
and automatically install the package into our virtual environment.
If we do not yet have a virtual environment activated,
Poetry will create it for us - using the name `.venv`,
so it appears hidden unless we do `ls -a`.
Because we have already activated a virtual environment, Poetry will use ours instead.
The `pyproject.toml` file has two separate lists,
allowing us to distinguish between runtime and development dependencies.

```bash
$ poetry add matplotlib numpy
$ poetry add --group dev pylint
$ poetry install
```

These two sets of dependencies will be used in different circumstances.
When we build our package and upload it to a package repository,
Poetry will only include references to our runtime dependencies.
This is because someone installing our software through a tool like `pip` is only using it,
but probably does not intend to contribute to the development of our software
and does not require development dependencies.

In contrast, if someone downloads our code from GitHub,
together with our `pyproject.toml`,
and installs the project that way,
they will get both our runtime and development dependencies.
If someone is downloading our source code,
that suggests that they intend to contribute to the development,
so they will need all of our development tools.

Have a look at the `pyproject.toml` file again to see what's changed.

### Packaging Our Code

The final preparation we need to do is to
make sure that our code is organised in the recommended structure.
This is the Python module structure -
a directory containing an `__init__.py` and our Python source code files.
Make sure that the name of this Python package
(`inflammation` - unless you have renamed it)
matches the name of your distributable package in `pyproject.toml`
unless you have chosen to explicitly list the module packages.

By convention distributable package names use hyphens,
whereas module package names use underscores.
While we could choose to use underscores in a distributable package name,
we cannot use hyphens in a module package name,
as Python will interpret them as a minus sign in our code when we try to import them.

Once we have got our `pyproject.toml` configuration done and our project is in the right structure,
we can go ahead and build a distributable version of our software:

```bash
$ poetry build
```

This should produce two files for us in the `dist` directory.
The one we care most about is the `.whl` or **wheel** file.
This is the file that `pip` uses to distribute and install Python packages,
so this is the file we would need to share with other people who want to install our software.

Now if we gave this wheel file to someone else,
they could install it using `pip` -
you do not need to run this command yourself,
you have already installed it using `poetry install` above.

```bash
$ python3 -m pip install dist/inflammation*.whl
```

The star in the line above is a **wildcard**,
that means Bash should use any filenames that match that pattern,
with any number of characters in place for the star.
We could also rely on Bash's autocomplete functionality and type `dist/inflammation`,
then hit the <kbd>Tab</kbd> key if we have only got one version built.

After we have been working on our code for a while and want to publish an update,
we just need to update the version number in the `pyproject.toml` file
(using [SemVer](https://semver.org/) perhaps),
then use Poetry to build and publish the new version.
If we do not increment the version number,
people might end up using this version,
even though they thought they were using the previous one.
Any re-publishing of the package, no matter how small the changes,
needs to come with a new version number.
The advantage of [SemVer](https://semver.org/) is that the change in the version number
indicates the degree of change in the code and thus the degree of risk of breakage when we update.

```bash
$ poetry build
```

In addition to the commands we have already seen,
Poetry contains a few more that can be useful for our development process.
For the full list see the [Poetry CLI documentation](https://python-poetry.org/docs/cli/).

The final step is to publish our package to a package repository.
A package repository could be either public or private -
while you may at times be working on public projects,
it is likely the majority of your work will be published internally
using a private repository such as JFrog Artifactory.
Every repository may be configured slightly differently,
so we will leave that to you to investigate.

## What if We Need More Control?

Sometimes we need more control over the process of
building our distributable package than Poetry allows.
There many ways to distribute Python code in packages,
with some degree of flux in terms of which methods are most popular.
For a more comprehensive overview of Python packaging you can see the
[Python docs on packaging](https://packaging.python.org/en/latest/),
which contains a helpful guide to the overall
[packaging process, or 'flow'](https://packaging.python.org/en/latest/flow/),
using the [Twine](https://pypi.org/project/twine/) tool to
upload created packages to PyPI for distribution as an alternative.

:::::::::::::::::::::::::::::::::::::::  challenge

## Optional Exercise: Enhancing our Package Metadata

The [Python Packaging User Guide](https://packaging.python.org/)
provides documentation on
[how to package a project](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
using a manual approach to building a `pyproject.toml` file,
and using Twine to upload the distribution packages to PyPI.

Referring to the
[section on metadata](https://packaging.python.org/en/latest/tutorials/packaging-projects/#configuring-metadata)
in the documentation,
enhance your `pyproject.toml` with some additional metadata fields
to improve the information your package.

::::::::::::::::::::::::::::::::::::::::::::::::::


:::::::::::::::::::::::::::::::::::::::: keypoints

- Poetry allows us to produce an installable package and upload it to a package repository.
- Making our software installable with Pip makes it easier for others to start using it.
- For complete control over building a package, we can use a `setup.py` file.

::::::::::::::::::::::::::::::::::::::::::::::::::
