The [Stratum](https://opennetworking.org/stratum/) project provides an open-source SDN stack

Stratum code is available on the [Stratum GitHub](https://opennetworking.org/stratum/)

Recipes for stratum in mion are available in the [meta-mion](https://github.com/NetworkGradeLinux/meta-mion) layer.
Note that the stratum recipe simply downloads the .deb archive provided by the Stratum project and extracts the contents (binaries, libraries and scripts) to the correct location on the mion filesystem.

### Build and Install Stratum

1. Stratum currently depends on the Barefoot SDE -- [Installing Barefoot SDE](Barefoot-SDE)
1. Add the following to the bottom of build/conf/local.conf `IMAGE_INSTALL += " stratum"`
1. Build and install an image as normal

### Starting Stratum

See [Stratum documentation](https://github.com/stratum/stratum/blob/main/README.md)

Stratum provides a startup script which can be found in /usr/bin/start-stratum.sh and can be viewed on [GitHub](https://github.com/stratum/stratum/blob/main/stratum/hal/bin/barefoot/deb/start-stratum.sh) to view