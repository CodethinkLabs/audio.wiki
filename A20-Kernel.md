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

## Repository Links

- [Boris Brezillon (upstream) repository](https://github.com/bbrezillon/linux.git)
    - [mlc/slc-mode branch](https://github.com/bbrezillon/linux/tree/mlc/slc-mode)

- [Marcus Cooper (upstream) repository](https://github.com/codekipper/linux-sunxi.git).
    Relevant commits from the "sunxi-wip" branch include the following:
    - [ASoC: sun4i-i2s: Do not divide clocks when slave](https://github.com/codekipper/linux-sunxi/commit/d5dfa73890d38e2bcb9dafc6c0e18b2561f53bb1)
    - [ASoC: sun4i-i2s: Move channel select offset](https://github.com/codekipper/linux-sunxi/commit/00d84d43f6c92d23bab2138372416bf3dcad3d84)
    - [ASoc: sun4i-i2s: Add 20 and 24 bit support](https://github.com/codekipper/linux-sunxi/commit/1a994f1222f064afc5b72ff6ec57169e387f61db)
    - [ASoC: sun4i-i2s: Add function to sign extend sample](https://github.com/codekipper/linux-sunxi/commit/77653a040585d5fbb834f15d0a367aa94f1ae66a)

- [CodethinkLabs repository](https://gitlab.com/CodethinkLabs/linux-kernel)
    - [A20 development branch](https://gitlab.com/CodethinkLabs/linux-kernel/tree/wills/v5.x-coops+a20_200130a)