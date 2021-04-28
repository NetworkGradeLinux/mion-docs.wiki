# Mion update strategy

The purpose of this document is to outline the update strategy for systems running mion in order to
- ensure mion and upstream Yocto and OpenEmbedded security updates can be applied to system with in a timely manner (security)
- allow end users to deploy updated versions of they applications to the system (application updates)

## 1. Simple update strategy using ONIE
In the interest of keeping things as simple as possible at the moment the only currently supported update mechanism for mion is by building from the most recent sources and installing an updated image using ONIE.

Support for the Mender update mechanism has been removed as it was complex to maintain and was not being used.

The NGL project maintainers will updates all mion upstream repos (submodules) once per week, usually on a Monday, and verify that the images build correctly as expected in CI. Users can watch for the submodule update commit, build an updated image and deploy using ONIE. If this update frequency is too slow it is possible for the end users to update their own submodules and build from sources.

### ISSUES
- There is currently no mechanism for saving state or configs on the machine
- Upstream updates (and potentially security fixes) are delayed by up to a week
- Changing any part of the system requires a full reinstall using ONIE

## 2. System update using ONIE and IPK package feeds \*WIP\*
It is our intention to extend the scenario outlined above by enabling users to update parts of the system using a standard package manager (currently opkg/ipk) however this is [currently WIP](https://github.com/NetworkGradeLinux/mion/issues/117).

---

What needs to be done in the 2021.06 release cycle:

- should all systems have a package manager installed and should it be enabled / configured by default
  -  Yes - package manager installed by default
  - Build only packages that are part of the default images for the start - maybe add individual packages in the future (no world build to start)

- do we want to maintain a package repo or provide instructions for users to do this themselves
  - maintain a package repo ourselves -
  - need to look into mirroring

- are we ok with the binary distribution nature of packages
  - need to have mirror of dl dir - excluding IP restricted source 

- do we maintain the repos on our infrastructure or do we need mirrors - can we rope anyone into helping
  - yes - need more infrastructure
  - not yet on the mirrors
  - pkg.mion.io - src.mion.io - 

- do we have to have one repo per machine or could we get to one repo per arch
  - its complicated - we need to do some more testing

- what needs to be done with ci to get this working
  - what are the world build commands? dont care at the moment 
  - do we really want to provide world builds considering that we cannot validate the packages that are being built or distributed or do we want to limit the scope to updates of default packages + curated list of extra packages - answered above

- are there any genuine reasons not to use opkg/ipk - seriously needs to be a very good reason
  - it is more difficult to update using IPK because it doesnt figure out the deps but since we are on the dunfell stable branch for all submodules it is possible that updates to packages will actually be miniman - how do we measure update frequency of base packages?

- whatever solution we come up with - what is the overhead in maintaining it all, week to week, and do we have the resources to do it?
  - need to quantify this if possible