# *\*WIP\** Mion update strategy *\*WIP\**

The purpose of this document is to outline the update strategy for systems running mion in order to
- ensure mion and upstream Yocto and OpenEmbedded security updates can be applied to system with in a timely manner (security)
- allow end users to deploy updated versions of they applications to the system (application updates)

## 1. Simple update strategy using ONIE
- NGL project updates all upstream repos (submodules) at a predefined interval, validates a build and smoke tests an image
  - suggest that maybe once a month might be a good start as there is an overhead associated with this
- End users can watch for the submodule update commit, build an updated image and deploy using ONIE
- OPTIONALLY - If the frequency of these updates are too slow we can provide instructions on how to do the submodule updates to the end user

#### ISSUES
- How to handle configs and user files which will get blown away with each update
- Upstream updates (and potentially security fixes) are delayed by up to a month
- Changing any part of the system requires a full reinstall using ONIE

#### TODO 
- Pick an update frequency 
- Put a schedule in place for updating the submodules and testing on a system before pushing the change

## 2. System update using ONIE and IPK package feeds
- Initial install done by building and installing using ONIE
- System is configured to use package updates - potentially disabled by default
- Updated packages are provided at a known location - packages.networkgradelinux.or maybe?
- End user can use the provided package feed, rsync it locally or build it locally
- Package feed is built and deployed regularly (automatically?) - maybe weekly?

#### ISSUES
- There is considerable overhead in managing this
- IPKs do not manage dependencies - each package that has been updated has to be done manually
- Building packages per system will not scale - packages must be shared per architecture

#### TODO
- Define what gets built (world?) and where it gets deployed