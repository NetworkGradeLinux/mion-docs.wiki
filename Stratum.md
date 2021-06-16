The [Stratum](https://opennetworking.org/stratum/) project provides an open-source SDN stack

Stratum code is available on the [Stratum GitHub](https://opennetworking.org/stratum/)

Recipes for stratum in mion are available in the [meta-mion-stratum](https://github.com/NetworkGradeLinux/meta-mion-stratum) layer
Note that the stratum recipe simply downloads the .deb archive provided by the Stratum project and extracts the contents (binaries, libraries and scripts) to the correct location on the mion filesystem - NGL is not responsible for these files blah blah...

### Installing stratum

1. Stratum currently depends on the Barefoot SDE - FIXME where is this documented?
1. Clone the `meta-mion-stratum` layer to your mion directory
`git clone git@github.com:NetworkGradeLinux/meta-mion-stratum.git`
1. Add the `meta-mion-stratum` layer to `build/conf/bblayers.conf`
1. Add the following to the bottom of build/conf/local.conf `IMAGE_INSTALL += " stratum"`
1. Build and install an image as normal

**NOTE: The stratum recipe depends on the Barefoot SDE (FIXME LINK)**

### Starting Stratum
- Stratum documentation is provided [here](https://github.com/stratum/stratum/blob/main/README.md)

Stratum provides a startup script which can be found in /usr/bin/start-stratum.sh and is available [here](https://github.com/stratum/stratum/blob/main/stratum/hal/bin/barefoot/deb/start-stratum.sh) to view