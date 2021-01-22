# Network Grade Linux Bug Triage Minutes 2020/21

See Template Below. Minutes are organized with most recent meeting on top.
(copy & paste, do not edit)

## Date

### Attending

### Minutes

### Project Manager

### Notes

### Blocked

### In Progress

### TODO

--------------------------------------------------------------------------------

## 2021-01-13

### Attending

John Toomey, Katrina Prosise, Niamh McNally

### Minutes

Katrina Prosise

### Project Manager

Niamh McNally

### Notes

See QA/CI notes below.

### Blocked

Two blocked issues related to documentation, waiting for review

### In Progress

* Docs versioning, needs to be figured out and solution found
* Bitbake server env variable--documentation, in progress--needs to be
  upstreamed to Yocto Project main, but won’t be able to be done for a bit, in
  part due to needing more resources.
* Planning for March release, priorities and action points related to the retro
  need to be addressed, automated QA/CI is a top priority that needs to be
  figured out. We need a set of test images, the infrastructure to support this
  needs to be put in place, **dependent largely on getting a QEMU image**.
  Github actions may or may not be the right thing to do: We may want a more
  secure CI build environment. We may want to focus on CI testing and CI
  deployment. *We do need a defined test **plan***, though p-test and oe-self
  tests on qemu will at least help a bit with this. Having a QA test engineer
  would be very helpful.
  
### TODO

N/A

--------------------------------------------------------------------------------

## 2020-12-09

### Attending

Eilís Ní Fhlannagáin, Niamh McNally, John, Toomey, Katrina Prosise

### Minutes

John Toomey

### Project Manager

Niamh McNally

### Notes

As there are no new bugs so we will be treating this meeting as a pre-release
meeting for the 0.9.1 release next week. Release is still targeting next tuesday
(15th of Dec) - this needs to be finalised today

* Beth proposed that we move this to next Thursday 17th - but we are going to
  go for the 16th.

### Blocked

* `meta-mion-bsp #6` WIP, awaiting feedback

### In Progress

* `meta-mion #6` - GD working on this but had to move to other work so this will
 need to be moved to the backlog and we will target it for the next release.
* `mion-docs #100` - waiting for feedback but should be done in the next few days
* `meta-mion #54` - bug is WIP and should be done by the end of the week
* `meta-mion-bsp #18` - WIP but something crashes on the console. Will continue
  working it and it if can't be fixed by friday we will merge the code and
  eradicate the bug.
* `mion #75` - blocked by below
* `meta-mion-bsp #9` - WIP with beth, should be done by end of week
* `mion #52` - done but needs to be merged
* `mion #22` - WIP, need to get an update on this tomorrow.

### TODO

* `mion-ci #14` - JT to run changes past Rory from a marketing point of view
* `mion-ci #13` - JT will do this friday or monday at the latest
* `mion-docs #136` - KP will have an update on this tomorrow.
* `meta-mion #31` - Beth will try to get this done over the weekend but might
 end up pushing this back to the backlog..

--------------------------------------------------------------------------------

## 2020-12-02

### Attending

Eilís Ní Fhlannagáin, Niamh McNally, Gawen Davey, Katrina Prosise,
John Toomey, ben van't ende

### Minutes

Eilís Ní Fhlannagáin

### Project Manager

Niamh McNally

### Notes

No new bugs, mainly working on 0.9.1 release planning

2020-12/0.9.1 Release date: 2020-12-15 is drop dead date. Eilís would
rather the 14th for LF pre-launch. If we need to push the pre-launch
to the 15th we can.

### Blocked

* meta-mender causes onie image not to boot: Blocked. Waiting for fix to
  Dunfell branch. John to email Drew to check.
* Trigger builds on commits to relevent repos: No codes been pushed,
  needs testing. Eilís is pushing code tonight to test.
* Add support for QEMU platform: Kat is working on this. Kat to meet
  with John and Eilís. Currently a bit blocked. Tied into porting
  guide/m-m-skeleton. update on Monday.
* TPM documentation: John. Done.

### In Progress

Add yocto BSP for Delta tn48m: John. Requested by DENT. Stretch goal.
Enable mion+onlpv1 for 100G Stordis switch: Eilís and John
Add Porting.md for mion-bsp: Eilís John and Kat are testing/finishing
tomorrow. Doc Change here for Kat!
Barefoot SDE: Gawen with help from Eilís. Help with Saab. Python is a
frankenstein 3.4.8 and 3.5.3. Not going brilliantly. Risk here of not
completing.
Write standard for BSP layer: Eilís. Just put in PR. John to review
mion: Explain Yocto Metaphors: Katrina. Expanded it out for mion cake.
Stretch goal.
proposed changes to getting started guide: katrina. almost done. few
steps for clarification

### TODO

Change the docssite homepage to serve as entry site to project: Ben
Mike and Kat. doc.mion.io. Not much there. Discuss what needs to be
there. Important for 0.9.1
Document how to use gittags for versioning: needs to be added to release docs
Add commit checklist to all open-source repos: Git setting for all repos.
NGL slack channel rules: Alex and Eilís requested. infection as
opposed to dictation. Can be done after release.
meta-mion-extras/meta-mion-dent: Eilís has this, but needs tn48m to test.
Remove kernel/grub from containers: Eilís has this
replace busybox/bash: Eilís has this
