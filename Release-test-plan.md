# Release Testing Plan

*NOTE: This document it is not static and is likely to change and evolve over time.*

> See
[Release Process](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-process)
for general release information.

## Scope of testing

This test plan outlines the (mostly) manual testing that is done prior to releases. Future release should take the work collected here and automate it. For CI/automated testing, see
[automated testing](Automated-testing.md).

The following systems are for now, out of scope for this testing:
- Secure boot
- Container runtime and guests

### Reference switches

Board Support Packages (BSPs) are provided for a number of other switches outlined in the
[mion supported switches](mion-supported-switches.md). Several of the switches on the page
are marked as reference switches, meaning that they are the main hardware platforms used 
for development, testing and validation by the project.

### Expected outcome of testing

Release testing is intended to find any new bugs or regressions which might not have
otherwise been noticed during the development cycle so they can be fixed. 

The current expectation is that these tests will be run manually with future releases moving what can be automated into the automated QA testing. The resulting bugs/regressions will need to be either fixed (if relatively trivial) or logged and triaged for future releases, if necessary. 

Before logging any bugs/regressions, make sure that there a issue doesn't already exist in any
of the GitHub repos. FIXME add a link to the query here

- If it is clear where in the code the issue is, log it directly to the correct GitHub repo and
add the issue to the "TODO" column of the
[mion project board](https://github.com/orgs/NetworkGradeLinux/projects/1)

- If you're not clear where the issue belongs, use the
[bug/feature template](https://github.com/NetworkGradeLinux/mion/issues/new/choose)
and it will triaged by the team

All new issues will have to be triaged prior to the release process and either closed, fixed or 
added to the errata, as required. 

---

## 1. Build process and OS

Test that the system builds when starting from an empty directory and the
any instructions in the docs are correct.

### A. Build and install

These tests are intended to check that the main documentation is correct and 
can be used to create a valid image which can be flashed to a switch and will
boot up.

#### Getting Started Guide

- [ ] Walk through the steps outlined in the
  [Getting Started Guide](https://docs.mion.io/latest/getting-started/) and 
  verify that an ONIE image is created

#### Installation with ONIE

Using one of the reference switches:

- [ ] Boot the test system (reference switch) into ONIE* and install the
image using `onie-nos-install <image_url>`
- [ ] Verify that the install completes sucessfully and reboots
- [ ] Verify that the GRUB/u-boot menu entry is correct and boots

\* NOTE: It is expected that the ONIE version installed is relatively recent

- TODO Add a test for ONIE tools when they have been fixed
- TODO check that we can read the ONIE version info

### B. Mion OS

These tests are intended to check that the system boots correctly and that the
OS itself is working correctly with no new or unexpected issues:

- [ ] System boots with no error messages in the log (dmesg)
- [ ] Check for failed systemd services using systemctl `systemctl list-units --failed`
- [ ] Power cycle the switch and confirm that there are no unexpected errors
- [ ] TODO: What additional checks are needed?

TODO: Some of these can be done with the Automated Runtime Testing, and as such
should likely be moved.

## 2. ptest

FIXME - this all needs to be cleaned up
- what is the point of these tests - what are they trying to achieve
- where to get these images
- how to flash them
- how to run the tests
- what is the expected outcome

> A portion of the above FIXME is answered already, but was moved to [Automated-testing](https://github.com/NetworkGradeLinux/mion-docs/wiki/Automated-testing). Background info should perhaps be kept there, with this page being limited to checklist points
 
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

Some machines only support certain image types, some multiple. For example, the Delta TN48m only supports the DENT images, while the Storidis switches support ONLP and Stratum.


|Machine              |Access     |ONLP  | DENT  | Stratum  | Barefoot SDE  |
|---|---|---|---|---|---|
|accton-asgvolt64     |No         |Yes   |No     |No        |No             |
|accton-wedge100bf-32x|No         |Yes   |No     |No        |No             |
|accton-wedge100bf-65x|No         |Yes   |No     |No        |No             |
|qemu-x86_64          |Yes        |Yes   |No     |No        |No             |
|delta-tn48m          |Yes (Eilís)|No    |Yes    |No        |No             |
|stordis-bf2556x-1t   |Yes (John) |Yes   |No     |Yes       |Yes            |
|stordis-bf6064x-t    |Yes (Gawen)|Yes   |No     |Yes       |Yes            |

These images can be gotten from the CI server for testing

### 1. ONLP

- [ ] Check for ONLP errors in the boot sequence with `dmesg`
- [ ] Run `onlps` and/or `onlpdump` and verify that the output is correct (per machine)
- [ ] Run `onlps chassis onie show`
- [ ] Run `onlps chassis asset show`
- [ ] Run `onlps chassis env`
- [ ] Run `onlps sfp inventory`
- [ ] Run `onlps sfp bitmaps`
- [ ] Run `onlps sfp dev read <port> <devaddr> <addr> <len>` eg onlps sfp dev read 49 0x50 0 256
- [ ] Run `onlps platform manager run 30`
- [ ] Run `onlps fan percentage get 1; sleep 5; onlps fan percentage set 1 100` You will want to reset the fan speed with the got percentage in the first part of the command
- [ ] Run `onlps oid to json psu-1 debug-all`
- [ ] Run `onlps chassis debug show`

### 2. DENT

DENT testing should be fairly similar to ONLP testing.

### 3. Stratum

TODO

## 3. ASIC testing

This section is about exercising and testing the various ASIC SDEs

### 1. Tofino based systems.

TODO
