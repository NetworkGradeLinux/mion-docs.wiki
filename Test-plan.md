# mion QA and Test Plan 

Scripts, configuration files, and test results will be available in
[mion-testing](https://github.com/NetworkGradeLinux/mion-testing) (pull requests welcome!)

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
EXTRA_IMAGE_FEATURES += " ptest-pkgs"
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

FIXME how are these run???????

### Continuous Integration

TODO: Outline of our CI setup and links to GH CI information. Ideally tests can
be triggered here, however this is yet to be implemented. For now CI is
primarily to check that images build.

### Reporting and Logging Results

Test results should go into [mion-testing](https://github.com/NetworkGradeLinux/mion-testing).
See the README in `mion-testing` for more information. 

## Release Process Testing

**See [Release Process](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-process) for general release information.**

Once the feature freeze has taken place, builds will be
validated by a number of steps, repeating when necessary.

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

### Hardware and OS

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
- [ ] Check for failed systemd services using systemctl ```systemctl list-units --failed```
- [ ] If possible, power cycle the host machine

TODO: What additional checks are needed?

### ONLP

**ONLP Tests and Checks:**

- [ ] For ONLP based images check that the first boot sequences have occured by
      checking dmesg
- [ ] For ONLP based images run onlps and verify that the expected information is
      returned. This will be very dependent on machine and what is plugged into the
      machine.
- [ ] For ONLP based images run onlpdump and verify that the expected information is
      returned. This will be very dependent on machine and what is plugged into the
      machine.

### ONIE

- [ ] Test the ONIE installer using `onie-nos-install`
- TODO Add a test for ONIE tools when they have been fixed
  - TODO check that we can read the ONIE version info
  - TODO check that we can reboot into a given ONIE mode from within the OS


### Barefoot SDE
- TODO

### Stratum
- TODO

### Out of scope for release testing
- Secure boot is currently not currently tested
- Container guests are not currently tested

## Links and Resources
TODO: collect all the links from above and any addition resources