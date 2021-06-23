* The mion project follows a quarterly release cycle, with releases targeting December, March, June and September
* The development process consists of 10(ish) weeks of development work followed by a feature freeze after which only code that is fixing a specific issue or but will be merged
* Releases are named <yocto_branch>-\<year>.\<month>, for example `dunfell-2020.12`
* Release are code named alphabetically after the [islands of Ireland](https://en.wikipedia.org/wiki/List_of_islands_of_Ireland) - Achill, Blasket, ...
* Mion aims to keep a stable master branch (currently dunfell) in between releases - no branching strategy is used for features or releases
* **Strictly no releases on a Friday - EVER - no exceptions**

## Released and tagged repos:
- mion
- meta-mion
- meta-mion-backports
- meta-mion-bsp
- meta-mion-sde
- mion-ci
- mion-docs

# Release checklist - gating criteria
1. All submodules have been updated recently 
1. DISTRO_VERSION have been bumped in meta-mion (see note on release names below) 
1. [Latest CI](https://github.com/APS-Networks/mion-ci/actions) run successful on release commits - and smoke-tested on hardware
1. [Release teat plan](https://github.com/NetworkGradeLinux/mion-docs/wiki/Release-Test-plan) has been completed, results logged and discussed as necessary
1. All issues tagged for this release milestone have been closed or removed from the [mion project board](https://github.com/orgs/NetworkGradeLinux/projects/1)
1. All new bugs have been triaged (important unresolved bugs must be tracked in the Errata of the release): [mion project board](https://github.com/orgs/NetworkGradeLinux/projects/1) and [issues not in the project board](https://github.com/search?q=no%3Aproject+type%3Aissue+state%3Aopen+repo%3ANetworkGradeLinux%2Fmion+repo%3ANetworkGradeLinux%2Fmeta-mion+repo%3ANetworkGradeLinux%2Fmeta-mion-bsp+repo%3ANetworkGradeLinux%2Fmeta-mion-sde+repo%3ANetworkGradeLinux%2Fmion-docs+repo%3ANetworkGradeLinux%2Fmion-ci+repo%3ANetworkGradeLinux%2Fmeta-mion-backports&type=issues) (NOTE: make sure to update query to include any new repos)
1. No [outstanding merge requests](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+user%3ANetworkGradeLinux) (release repos and docs, CI, etc.)
1. Documentation has been updated and copyright/licenses checked
1. Release notes have been created and reviewed (see format below)

***

## Smoke test - build and flash an image to supported hardware
- Clean check out chosen release commits on release branch branch (dunfell) build against those commits 
- Install the image onto a switch
- Test that the switch boot up and and the system appears to be working correctly
- **TODO: define pre-release smoke tests / checks**

## Creating the release
- Create and push an annotated tag containing the release notes to the repos listed above
- Create a "Release" on the top level mion repo, using the new tag and paste in the same release notes 
  - It might be necessary to slightly change the formatting of the release notes here as they will be rendered as Markdown, e.g. bullet lists
- Release notes added to the wiki under the `Releases` section - this should include a list of the changes per repo since the last release which can be generated using the script in the [mion-ci repo](https://github.com/NetworkGradeLinux/mion-ci)
- Release announcement by email to interested parties and notification in Slack

## Post-release
- Go through all of the main repos and delete the merged branches, ask all devs to clean up stale branches.

---

#### Format for annotated tags and GitHub release text
1. *Main features and improvements*
1. *Notable bug fixes*
1. *Errata of known issues*
1. (if required) *Breaking changes and update instructions*
- Fixes, issues and anywhere else where possible, should point to an issue in the GitHub project board, e.g. (meta-mion#123)