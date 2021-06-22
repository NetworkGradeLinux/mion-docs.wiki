### Dent Status within mion.

Currently, Dent support is provided for the Delta TN48m *only*.

## Known Issues

- Onie Installer is broken for DENT. The immediate work around here is to take the fitImage, put it onto /dev/sda1 of the TN48m and point u-boot at it. eg: scsi scan; ext4load scsi 0:1 $loadaddr fitImage.fit;run set_bootargs; bootm $loadaddr. Fixing the installer is a task for 2021.09
- baseboard systemd fails. We're not even sure this is needed in Dent.

## Building Dent

The main image you will want to build for Dent is host-onie:mion-onie-image-dent-initramfs.


