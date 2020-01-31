# Hardware

Hardware used in the project is based around boards with the Allwinner A20 Dual-Core Cortex-A7 ARM CPU.

These boards have caveats related to support for their sound and NAND components, which is outlined further down the page.


## Haoyu Electronics "Marsboard"

Our variant of this board has an A20 CPU (an A10-based version also exists and, confusingly, other boards have been called Marsboard). It is also known as the "MOD Duo SOM kit".

### Features and Bringup:

On-board connectors include a USB-C type debug port which can be used for system I/O and monitoring/interacting with early stages of the boot process. A second USB-C port provides USB OTG. The debug port sends at 115200 baud; minicom should have 8N1 format and hardware control at "off".

### Other Information

Debian images are available for the Marsboard from http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/

There is a known-good Wheezy image suitable for SD card at http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/MarsBoard_A20_Debian_Wheezy_7.5_Lxde_Desktop_HDMI_720P_SDcard_4G_eMMC_V3.img.7z which:
- matches the layout described at http://linux-sunxi.org/Bootable_SD_card
- runs "Linux version 3.4.90" with live configuration at /proc/kconfig.gz
- mounts card's FAT partition at /media/MMCBOOT
- has some video initialisation (desktop works), some sound initialisation ("digital audio playback"/"control"/"timer" present, not working), some network initialisation (untested)


## ITEAD AW2041

This board has an A20 CPU, 4GB of NAND Flash, and 1GB RAM, and is seen in MOD Duo "Kickstarter Edition - Second Batch" units. The ITEAD Core EVB breakout board provides various connectors.

### Features and Bringup

The Core EVB board has some of its functionality available through 32-pin and 40-pin connector arrays, of which the larger is compatible with Raspberry Pi expansion devices. UART0 (for debug) is available through the "J4" connectors; USB OTG is provided via one of the USB-A tower connectors, and an A-male to A-male connector is required. The debug port sends at 115200 baud; minicom should have 8N1 format and hardware control at "off".

### Other information

- https://www.itead.cc/itead-core-evb.html
- https://www.itead.cc/wiki/Core_EVB (https://www.itead.cc/wiki/Core_EVB_V1.4 includes schematic)
- https://www.itead.cc/blog/an-introduction-to-core-evb
- http://linux-sunxi.org/Itead_Core_EVB suggests networking is less flaky with a UART0 connection present
- Downloads: https://www.itead.cc/wiki/Download (OS list: https://www.itead.cc/blog/operating-systems-support-a1020-core-list)

# Hardware Caveats: Sound

The A20 SoC performs sound processing in a single internal unit called "codec" in the datasheet, and having a platform-specific driver in the mainline kernel. Prior to kernel version 5, the mainline kernel's driver is quite limited. Marcus Cooper has been enhancing support for the alternative use case where the I2S GPIO pins are connected to an external DAC, and our [kernel build notes](/CodethinkLabs/audio/wiki/A20-Kernel) page has links to relevant repositories/commits.

# Hardware Caveats: NAND

The standard Marsboard and AW2041 units contain either an 8GiB (Micron MT29F64G08CBABAWP) or 4GiB (Micron MT29F32G08CBACAWP) NAND chip from which the BOOT ROM expects to read data in native MLC mode. If a U-Boot with limited NAND support is booted from NAND, the region it reads must be in MLC mode as well. To support devices of these sizes, [mtd-utils](git://git.infradead.org/mtd-utils.git) should be built appropriately (ie. with CFLAGS='-D_FILE_OFFSET_BITS=64'). Related resources for this:

- Why [MLC NAND is not officially supported](https://lore.kernel.org/patchwork/patch/920344/)
- An [explanation](http://events.static.linuxfound.org/sites/events/files/slides/ubi-mlc.pdf) of [the challenges](https://elinux.org/images/7/70/NAND_Subsystem.pdf)
- [Better support is coming?](https://www.youtube.com/watch?v=9j2pOIiJqYw)
- See also our [kernel build notes](/CodethinkLabs/audio/wiki/A20-Kernel) page for relevant kernel repositories.
