**Context**

The container solution present Mion is an custom built, proof of concept stack inherited from a previous project which is totally unsuitable for use in the project for the following reasons:
- It was built and intended for use in highly constrained environments - different from the powerful hardware mion currently targets
- It deviates significantly from the container functionality and ecosystems that end users will expect (docker, k8s, etc.) and is unusable for anything but the most trivial container setup
- Is completely insecure - largely defeating the purpose of having containers in the first place
- It adds significant complexity to the system - far too much to justify, given the limited functionality
- It is currently unmaintained (no commits during the last 3 release cycles) and would be extremely difficult to maintain or extend, considering the way it was implemented and given the projects priorities and limited resources
- The custom built containers are a mess - containing a full root file systems (not lightweight containers) including GRUB and a kernel

**Potential Technical Solutions**

Yocto has a number of container solutions available through meta-virtualisation which are maintained upstream and might be used to replace the current solution. Each of these solutions has a different set of PROs and CONs, and might be used in different situations.

1. containerd - core service and software system used by docker and others to provide container functionality in modern linux systems but
- not clear if it supports container networking out of the box (forgot to test this)

PROs
- Can be used on its own to install and maintain containers, either through the provided command line utility or programmatically through the provided API - Well tested and well understood 
- Appears to compile and work out of the box

CONs
- More complex to use on its own (lacks the abstraction/functionality of something like docker)
- requires additional packages to be installed which increases build time and rootfs size (go gcc runc git etc.)

2. docker

3. kubernetes (k8s)

4. k3s

5. podman


**Next Steps**

asdf
