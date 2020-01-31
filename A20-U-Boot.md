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


## Repository Links

- Upstream: https://github.com/u-boot/u-boot.git

- sunxi-custodian repository: git://git.denx.de/u-boot-sunxi.git

- CodethinkLabs repository: https://gitlab.com/CodethinkLabs/u-boot

     - A20 development branch: ctlabs/wills/v2020.01-rc4+a20_200116b