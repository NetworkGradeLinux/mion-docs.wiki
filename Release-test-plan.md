# Release Testing Plan

*NOTE: This document it is not static and is likely to change and evolve over time.*

> See
[Release Process](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-process)
for general release information.

## Scope of testing

This test plan outlines the (mostly) manual testing that is done prior
to releases. For CI/automated testing, see
[automated testing](Automated-testing.md).

### Reference switches

The mion project currently has three switches it is using as hardware references.
Board Support Packs (BSPs) are provided for a
[number of other switches](mion-supported-switches.md) but the reference
switches are the main hardware platforms used by for development, testing and
validation.

TODO: Should we list the reference switches?

### Expected outcome of testing

TODO: I think we could expand a bit here, but will need to brainstorm specifics.
As we work through the test process outlined below, new or unexpected issues are
logged to GitHub. As such:

- Log issues directly to the associated GitHub repo and add them to the "TODO"
column of the
[mion project board](https://github.com/orgs/NetworkGradeLinux/projects/1) --
failure to do so will mean that it might be missed!

- If you're not clear where the issue belongs, use the
[bug/feature template](https://github.com/NetworkGradeLinux/mion/issues/new/choose)
and it will triaged by the team.

### Out of scope

- Secure boot
- Container runtime and guests

## 1. Build process and OS

Test that the system builds when starting from an empty directory and the
any instructions in the docs are correct.

### A. Build and install

- [ ] Walk through the
  [Getting Started Guide](https://docs.mion.io/latest/getting-started/) and 
  verify that an ONIE image is created

#### ONIE

- [ ] Boot the test system (reference switch) into ONIE and install the
image using `onie-nos-install <image_url>`
- TODO Add a test for ONIE tools when they have been fixed
- TODO check that we can read the ONIE version info

### B. Boot smoke/ptest image

- TODO

### C. Mion OS

TODO: Some of these can be done with the Automated Runtime Testing, and as such
should likely be moved.

- [ ] System boots with no error messages in the log (dmesg)
- [ ] Check for failed systemd services using systemctl `systemctl list-units --failed`
- [ ] Power cycle the switch and confirm that there are no unexpected errors
- [ ] TODO: What additional checks are needed?

## 2. ptest

- [ ] Check basic utilities *if* automated runtime testing is not
      available. See list of utilities **TODO: list any runtime test config**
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

### 1. ONLP

- [ ] Check for ONLP errors in the boot sequence with `dmesg`
- [ ] Run `onlps` and/or `onlpdump` and verify that the output is correct (per machine)

### 2. TODO

## 4. Application / SDE testing

TODO testing intended to check that an SDE and the applications which rely on it
are functioning correctly

### 1. Barefoot SDE

TODO

### 2. ONL

TODO

### 3. DENT

TODO

### 4. Stratum

TODO
