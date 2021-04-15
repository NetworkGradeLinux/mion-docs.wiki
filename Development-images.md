### Background

The default mion images (any image based on `mion-inage-core.inc`) contain very little in the way of development tooling (compilers/debuggers/version control/etc.) as they are not needed by the majority of users, most of the time. This functionality is, however, provided by a packagegroup called `packagegroup-dev-mion.bb` which can be included in the any image and will result in the installation of a large number of usefull development tools.

### Enabling the dev image

packagegroup-dev-mion can be added to the IMAGE_INSTALL in a specific image, such as those in `meta-mion/recipes-core/images/mion-image-*` or directly to the local.conf which will result in the dev packages being installed in all images

`IMAGE_INSTALL += " packagroup-dev-mion"`

### Notes
- Adding packagegrou-dev-mion to a mion image adds a large number of packages to the resulting build so it may significantly increase both the compilation time and resulting image size. 
- As the image is a lot bigger the ONIE install can take a long time to complete as it extracts the image to disk - this can appear to be hung as the operation may take a long time to complete, depending on the hardware.
- This packagegroup enables `debug-tweaks` by default which sets a blank `root` password so this images should not be used in production

