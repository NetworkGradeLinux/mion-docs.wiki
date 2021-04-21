# Release Test Plan

*NOTE: This document it is not static and is likely to change and evolve over time.*

**See [Release Process](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-process) for general release information.**

## Scope of testing
This test plan is currently intended to outline (mostly manual) testing prior to releases

### Reference switches
The mion project currently has three switches it is using as a hardware reference. Board Support Packs (BSPs)
are provided for a number of other switches but the reference switches are the main hardware platforms used
by the project for developmend, testing and validation.

### Expected outcome of testing
It is expected that, as we work through the test process outlined below, new or unexpected issues are logged to GitHub
- Issues should be logged directly to the assiciated GitHub repo and added to the TODO column of the [mion project board](https://github.com/orgs/NetworkGradeLinux/projects/1) - failure to do so will mean thta the issue might be missed!
- If it not clear where the issue belongs, it can be logged through the [bug/feature template](https://github.com/NetworkGradeLinux/mion/issues/new/choose) and will be triaged by the team

### Out of scope
- Secure boot
- Container rumtime and guests


## 1. Build process and OS
Test that the system builds when starting from an empty directory and the instructions in the docs are correct

#### A. Build and install
- [ ] Walk through the [Getting Started Guide](https://docs.mion.io/latest/getting-started/) and verify that an ONIE image is created

##### ONIE
- [ ] Boot the test system (reference switch) into ONIE and install the image using `onie-nos-install <image_url>`
- TODO Add a test for ONIE tools when they have been fixed
- TODO check that we can read the ONIE version info

#### B. Boot smoke/ptest image
- TODO

#### C. Mion OS
- [ ] System boots with no error messages in the log (dmesg)
- [ ] Check for failed systemd services using systemctl `systemctl list-units --failed`
- [ ] Power cycle the switch and confirm that there are no unexpected errors
- [ ] TODO: What additional checks are needed?

## 2. ptest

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

## 3. BSP / hardware / platform specific support

#### 1. ONLP
- [ ] Check for ONLP errors in the boot sequence with `dmesg`
- [ ] Run `onlps` and/or `onlpdump` and verify that the output is correct (per machine)

#### 2. TODO


## 4. Application / SDE testing
TODO testing intended to check that an SDE and the applications which rely on it are functioning correctly

#### 1. Barefoot SDE
TODO

#### 2. ONL
TODO

#### 3. DENT
TODO

#### 4. Stratum
TODO