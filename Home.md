# Home

## MODdevices and the MOD Duo

### MOD History

- Founded 2010; debuted at LAC 2013; crowdfunded 2014; delivered 2016; consolidated 2017; funded 2018
- LAC Talk: https://media.ccc.de/v/lac2018-102-mod_building_a_sustainable_linux_audio_based_business

### MOD Duo/MOD Duo X

- User guide: https://wiki.moddevices.com/wiki/MOD_Duo_User_Guide
- MOD Duo X device announcement: https://www.moddevices.com/blog/mod-duo-x-update
- runs custom linux distribution based on kernel 3.4 with real time patches
- wiki: https://wiki.moddevices.com/wiki/Main_Page
- forums: https://forum.moddevices.com
- repositories: https://github.com/moddevices


## Hardware

### MOD Duo SOM Kit

This board is a Marsboard from Haoyu Electronics.

Board Bringup:

- connectors include debug port for monitoring early boot (recommended!)
- debug port sends at 115200 baud; minicom should have 8N1 format and hardware control at "off"
- can boot from SD card formatted as per http://linux-sunxi.org/Bootable_SD_card

Debian desktop images - haoyuelectronics.com:

- available from http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/
- includes a suitably-primed SD Card image at http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/MarsBoard_A20_Debian_Wheezy_7.5_Lxde_Desktop_HDMI_720P_SDcard_4G_eMMC_V3.img.7z
- runs "Linux version 3.4.90" with live configuration at /proc/kconfig.gz
- mounts card's FAT partition at /media/MMCBOOT
- has some video initialisation (desktop works), some sound initialisation ("digital audio playback"/"control"/"timer" present, not working), some network initialisation (untested)

### MOD Duo "Kickstarter Edition - Second Batch"

This device is based on the ITEAD Core AW204x board and a breakout board "ITEAD Core EVB" is available

Links:

- https://www.itead.cc/itead-core-evb.html
- https://www.itead.cc/wiki/Core_EVB
- https://www.itead.cc/blog/an-introduction-to-core-evb
- OS list: https://www.itead.cc/blog/operating-systems-support-a1020-core-list
- Debian: http://itead.me/ITEADDownload/images/iteados-A20-debian-xfce-2.0.4-2014-05-13.img.bz2


## A20 Board Boot ROM (BROM)

The boot ROM on Allwinner boards contains a FEL boot mode which can be used to populate RAM prior to startup instead of using the on-board storage. FEL boot mode can be started manually on boot, and is started automatically if none of the storage devices have bootable media. The manual process requires:

1. Disconnecting the OTG cable to prevent leaking current powering the board
2. Holding 'ESC' button (in bank opposite 'PWR-ON') and power up
3. Maintaining the 'ESC' keypress for 2 seconds
4. Releasing 'ESC' and (re)connecting the OTG cable

A typical FEL mode session might involve:

1. System initialisation (loading and running an SPL image, usually at address 0x2000)
2. Loading U-Boot (using `sunxi-fel`'s 'spl' command for the initialisation step automatically detects an SPL image with U-Boot attached and acts accordingly; there is a similar 'uboot' command)
3. Loading a U-Boot boot.scr script (U-Boot 2015.10+) or uEnv environment file (U-Boot v2016.09+), which these U-Boot versions automatically locate
4. Uploading the kernel and any associated DTB/initramfs file to suitable locations in RAM


## U-Boot for A20 Boards

Generic A20 support is available in the mainline U-Boot release such that some particular boards work out of the box and others need a board-level device tree configuration file added first.

### Building U-Boot for Haoyu Marsboard A20

- Create suitable defconfig file (`Marsboard_A20_defconfig`)
- Add (board-level) device tree support (`sun7i-a20-marsboard.dts`)
- Build as appropriate (eg. with `CROSS_COMPILE=arm-linux-gnueabihf- V=1`)
- Blank space after partition table on target device (`sudo dd if=/dev/zero of=/dev/sdc bs=512 seek=1 count=2047`)
- Install SPL binary (`sudo dd if=u-boot-sunxi-with-spl.bin of=/dev/sdc bs=1024 seek=8`)
- Install main binary to sector 0x50 (`sudo dd if=u-boot-dtb.img of=/dev/sdc bs=1024 seek=40 ## +40KiB`)


## Linux Kernel for A20 Boards

Older (3.x) kernels for boards with the A20 processor are available at https://github.com/linux-sunxi/linux-sunxi. Kernels in branches based on the legacy 3.4 series are known to work; experimental ports of this kernel onto v3.10/v3.14 are available in other branches.

Mainline support for both kernel and U-Boot is patchy, with a table of supported features at http://linux-sunxi.org/Linux_mainlining_effort. A hand-written device tree file (board level) is necessary for both. Depending on kernel and U-Boot versions the same device tree source (.dts) file can be used for both verbatim; if not, small modifications are required (usually to cross-reference node names appropriately).

### Building 3.4 series kernel for Haoyu Marsboard A20

1. Find where your desired kernel version on the sunxi-3.4 branch (eg. https://github.com/linux-sunxi/linux-sunxi/commit/9f089cfb4be) appears;
2. Next, locate the merge commits that immediately follow it and pick the latest (eg. https://github.com/linux-sunxi/linux-sunxi/commit/0c7986b137a).
3. Use the 'sun7i_defconfig' target to initialise .config appropriately.
4. Build the 'uImage' and 'modules' targets as normal (ie. with ARCH=, CROSS_COMPILE= set; in the above commit O= support is present and working).
5. Install the uImage binary (and accompanying modules as necessary) alongside a suitably built U-Boot/root filesystem and boot the system.

### Building Mainline kernel for Haoyu Marsboard A20

In mainline kernels, the 'sunxi_defconfig' target should create a kernel configuration file sufficient to boot a minimal root filesystem when accompanied by a suitable device tree source file for the board. Environment variables for the build should contain "LOADADDR=0x40008000" as well as the usual ARCH and CROSS_COMPILE settings.

The following additional settings are required/advised:

- CONFIG_SYSVIPC=y (required by the 'jack' package)
- CONFIG_IKCONFIG=y and CONFIG_IKCONFIG_PROC=y
- CONFIG_MTD=y and CONFIG_MTD_BLOCK=y
- CONFIG_MTD_RAW_NAND=y with CONFIG_MTD_NAND_SUNXI=y
- CONFIG_MTD_UBI=y and CONFIG_JFFS2_FS=y
- CONFIG_USB_OTG=y
- CONFIG_USB_G_SERIAL=y, CONFIG_USB_ETH=y, or USB_CDC_COMPOSITE=y (for USB serial, USB ethernet, or both respectively). These are "optional" elements and as such can be appended to .config to enable them.


## Other/Related

Related Links

- http://linux-sunxi.org/MarsBoard_A20 and http://linux-sunxi.org/MarsBoard_A20-SOM
- http://linux-sunxi.org/Olimex_A20-SOM
- http://zynthian.org/ and https://github.com/zynthian
- https://www.rebeltech.org/product/owl-pedal/
- https://blokas.io/modep/


