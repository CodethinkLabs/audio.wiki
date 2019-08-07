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

[Hardware used by the project](Hardware) includes Haoyu Electronics' Marsboard and Itead's AW2041/EVB Core caddy.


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

### Building Mainline U-Boot

- Ensure a suitable defconfig file exists (we use `Marsboard_A20_config`, `Itead_CoreEVB_A20_defconfig`)
- Add (board-level) device tree support (`sun7i-a20-marsboard.dts`)
- Build as appropriate (eg. with `CROSS_COMPILE=arm-linux-gnueabihf- V=1`)
- Blank space after partition table on target device (`sudo dd if=/dev/zero of=/dev/sdc bs=512 seek=1 count=2047`)
- Install SPL binary (`sudo dd if=u-boot-sunxi-with-spl.bin of=/dev/sdc bs=1024 seek=8`)
- Install main binary to sector 0x50 (`sudo dd if=u-boot-dtb.img of=/dev/sdc bs=1024 seek=40 ## +40KiB`)

### Configuring Mainline U-Boot

In order to boot from NAND, we make two partitions on the device:
- initial "boot" partition of 32MB (encompassing both the raw binaries and MSDOS filesystem BROM needs) 
- further partition "ubi" using all remaining space

We have the following ubifs volumes:
- "env", of 128KiB, for U-Boot's environment variables
- "boot", for our kernel/device tree and U-Boot boot scripts
- "rootfs", for our root filesystem

For booting from an UBI layout such as ours, U-Boot provides an environment variable $ubifs_boot. Due to this not following the $bootcmd_<foo> convention of other variable names, alternative configuration is required. In order to have it load boot.scr from an ubifs volume, we:
- run `env set distro_bootcmd 'env set bootubipart ubi && env set bootubivol boot && run ubifs_boot'`
- save the environment (in our "env" partition)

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


