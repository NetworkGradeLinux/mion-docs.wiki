# mion QA and Test Plan 

**Please communicate with team when you are editing this file**

Welcome to the mion Testing and Quality Assurance wiki!

* Shortcut to checklists to assist in preparing for [release process](#release-candidate-testing)

TODO: add summary of overall test plan

Scripts, configuration files, and test results will be available in
[mion-testing](https://github.com/NetworkGradeLinux/mion-testing). Did you Write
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
* [documentation/end user support; is information correct and understandable?](#testing-and-qa-for-documentation)
* [holistic tests](#release-candidate-testing)

## Tools, Concepts, and Procedures

TODO: Add table/matrix to compare the different testing methods and what they
provide

### Package Tests

Package Tests, or [ptests](https://wiki.yoctoproject.org/wiki/Ptest), run
test suites that are included in a packages source, and outputs the results
as `<PASS/FAIL/SKIP>: <testname>` Many recipes
[already have ptests enabled](http://layers.openembedded.org/layerindex/branch/master/recipes/?q=inherits%3Aptest).

For those that do not, they can be written and included in a recipe. This is
detailed in the Yocto Project wiki on
[ptests](https://wiki.yoctoproject.org/wiki/Ptest). This should
be done whenever possible for packages that add important functionality; i.e.
`onlpdump` provided by `onlpv1`.

 To make things easy, there's ptest-runner, which runs all the ptests on the
 target. To enable them, add the following to `local.conf`:

```shell
EXTRA_IMAGE_FEATURES += "ptest-pkgs"
IMAGE_INSTALL_append = "ptest-runner"
```

Log into the target and run `ptest-runner`. Individual ptests can be found in
`/usr/lib/<package>/ptest`. Note that ptest-runner does not save the results.
To do so, direct output into a file. For release candidate testing, run
the `release_candidate_ptest.sh` (**NI**) to save and upload the results, or
commit manually to mion-testing. Run Ptests on all targets.

### Automated Runtime Tests

Automated Runtime Testing is part of OpenEmbedded and provides a set of 
tests which check and log various runtime functionality of basic utilities such
as ping, ssh, and dmesg. This can be run on a qemu image or on hardware, however
it is generally sufficient to do so for qemu. Running these tests on hardware
requires a number of additional steps and resources, see
<https://www.yoctoproject.org/docs/current/dev-manual/dev-manual.html#performing-automated-runtime-testing>.

It is also possible, using the python unittest framework, to create 
additional tests.

### Continuous Integration

TODO: Outline of our CI setup and links to GH CI information. Ideally tests can
be triggered here, however this is yet to be implemented. For now CI is
primarily to check that images build.

### Reporting and Logging Results

Test results should go into [mion-testing](https://github.com/NetworkGradeLinux/mion-testing).
See the README in `mion-testing` for more information. 

### Testing and QA for Documentation

Documentation covers:

1. mion-docs
2. mion dev wiki
3. Repo based documentation.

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
is a useful tool you can use for this, and follows GitHub flavored markdown.

All links must be checked to ensure they are working and pointing to the correct
target.


Any documentation that provides instructions needs to be stepped through to
check for accuracy, and to assure that any edge case is covered. Whenever
possible, this should be done by someone other than the author. Feel free to ask
the community, such as the general Slack channel, for volunteers.

The following subsections have QA steps that is specific to documentation type.
[Release Canidate Testing](#release-canidate-testing) also has additional steps
that must be followed.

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


## Release Candidate Testing

**See [Release Process](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-process)for general release information.**

In the future, it is likely that much of the testing will be managed by a
dedicated QA team. Currently, the responsibility falls to the maintainers of
each repository. However, responsibilities and roles may change according
to the project maintainer and project lead.

Once the feature freeze has taken place, the release candidate(RC) will be
validated by a number of steps, repeating when necessary. From
building through to installing and running the image, try to follow
documentation: [README.md](https://github.com/NetworkGradeLinux/mion/blob/dunfell/README.md)
for building, then [Installing mion](https://docs.mion.io/latest/installing_mion/)
from the documentation website. That way, documentation can be reviewed at the
same time.

> Maintainers of the engineering repos are generally responsible for any repo
  documentation, and the documentation maintainers are responsible for
  <https://docs.mion.io>. Documentation maintainers are to assist the
  engineering team with any documentation when requested, if at all possible.

- [ ] QA team or maintainer(s) of the QEMU bsp layer are to run and log the
      automated runtime tests for QEMU, summarizing and reporting any failed
      tests to the other engineers and the Project Manager.
- [ ] For each [machine](https://github.com/NetworkGradeLinux/mion-docs/wiki/Mion-supported-switches)
      in [meta-mion-bsp](https://github.com/NetworkGradeLinux/meta-mion-bsp),
      build from a clean checkout for the applicable
      [build configurations](https://docs.mion.io/latest/imagetypes/).

TODO: create table of machines and supported image types

> For qemux86-64 machine, only the following is to be built: 
`-v qemu -m qemux86-64 -h host-onie:mion-image-onlpv1`

If the build is successful, continue to the next phase. If it is not, notify
project lead or project manager, address and patch the issue, report that it has
been fixed, and continue. If working with a team, be sure to communicate any
issues and changes to them.

### Hardware and OS

In general, the QA test plans for each platform will cover the following sections.
Specific hardware will have hardware specific test plans. Please see the FIXME hardware 
matrix for links to those specific test plans.

If you do not have access to physical hardware, please contact project maintainers
to discuss lab access and protocol.

**Hardware and Operating System Tests and Checks:**

- [ ] Check that any required Kernel modules are installed and loaded
- [ ] Check basic utilities *if* automated runtime testing is not
      available. See list of utilities **NI of list and runtime test config**
- [ ] Build image with [ptest](#package-tests) support with ptest-runner installed.
- [ ] Follow [instructions](https://docs.mion.io/latest/installing_mion/) on how
      to install image. Bare metal installs will require assistance from the
      switch lab or support for a remote USB device.
- [ ] Run ptest-runner, directing the output to `<VENDOR><MACHINE>.log` and
      commit the file to
      [mion-testing](https://github.com/NetworkGradeLinux/mion-testing), saving
      to `<RELASE NAME>_ptests/`. If older log exists, replace. Review file for
      any failed tests. If time permits, add `SUMMARY:` at top of log with a
      list of failed tests.

### Host

Along with the general checks listed above,

- [ ] System boots with no error messages in the log (dmesg)
- [ ] If possible, power cycle the host machine

TODO: What additional checks are needed?

### Guest
- Container guests are not tested as part of the release process

### ONL and ONIE

**ONL and ONIE Tests and Checks:**

- [ ] For ONLP based images check that the first boot sequences have occured by
      checking dmesg
- [ ] For ONLP based images run onlps and verify that the expected information is
      returned. This will be very dependent on machine and what is plugged into the
      machine.
- [ ] For ONLP based images run onlpdump and verify that the expected information is
      returned. This will be very dependent on machine and what is plugged into the
      machine.
- FIXME Add a test for onie tools when they are fixed

### P4
- FIXME

### Stratum
- FIXME run startum startup script and check the output

### Secure Boot
- Secure boot is currently not tested as part of the release process

### Documentation

**Documentation Tests and Checks:**
- [ ] Check wiki for info that is appropriate to be carried over to `mion-docs` 
- [ ] New features or changes are documented, changelog checked
- [ ] Style-guide: Inclusive and supportive language, "mion" always lower case,
      other company and project names capitalized correctly.
- [ ] Links work correctly and point to appropriate target, and no "click here"
- [ ] Markdown renders correctly in a browser
- [ ] Docs for <docs.mion.io> render correctly with mkdocs and material theme
- [ ] Markdown files checked with markdownlint
- [ ] Accessibility checks used for <docs.mion.io>
- [ ] Step through any instructions
- [ ] Spelling and Grammar checked (It does not need to be perfect however)
- [ ] Concise, but not vague or ambiguous
- [ ] Doc site versioning is updated and waiting commit
- [ ] Copyrights and Licenses are present and correct

## Links and Resources

TODO: collect all the links from above and any addition resources

