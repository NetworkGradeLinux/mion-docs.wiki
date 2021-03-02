# mion QA and Test Plan 

**THIS DOCUMENT IS IN THE PROCESS OF BEING EDITED. PLEASE REFRAIN FROM CHANGING**
Welcome to the mion Testing and Quality Assurance wiki!

* Shortcut to checklists to assist in preparing for [release candidates](#release-candidate-testing)

TODO: add summary of overall test plan

Scripts and configuration files related to testing will be available in
[mion-testing](https://github.com/NetworkGradeLinux/mion-testing). Wrote
something to assist with testing that may help other mion developers? Open a
pull request there!

> Some elements, such as scripts or linked content, may still need
  implementation. Such cases will be followed with **-NI** for
  **Needs Implementation**. This document should also be checked regularly for
  the most up to date information.


Testing can be divided by:

* [tests provided by the software that is included in mion](#package-tests)
* [checks on the core functionality; seeing if things are behaving properly](#automated-runtime-tests)
* [boot and hardware recognition; is the bootloader and kernel functioning?](#automated-runtime-tests)
* [documentation/end user support; is information correct and understandable?](#documentation-and-qa-testing)
* [holistic tests](#release-candidate-testing)

## Tools, Concepts, and Procedures

TODO: Add table/matrix to compare the different testing methods

### Package Tests

Package Tests, or [ptests](https://wiki.yoctoproject.org/wiki/Ptest), run
test suites that are included in a packages source, and outputs the results
as `<PASS/FAIL/SKIP>: <testname>` Many recipes
[already have ptests enabled](http://layers.openembedded.org/layerindex/branch/master/recipes/?q=inherits%3Aptest).

For those that do not, they can be written and included in a recipe. To make
things easy, there's ptest-runner, which runs all the ptests on the target.

To enable them, add the following to `local.conf`:

```shell
EXTRA_IMAGE_FEATURES += "ptest-pkgs"
IMAGE_INSTALL_append = "ptest-runner"
```

Log into the target and run `ptest-runner`. Individual ptests can be found in
`/usr/lib/<package>/ptest`. Note that ptest-runner does not save the results.
To do so, direct output into a file. For release candidate testing, run
the `release_candidate_ptest.sh` (**NI**) to save and upload the results.

Ptests can be added as detailed in the Yocto
Project wiki on [ptests](https://wiki.yoctoproject.org/wiki/Ptest). This should
be done whenever possible for packages that add important functionality; i.e.
`onlpdump` provided by `onlpv1`.

Ptests should be ran on all targets, and at a minimum during release candidate
testing.

### Automated Runtime Tests

Automated Runtime Testing is part of OpenEmbedded and provides a set of 
tests which check and log various runtime functionality of basic utilities such
as ping, ssh, and dmesg. This can be run on a qemu image or on hardware, however
it is generally sufficient to do so for qemu. Running these tests on hardware
requires a number of additional steps and resources, see
<https://www.yoctoproject.org/docs/current/dev-manual/dev-manual.html#performing-automated-runtime-testing>.

It is also possible to create an additional test which uses the python unittest
framework. 

### Continuous Integration

TODO: Outline of our CI setup and links to GH CI information

### Reporting and Logging Results

TODO: this may just belong in the CI section and under the various test types
above

### Testing and QA for Documentation

Documentation covers:

1. mion-docs
2. mion dev wiki
3. Repo based documentation

All documentation must be checked that it follows the [style guide](). Markdown
files should be checked with
[markdownlint](https://github.com/markdownlint/markdownlint), with exceptions
made for line length. It is also recommended that documentation is
checked for grammar and syntax. For vim, plugins such as
[ale](https://github.com/dense-analysis/ale#installation) can assist with this,
the documentation maintainer can also assist with proofreading documents if you
are unsure.

It is also advisable --and for mion-docs and any documentation with an image 
a requirement, that markdown is rendered
locally before being published. [Grip](https://pypi.org/project/grip/)
is a useful tool you can use for this, and follows github flavored markdown.

All links must be checked to ensure they are working and pointing to the correct
target.


Any documentation that provides instructions needs to be stepped through to
check for accuracy, and to assure that any edge case is covered. Whenever
possible, this should be done by someone other than the author. Feel free to ask
the community, such as the general Slack channel, for volunteers.

See the following subsections for QA specific to documentation type.
[Release Canidate Testing]() also has additional steps that must be followed.

#### mion-docs

`mion-docs` has two paths in which documentation can be published. When opening
a pull request to the dunfell branch, the general steps covered above are
sufficient. Publishing directly to the gh-pages branch is primarily done by the
documentation maintainer. Instructions for publishing to the gh-pages can be
found in `mion-docs/CONTRIBUTING.md`; the QA steps are running a local instance
of the `mkdocs` to ensure proper rendering, and running the accessibility
checkers found in the style guide. As this branch is what gets published to
<docs.mion.io>, the utmost care is required.

#### mion wiki

The wiki is aimed at providing documentation for development rather than users.
Edits to the wiki are more lax than the published documentation, but the style
guide should still be followed. It's also highly recommended that new pages to
the wiki are reviewed by another contributor.

#### Repo Documentation

Repo documentation covers README files and any other documentation which can be
found in one of the mion repos. It's important to check if any changes to a
recipe/code that changes an interaction (such as parameters to the build
script or new functionality) should be documented.

## Daily/Nightly

## Release Candidate Testing

TODO: This must be done ASAP

### Hardware
### Operating System
### ONIE
### ONL
### Documentation
### Checklists

**mion-docs**
- [ ]

## Links and Resources
TODO: collect all the links from above and any addition resources

