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