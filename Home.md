# Home

## MODdevices and the MOD Duo

* MOD History
    - Founded 2010; debuted at LAC 2013; crowdfunded 2014; delivered 2016; consolidated 2017; funded 2018
    - LAC Talk: https://media.ccc.de/v/lac2018-102-mod_building_a_sustainable_linux_audio_based_business

* MOD Duo/MOD Duo X
    - User guide: https://wiki.moddevices.com/wiki/MOD_Duo_User_Guide
    - MOD Duo X device announcement: https://www.moddevices.com/blog/mod-duo-x-update
    - runs custom linux distribution based on kernel 3.4 with real time patches
    - wiki: https://wiki.moddevices.com/wiki/Main_Page
    - forums: https://forum.moddevices.com
    - repositories: https://github.com/moddevices

## MOD Duo SOM kit

* Board Bringup
    - connectors include debug port for monitoring early boot (recommended!)
    - debug port sends at 115200 baud; minicom should have 8N1 format and hardware control at "off"
    - can boot from SD card formatted as per http://linux-sunxi.org/Bootable_SD_card

* haoyuelectronics.com Debian desktop images:
    - available from http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/
    - includes a suitably-primed SD Card image at http://www.haoyuelectronics.com/service/A10-A20/A20-images/debian/MarsBoard_A20_Debian_Wheezy_7.5_Lxde_Desktop_HDMI_720P_SDcard_4G_eMMC_V3.img.7z
    - runs "Linux version 3.4.90" with live configuration at /proc/kconfig.gz
    - mounts card's FAT partition at /media/MMCBOOT
    - has some video initialisation (desktop works), some sound initialisation ("digital audio playback"/"control"/"timer" present, not working), some network initialisation (untested)

## Marsboard Kernel Build

Older (3.x) kernels for boards with the A20 processor are available at https://github.com/linux-sunxi/linux-sunxi. Kernels in branches based on the legacy 3.4 series are known to work; experimental ports of this kernel onto v3.10/v3.14 are available in other branches.

Mainline support for both kernel and U-Boot is patchy, with a table of supported features at http://linux-sunxi.org/Linux_mainlining_effort. A hand-written device tree file (board level) is necessary for both. U-Boot device tree files can be used verbatim with Linux 4.x, but for reasonable feature support kernels after 5.x are required and identical .dts files can no longer be used.

### Build Process for 3.4 series kernel:

1. First, find your desired kernel version on the sunxi-3.4 branch (eg. https://github.com/linux-sunxi/linux-sunxi/commit/9f089cfb4be) appears;
2. Next, locate the merge commits that immediately follow it and pick the latest (eg. https://github.com/linux-sunxi/linux-sunxi/commit/0c7986b137a).
3. Use the 'sun7i_defconfig' target to initialise .config appropriately.
4. Build the 'uImage' and 'modules' targets as normal (ie. with ARCH=, CROSS_COMPILE= set; in the above commit O= support is present and working).
5. Install the uImage binary (and accompanying modules as necessary) alongside a suitably built U-Boot/root filesystem and boot the system.


## Other/Related

* Interesting(?) Links
    - http://linux-sunxi.org/MarsBoard_A20 and http://linux-sunxi.org/MarsBoard_A20-SOM
    - http://linux-sunxi.org/Olimex_A20-SOM
    - http://zynthian.org/ and https://github.com/zynthian
    - https://www.rebeltech.org/product/owl-pedal/



