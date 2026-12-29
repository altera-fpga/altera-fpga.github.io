



##  Introduction

This page contains instructions on how to build Linux systems from separate components: Quartus Design, U-Boot, Arm Trusted Firmware, Linux kernel and device tree, Linux root filesystem. This is different from the HPS Baseline System Example Design, where all the software is built through Yocto. While the instructions use Buildroot for building the root file system, alternatives could be used there, such as the buildroot utility for example.

The key differences¹ versus the HPS Baseline System Example Design are:

 * Fabric is configured from U-Boot directly with the rbf file, with `fpga load` command, instead of using the `bootm` command with the core.rbf part of the kernel.itb file
 * Single image boot is disabled in U-Boot, and it boots directly with the slected boot source, not trying them all
 * The applications and drivers from `meta-altera-fpga` and  `linux-refdesigns` are not included. That includes acessing GPIOs in the fabric for LEDs, pushbuttons, dip switches, the webserver running on the board, etc.

The following scenarios are covered:

* HPS Enablement Board: boot from SD card, and boot from QSPI
* HPS NAND Board: boot from eMMC flash and boot from NAND
* HPS Test Board: boot from SD card

**¹Note:** The Roll Your Own build flow includes their own key differences.

The instructions on this page are based on the **HPS Baseline System Example Design User Guide: Agilex 5 FPGA E-Series ${{ env.DEVKIT_VARIANT }} Premium Development Kit${{ env.DEVKIT_SUFFIX }}** page.

### Prerequisites

The following are required to be able to fully exercise the guides from this page:

* [Altera&reg; Agilex&trade; 5 FPGA E-Series ${{ env.DEVKIT_VARIANT }} Premium Development Kit${{ env.DEVKIT_SUFFIX }}](${{ env.DEVKIT_PROD_URL }}), ordering code ${{ env.DEVKIT_OPN }}.
  * HPS Enablement  Expansion Board. Included with the development kit
  * HPS NAND Board. Enables eMMC storage for HPS. Orderable separately
  * HPS Test Board. Supports SD card boot, and external Arm tracing. Orderable separately
  * Mini USB Cable. Included with the development kit
  * Micro USB Cable. Included with the development kit
  * Ethernet Cable. Included with the development kit
  * Micro SD card and USB card writer. Included with the development kit
* Host PC with
  * 64 GB of RAM or more
  * Linux OS installed. Ubuntu 22.04LTS was used to create this page, other versions and distributions may work too
  * Serial terminal (for example GtkTerm or Minicom on Linux and TeraTerm or PuTTY on Windows)
  * Altera&reg; Quartus<sup>&reg;</sup> Prime Pro Edition Version 26.3 
  * TFTP server. This used to download the eMMC binaries to board to be flashed by U-Boot
* Local Ethernet network, with DHCP server
* Internet connection. For downloading the files.

### Component Versions

Altera&reg; Quartus<sup>&reg;</sup> Prime Pro Edition Version 26.3 and the following software component versions integrate the 26.3 release. 

**Note:** Regarding the Hardware Design components in the following table, only the device-specific one is used in this page.

| Component                             | Location                                                     | Branch                       | Commit ID/Tag       |
| :------------------------------------ | :----------------------------------------------------------- | :--------------------------- | :------------------ |
| Agilex 27 Design  | [https://github.com/altera-fpga/agilex27-ed-hps-baseline](https://github.com/altera-fpga/agilex27-ed-hps-baseline)|           main           | QPDS26.3_REL_BASELINE_PR |
| Agilex 3 Hardware Design | [https://github.com/altera-fpga/agilex3c-ed-gsrd](https://github.com/altera-fpga/agilex3c-ed-gsrd)    | main  | QPDS26.3_REL_BASELINE_PR |
| Agilex 5 Hardware Design - Include HPS Baseline System Example Design 2.0 baseline design + meta_custom | [https://github.com/altera-fpga/agilex5-ed-hps-baseline](https://github.com/altera-fpga/agilex5-ed-hps-baseline) | main | QPDS26.3_REL_BASELINE_PR |
| Agilex 7 Hardware Design          | [https://github.com/altera-fpga/agilex7-ed-hps-baseline](https://github.com/altera-fpga/agilex7-ed-hps-baseline) | main | QPDS26.3_REL_BASELINE_PR |
| Stratix 10 Hardware Design         | [https://github.com/altera-fpga/stratix10-ed-hps-baseline](https://github.com/altera-fpga/stratix10-ed-hps-baseline) | main | QPDS26.3_REL_BASELINE_PR |
| Arria 10 Hardware Design          | [https://github.com/altera-fpga/arria10-ed-hps-baseline](https://github.com/altera-fpga/arria10-ed-hps-baseline)  | main | QPDS26.3_REL_BASELINE_PR |
| Linux                                 | [https://github.com/altera-fpga/linux-socfpga](https://github.com/altera-fpga/linux-socfpga) | socfpga-6.18.37-lts | QPDS26.3_REL_BASELINE_PR |
| Arm Trusted Firmware                  | [https://github.com/altera-fpga/arm-trusted-firmware](https://github.com/altera-fpga/arm-trusted-firmware) | socfpga_v2.15.0   | QPDS26.3_REL_BASELINE_PR |
| U-Boot                                | [https://github.com/altera-fpga/u-boot-socfpga](https://github.com/altera-fpga/u-boot-socfpga) | socfpga_v2026.07 | QPDS26.3_REL_BASELINE_PR |
| Yocto Project                         | [https://git.yoctoproject.org/poky](https://git.yoctoproject.org/poky) | wrynose | latest              |
| Yocto Project: meta-altera-fpga (for HPS Baseline System Example Design 2.0) | [https://github.com/altera-fpga/meta-altera-fpga](https://github.com/altera-fpga/meta-altera-fpga) | wrynose | QPDS26.3_REL_BASELINE_PR |
| Yocto Project: meta-intel-fpga (for HPS Legacy System Example Design) | [https://git.yoctoproject.org/meta-intel-fpga](https://git.yoctoproject.org/meta-intel-fpga) | wrynose | latest |
| Yocto Project: meta-intel-fpga-refdes (for HPS Legacy System Example Design) | [https://github.com/altera-fpga/meta-intel-fpga-refdes](https://github.com/altera-fpga/meta-intel-fpga-refdes) | wrynose | QPDS26.3_REL_BASELINE_PR |
| HPS Legacy System Example Design | [https://github.com/altera-fpga/gsrd-socfpga](https://github.com/altera-fpga/gsrd-socfpga) | wrynose | QPDS26.3_REL_BASELINE_PR |
| KAS | [https://github.com/siemens/kas/](https://github.com/siemens/kas/) | master | 5.4 |

**Note:** The combination of the component versions indicated in the table above has been validated through the use cases described in this page and it is strongly recommended to use these versions together. If you decided to use any component with different version than the indicated, there is not warranty that this will work.

**Note:** Starting from 26.3 Quartus release, the build of the Quartus projects in the System Example Designs are based only on Visual Designer Studio (VDS).<br>
Please review the following KDB if you face Quartus design build problems when the RTL was generated with VDS:<br>
[Why do Quartus® Prime Pro 26.3 and earlier fail to build a Agilex® 5/Agilex® 3/Agilex® 7 FPGA M-Series VDS based design whose RTL has been generated with VDS?](https://community.altera.com/kb/knowledge-base/why-do-quartus%C2%AE-prime-pro-26-3-and-earlier-fail-to-build-a-agilex%C2%AE-5agilex%C2%AE-3agi/357511).

### Development Kit

Refer to **Development Kit** section in the **HPS Baseline System Example Design User Guide: Agilex 5 FPGA E-Series ${{ env.DEVKIT_VARIANT }} Premium Development Kit${{ env.DEVKIT_SUFFIX }}** page for details about the board, including how to install the HPS Boards, and how to set MSEL dip-switches.

### Release Notes

Refer to [Release Notes](https://github.com/altera-fpga/gsrd-socfpga/releases/tag/QPDS26.3_REL_BASELINE_PR) for release readiness information and known issues.

## Roll Your Own Example from SED 

The "Roll Your Own" (RYO) enables you to build a Linux system without using Yocto. The RYO script is included as part of the System Example Design (SED) repository. This example demonstrates how to build  binaries from individual components as an alterantive method to the Yocto build supported by the SED. 

The key differences versus the Yocto/Kas build flow are:

* Each software component is built separately: ATF, U-Boot, Linux kernel, Linux root filesystem.
* FPGA fabric is not configured.
* The device tree from Linux kernel source code is used. This device tree does not enable IP from the FPGA fabric side.
* Root filesystem is built with [Toybox](https://landley.net/toybox/).
* Root filesystem is used as initramfs. That makes it immutable, changes are not saved.
* Binaries are not included, just build instructions.

The examples presented in this sections can be used as refernece for all other examples described in this page. 

### RYO Boot from HPS Enablement Board

This section build binaries (ATF, U-boot, Linux) for the HPS enablement board with the build script provided as part of the SED. The required tool chain is also set  up as part of the build script. 



<h4>Boot from SD Card</h4>

The overall build flow to obtain the binaries to boot from the SD Card is presented in the following diagram:

![](images/agilex5-ryo-flow-sd.svg)

**1\. Setup the environment**



```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_ryo.enablement
mkdir ${{ env.RECIPE_PREFIX }}_ryo.enablement
cd ${{ env.RECIPE_PREFIX }}_ryo.enablement
export TOP_FOLDER=`pwd`
```


Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```





**2\. Build the Quartus design**



```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55 && mkdir agilex5_soc_devkit_sed_a55 && cd agilex5_soc_devkit_sed_a55
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
unzip ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
rm -f ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
make baseline_a55-build
```


The following file is created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof`


**3\. Build the binaries with RYO script**




```bash
cd $TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux
./ryo_linux_sd.sh --jobs="$(nproc)"
```

The following files are created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/arm-trusted-firmware/build/agilex5/release/bl31.bin` - Arm Trusted Firmware BL31
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/u-boot-socfpga/spl/u-boot-spl-dtb.hex` - FSBL (U-Boot SPL)
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/u-boot-socfpga/u-boot.itb` - SSBL (U-Boot Proper)
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/linux-socfpga/arch/arm64/boot/Image` - Linux Kernel
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dtb` - Linux Device tree
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/sdcard.img` - SD Card Image


**4\. Build the QSPI .jic**



```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.jic \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }} \
-o hps_path=$TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/ryo_linux/build_output/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o mode=ASX4 \
-o hps=1
```


The following file is created:

* `$TOP_FOLDER/ghrd.hps.jic`




## HPS Enablement Board

This section demonstrates how to build a Linux system from separate components, targetting the HPS Enablement Board. Both booting from SD card and booting from QSPI are covered.

### Boot from SD Card



<h4>Setup Environment</h4>


1\. Create the top folder to store all the build artifacts:


```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.enablement
mkdir ${{ env.RECIPE_PREFIX }}_boot.enablement
cd ${{ env.RECIPE_PREFIX }}_boot.enablement
export TOP_FOLDER=`pwd`
```


Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```






<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55 && mkdir agilex5_soc_devkit_sed_a55 && cd agilex5_soc_devkit_sed_a55
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
unzip ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
rm -f ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```


The following files are created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof`
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55_hps_debug.sof`





<h4>Build Arm Trusted Firmware</h4>



```bash
cd $TOP_FOLDER
rm -rf arm-trusted-firmware
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware
cd arm-trusted-firmware
make -j 48 PLAT=agilex5 bl31 
cd ..
```

The following file is created:

* `$TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin`



<h4>Build U-Boot</h4>



```bash
cd $TOP_FOLDER
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from SD, do not try QSPI and NAND
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&mmc;/g' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# disable NAND in the device tree
sed -i '/&nand {/!b;n;c\\tstatus = "disabled";' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi

# link to atf
ln -s ../arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# disable NAND/UBI related settings from defconfig. 
CONFIG_NAND_BOOT=n
CONFIG_SPL_NAND_SUPPORT=n
CONFIG_CMD_NAND_TRIMFFS=n
CONFIG_CMD_NAND_LOCK_UNLOCK=n
CONFIG_NAND_DENALI_DT=n
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=n
CONFIG_SPL_NAND_FRAMEWORK=n
CONFIG_CMD_NAND=n
CONFIG_MTD_RAW_NAND=n
CONFIG_CMD_UBI=n
CONFIG_CMD_UBIFS=n
CONFIG_MTD_UBI=n
CONFIG_ENV_IS_IN_UBI=n
CONFIG_UBI_SILENCE_MSG=n
CONFIG_UBIFS_SILENCE_MSG=n
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="load mmc 0:1 \${loadaddr} ghrd.core.rbf; fpga load 0 \${loadaddr} \${filesize};bridge enable; mmc rescan; fatload mmc 0:1 82000000 Image;fatload mmc 0:1 86000000 socfpga_agilex5_socdk.dtb;setenv bootargs console=ttyS0,115200 root=\${mmcroot} rw rootwait;booti 0x82000000 - 0x86000000"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_defconfig 
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```

The following files are created:

* `$TOP_FOLDER/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex`


<h4>Build QSPI Image</h4>



```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.jic \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }} \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o mode=ASX4 \
-o hps=1

```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.jic`


<h4>Build HPS RBF</h4>

This is an optional step, in which you can build an HPS RBF file, which can be used to configure the HPS through JTAG instead of QSPI though the JIC file.


```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.rbf \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o hps=1
```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.rbf



<h4>Build Linux</h4>



```bash
cd $TOP_FOLDER
rm -rf linux-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga
cd linux-socfpga

cat << EOF > config-fragment-agilex5
# WA: Needed from 26.1.1 on for ES-14728 Won't be fixed
# See https://community.altera.com/kb/knowledge-base/why-does-linux-fail-to-access-qspi-flash-components-across-all-supported-devices/356427
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS=n
# Enable Ethernet connectivity so we can get an IP address
CONFIG_MARVELL_PHY=y
EOF
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5
make oldconfig
make -j 64 Image && make intel/socfpga_agilex5_socdk.dtb
```

The following files are created:

* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dtb`
* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image`



<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```




The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga/module_install_dir`


<h4>Build Rootfs</h4>



```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```

The following file is created:

* `$TOP_FOLDER/buildroot/output/images/rootfs.tar.gz`



<h4>Create SD Card Image</h4>



```bash
cd $TOP_FOLDER
sudo rm -rf sd_card && mkdir sd_card && cd sd_card
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py
mkdir fatfs &&  cd fatfs
cp $TOP_FOLDER/ghrd.core.rbf .
cp $TOP_FOLDER/u-boot-socfpga/u-boot.itb .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dtb .
cd ..
mkdir rootfs && cd rootfs
sudo tar xf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
sudo cp -r $TOP_FOLDER/linux-socfpga/module_install_dir/lib/modules lib/
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
sudo python3 make_sdimage_p3.py -f \
-P fatfs/*,num=1,format=fat32,size=64M \
-P rootfs/*,num=2,format=ext3,size=448M \
-s 512M \
-n sdcard.img
cd ..
```

The following file is created:

* `$TOP_FOLDER/sd_card/sdcard.img`

<h4>Write SD Card</h4>

Write the SD card image `sd_card/sdcard.img` to the micro SD card using the included USB writer:

- On Linux, use the `dd` utility as shown next:
```bash
	# Determine the device asociated with the SD card on the host computer.	
	cat /proc/partitions
	# This will return for example /dev/sdx
	# Use dd to write the image in the corresponding device
	sudo dd if=sdcard.img of=/dev/sdx bs=1M
	# Flush the changes to the SD card
	sync
```
- On Windows, use the Win32DiskImager program, available at [https://sourceforge.net/projects/win32diskimager](https://sourceforge.net/projects/win32diskimager). Write the image as shown in the next figure:
![](images/win32diskimager.png) 

<h4>Write QSPI Flash</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to JTAG: OFF-OFF-OFF-OFF

3\. Power up the board

4\. Write JIC image to QSPI:

```bash
cd $TOP_FOLDER
jtagconfig --setparam 1 JtagClock 16M
quartus_pgm -c 1 -m jtag -o "pvi;ghrd.hps.jic"
```

<h4>Boot Linux</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to ASX4 (QSPi): OFF-ON-ON-OFF

3\. Power up the board

4\. Wait for Linux to boot, use `root` as user name, and no password wil be requested.



### Boot from QSPI


This section demonstrates how to build Linux system from separate components, which boots from QSPI.

**NOTE:**  This section assumes that the [Boot from SD Card](#boot-from-sd-card) section has been already built and the environment setup in that section is still available.

This section presents how to build the binaries and boot from QSPI with the HPS Enablement Board.
While the example is based on the HPS Baseline System Example Design, it contains the following differences:

* U-Boot tries to boot only from QSPI flash, does not try SD card
* U-Boot does not use a script to boot, instead it used the `BOOTCMD` environment variable directly
* kernel.itb file contains only one set of core.rbf, kernel and device tree files, targeted for this scenario

1\. Prepare the top folder


```bash
rm -rf $TOP_FOLDER/qspi-boot
mkdir $TOP_FOLDER/qspi-boot
```


2\. Build U-Boot:


```bash
cd $TOP_FOLDER/qspi-boot
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from QSPI
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&flash0;/g' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# disable NAND in the device tree
sed -i '/&nand {/!b;n;c\\tstatus = "disabled";' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# link to atf
ln -s $TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# mtd info
CONFIG_MTDIDS_DEFAULT="nor0=nor0"
CONFIG_MTDPARTS_DEFAULT="mtdparts=nor0:66m(u-boot),190m(root)"
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# do not keep env on sd card
CONFIG_ENV_IS_IN_FAT=n
# disable NAND related settings from defconfig
CONFIG_NAND_BOOT=n
CONFIG_SPL_NAND_SUPPORT=n
CONFIG_CMD_NAND_TRIMFFS=n
CONFIG_CMD_NAND_LOCK_UNLOCK=n
CONFIG_NAND_DENALI_DT=n
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=n
CONFIG_SPL_NAND_FRAMEWORK=n
CONFIG_CMD_NAND=n
CONFIG_MTD_RAW_NAND=n
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="mtdparts;ubi part root;ubi readvol \${loadaddr} kernel;ubi detach;setenv bootargs earlycon panic=-1 ubi.mtd=1 root=ubi0:rootfs rootfstype=ubifs rw rootwait;bootm \${loadaddr}#board-0;"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_defconfig 
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```

The following files are created:

* `$TOP_FOLDER/qspi-boot/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/qspi-boot/u-boot-socfpga/spl/u-boot-spl-dtb.hex`

3\. Build `kernel.itb` FIT file containing kernel, device tree and fpga fabric configuration file:


```bash
cd $TOP_FOLDER/qspi-boot
rm -f core.rbf devicetree.dtb Image.lzma kernel.its kernel.itb
ln -s ../ghrd.core.rbf core.rbf
ln -s ../linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dtb devicetree.dtb
xz --format=lzma --extreme -k -c ../linux-socfpga/arch/arm64/boot/Image > Image.lzma
cat << EOF > kernel.its
// SPDX-License-Identifier: GPL-2.0
/*
 * Copyright (C) 2024 Intel Corporation
 *
 */

/dts-v1/;

/ {
    description = "FIT image with kernel, DTB and FPGA core binary";
    #address-cells = <1>;

    images {
        kernel {
            description = "Linux Kernel";
            data = /incbin/("./Image.lzma");
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "lzma";
            load = <0x86000000>;
            entry = <0x86000000>;
            hash {
                algo = "crc32";
            };
        };

        fdt-0 {
            description = "Device Tree";
            data = /incbin/("./devicetree.dtb");
            type = "flat_dt";
            arch = "arm64";
            compression = "none";
            hash {
                algo = "crc32";
            };
        };

        fpga-0 {
            description = "FPGA bitstream";
            data = /incbin/("./core.rbf");
            type = "fpga";
            arch = "arm64";
            compression = "none";
            load = <0x8A000000>;
            hash {
                algo = "crc32";
            };
        };
    };

    configurations {
        default = "board-0";

        board-0 {
            description = "board_0";
            kernel = "kernel";
            fdt = "fdt-0";
            fpga = "fpga-0";
            signature {
                algo = "crc32";
                key-name-hint = "dev";
                sign-images = "fdt-0", "kernel", "fpga-0";
            };
        };
    };
};
EOF
./u-boot-socfpga/tools/mkimage -f kernel.its kernel.itb
```

The following file is created:

* `$TOP_FOLDER/qspi-boot/kernel.itb`

4\. Create U-Boot binary `u-boot.bin` with a size of exactly 2MB:



```bash
cd $TOP_FOLDER/qspi-boot
cp u-boot-socfpga/u-boot.itb .
uboot_part_size=2*1024*1024
uboot_size=`wc -c < u-boot.itb`
uboot_pad="$((uboot_part_size-uboot_size))"
truncate -s +$uboot_pad u-boot.itb
mv u-boot.itb u-boot.bin
```


5\. Build the `rootfs.ubifs` file:


```bash
cd $TOP_FOLDER/qspi-boot
rm -rf rootfs rootfs.ubifs
mkdir rootfs 
tar -xzvf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz -C rootfs
cd rootfs
sudo cp -r $TOP_FOLDER/linux-socfpga/module_install_dir/lib/modules lib/
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
mkfs.ubifs -r rootfs -F -e 65408 -m 1 -c 6500 -o rootfs.ubifs 
```

The following file is created:

* `$TOP_FOLDER/qspi-boot/rootfs.ubifs`

6\. Build the `root.ubi` file:



```bash
cat << EOF > ubinize.cfg
[env]
mode=ubi
vol_id=0
vol_name=env
vol_size=256KiB
vol_type=dynamic

[script]
mode=ubi
vol_id=1
vol_name=script
vol_size=128KiB 
vol_type=dynamic

[kernel]
mode=ubi
image=kernel.itb
vol_id=2
vol_name=kernel
vol_size=24MiB
vol_type=dynamic

[dtb]
mode=ubi
vol_id=3    
vol_name=dtb   
vol_size=256KiB 
vol_type=dynamic

[rootfs]
mode=ubi
image=rootfs.ubifs
vol_id=4
vol_name=rootfs
vol_type=dynamic
vol_size=160MiB
vol_flag=autoresize
EOF
ubinize -o root.ubi -p 65536 -m 1 -s 1 ubinize.cfg
```

The following file is created:

* `$TOP_FOLDER/qspi-boot/root.ubi`

7\. Build the QSPI flash image:


```bash
ln -s $TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof fpga.sof
ln -s u-boot-socfpga/spl/u-boot-spl-dtb.hex spl.hex
ln -s root.ubi hps.bin
cat << EOF > flash_image.pfg
<pfg version="1">
    <settings custom_db_dir="./" mode="ASX4"/>
    <output_files>
        <output_file name="flash_image" hps="1" directory="./" type="PERIPH_JIC">
            <file_options/>
            <secondary_file type="MAP" name="flash_image_jic">
                <file_options/>
            </secondary_file>
            <flash_device_id>Flash_Device_1</flash_device_id>
        </output_file>
    </output_files>
    <bitstreams>
        <bitstream id="Bitstream_1">
            <path hps_path="spl.hex">fpga.sof</path>
    </bitstream>
    </bitstreams>
    <raw_files>
        <raw_file bitswap="1" type="RBF" id="Raw_File_1">u-boot.bin</raw_file>
        <raw_file bitswap="1" type="RBF" id="Raw_File_2">hps.bin</raw_file>
    </raw_files>
    <flash_devices>
        <flash_loader>${{ env.DEVKIT_DEVICE_OPN }}</flash_loader>
        <flash_device type="MT25QU02G" id="Flash_Device_1">
            <partition reserved="1" fixed_s_addr="1" s_addr="0x00000000" e_addr="0x001FFFFF" fixed_e_addr="1" id="BOOT_INFO" size="0"/>
            <partition reserved="0" fixed_s_addr="0" s_addr="auto" e_addr="auto" fixed_e_addr="0" id="P1" size="0"/>
            <partition reserved="0" fixed_s_addr="0" s_addr="0x04000000" e_addr="auto" fixed_e_addr="0" id="UBOOT" size="0"/>
            <partition reserved="0" fixed_s_addr="0" s_addr="0x04200000" e_addr="auto" fixed_e_addr="0" id="HPS" size="0"/>
        </flash_device>
    </flash_devices>
    <assignments>
        <assignment page="0" partition_id="P1">
            <bitstream_id>Bitstream_1</bitstream_id>
        </assignment>
        <assignment page="0" partition_id="UBOOT">
            <raw_file_id>Raw_File_1</raw_file_id>
        </assignment>
        <assignment page="0" partition_id="HPS">
            <raw_file_id>Raw_File_2</raw_file_id>
        </assignment>
    </assignments>
</pfg>
EOF
quartus_pfg -c flash_image.pfg
```

The following file is created:

* `$TOP_FOLDER/qspi-boot/flash_image.hps.jic`

<h4>Write QSPI Flash</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to JTAG: OFF-OFF-OFF-OFF

3\. Power up the board

4\. Write JIC image to QSPI:

```bash
cd $TOP_FOLDER
jtagconfig --setparam 1 JtagClock 16M
quartus_pgm -c 1 -m jtag -o "qspi-boot/flash_image.hps.jic"
```
Note: You need to wipe the micro SD card or remove it from the board before start running.

<h4>Boot Linux</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to ASX4 (QSPi): OFF-ON-ON-OFF

3\. Power up the board

4\. Wait for Linux to boot, use `root` as user name, and no password wil be requested.




## HPS NAND Board

This section demonstrates how to build a Linux system from separate components, targeting the HPS NAND Board. Boot source is eMMC Flash.

### Boot from eMMC



<h4>Setup Environment</h4>


1\. Create the top folder to store all the build artifacts:


```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.emmc
mkdir ${{ env.RECIPE_PREFIX }}_boot.emmc
cd ${{ env.RECIPE_PREFIX }}_boot.emmc
export TOP_FOLDER=`pwd`
```


Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```






<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55 && mkdir agilex5_soc_devkit_sed_a55 && cd agilex5_soc_devkit_sed_a55
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
unzip ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
rm -f ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```

The following files are created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof`
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55_hps_debug.sof`




<h4>Build Arm Trusted Firmware</h4>



```bash
cd $TOP_FOLDER
rm -rf arm-trusted-firmware
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware
cd arm-trusted-firmware
make -j 48 PLAT=agilex5 bl31 
cd ..
```

The following file is created:

* `$TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin`



<h4>Build U-Boot</h4>



```bash
cd $TOP_FOLDER
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from SD, do not try QSPI and NAND
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&mmc;/g' arch/arm/dts/socfpga_agilex5_socdk_emmc-u-boot.dtsi
# disable NAND in the device tree
sed -i '/&nand {/!b;n;c\\tstatus = "disabled";' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# swap gmac0 and gmac2
sed -i '/&gmac2/ { N; s/status = "okay"/status = "disabled"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
sed -i '/&gmac0/ { N; s/status = "disabled"/status = "okay"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
# link to atf
ln -s ../arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# disable NAND/UBI related settings from defconfig. 
CONFIG_NAND_BOOT=n
CONFIG_SPL_NAND_SUPPORT=n
CONFIG_CMD_NAND_TRIMFFS=n
CONFIG_CMD_NAND_LOCK_UNLOCK=n
CONFIG_NAND_DENALI_DT=n
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=n
CONFIG_SPL_NAND_FRAMEWORK=n
CONFIG_CMD_NAND=n
CONFIG_MTD_RAW_NAND=n
CONFIG_CMD_UBI=n
CONFIG_CMD_UBIFS=n
CONFIG_MTD_UBI=n
CONFIG_ENV_IS_IN_UBI=n
CONFIG_UBI_SILENCE_MSG=n
CONFIG_UBIFS_SILENCE_MSG=n
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="load mmc 0:1 \${loadaddr} ghrd.core.rbf; fpga load 0 \${loadaddr} \${filesize};bridge enable; mmc rescan; fatload mmc 0:1 82000000 Image;fatload mmc 0:1 86000000 socfpga_agilex5_socdk_emmc.dtb;setenv bootargs console=ttyS0,115200 root=\${mmcroot} rw rootwait;booti 0x82000000 - 0x86000000"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_emmc_defconfig 
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```

The following files are created:

* `$TOP_FOLDER/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex`


<h4>Build QSPI Image</h4>



```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.jic \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }} \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o mode=ASX4 \
-o hps=1
```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.jic`


<h4>Build HPS RBF</h4>

This is an optional step, in which you can build an HPS RBF file, which can be used to configure the HPS through JTAG instead of QSPI though the JIC file.


```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.rbf \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o hps=1
```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.rbf


<h4>Build Linux</h4>



```bash
cd $TOP_FOLDER
rm -rf linux-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga
cd linux-socfpga

cat << EOF > config-fragment-agilex5
# Enable Ethernet connectivity so we can get an IP address
CONFIG_MARVELL_PHY=y
EOF
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5
make oldconfig 
make -j 64 Image && make intel/socfpga_agilex5_socdk_emmc.dtb
```

The following files are created:

* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_emmc.dtb`
* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image`





<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```





The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga/module_install_dir`



<h4>Build Rootfs</h4>



```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```

The following file is created:

* `$TOP_FOLDER/buildroot/output/images/rootfs.tar.gz`



<h4>Create eMMC Image</h4>



```bash
cd $TOP_FOLDER
sudo rm -rf sd_card && mkdir sd_card && cd sd_card
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py
mkdir fatfs &&  cd fatfs
cp $TOP_FOLDER/ghrd.core.rbf .
cp $TOP_FOLDER/u-boot-socfpga/u-boot.itb .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_emmc.dtb .
cd ..
mkdir rootfs && cd rootfs
sudo tar xf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
sudo cp -r $TOP_FOLDER/linux-socfpga/module_install_dir/lib/modules lib/

# Needed to mount debugfs to get available /sys/kernel/debug features
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
sudo python3 make_sdimage_p3.py -f \
-P fatfs/*,num=1,format=fat32,size=64M \
-P rootfs/*,num=2,format=ext3,size=448M \
-s 512M \
-n sdcard.img
cd ..
```

The following file is created:

* `$TOP_FOLDER/sd_card/sdcard.img`


<h4>Create Helper JIC</h4>
In this section we are building a helper JIC which will boot from QSPI and will allow us to program the eMMC from U-Boot.

1\. Create the jic helper folder to contain all related build artifacts:




```bash
rm -rf $TOP_FOLDER/helper-jic
mkdir $TOP_FOLDER/helper-jic
```


2\. Build a modified U-Boot, which boots from QSPI and stops at command line prompt:


```bash
cd $TOP_FOLDER/helper-jic
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from SD, do not try QSPI and NAND
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&flash0;/g' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# disable NAND in the device tree
sed -i '/&nand {/!b;n;c\\tstatus = "disabled";' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# swap gmac0 and gmac2
sed -i '/&gmac2/ { N; s/status = "okay"/status = "disabled"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
sed -i '/&gmac0/ { N; s/status = "disabled"/status = "okay"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
# link to atf
ln -s $TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# disable NAND/UBI related settings from defconfig. 
CONFIG_NAND_BOOT=n
CONFIG_SPL_NAND_SUPPORT=n
CONFIG_CMD_NAND_TRIMFFS=n
CONFIG_CMD_NAND_LOCK_UNLOCK=n
CONFIG_NAND_DENALI_DT=n
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=n
CONFIG_SPL_NAND_FRAMEWORK=n
CONFIG_CMD_NAND=n
CONFIG_MTD_RAW_NAND=n
CONFIG_CMD_UBI=n
CONFIG_CMD_UBIFS=n
CONFIG_MTD_UBI=n
CONFIG_ENV_IS_IN_UBI=n
CONFIG_UBI_SILENCE_MSG=n
CONFIG_UBIFS_SILENCE_MSG=n
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="echo hello"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
# boot from QSPI
CONFIG_ENV_IS_IN_FAT=n
CONFIG_ENV_IS_NOWHERE=y
CONFIG_SYS_SPI_U_BOOT_OFFS=0x00300000
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_defconfig 
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```


The following files are created:

* `$TOP_FOLDER/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex`

3\. Build the helper JIC:


```bash
cd $TOP_FOLDER/helper-jic
rm -f flash.pfg fpga.sof u-boot.bin spl.hex *.jic *.rbf
ln -s $TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof fpga.sof
ln -s u-boot-socfpga/u-boot.itb u-boot.bin
ln -s u-boot-socfpga/spl/u-boot-spl-dtb.hex spl.hex
cat << EOF > flash.pfg
<pfg version="1">
    <settings custom_db_dir="./" mode="ASX4"/>
    <output_files>
        <output_file name="flash" hps="1" directory="./" type="PERIPH_JIC">
            <file_options/>
            <secondary_file type="MAP" name="flash_jic">
                <file_options/>
            </secondary_file>
            <flash_device_id>Flash_Device_1</flash_device_id>
        </output_file>
    </output_files>
    <bitstreams>
        <bitstream id="Bitstream_1">
            <path signing="OFF" finalize_encryption="0" hps_path="spl.hex">fpga.sof</path>
        </bitstream>
    </bitstreams>
    <raw_files>
        <raw_file bitswap="1" type="RBF" id="Raw_File_1">u-boot.bin</raw_file>
    </raw_files>
    <flash_devices>
        <flash_device type="MT25QU128" id="Flash_Device_1">
            <partition reserved="1" fixed_s_addr="1" s_addr="0x00000000" e_addr="0x001FFFFF" fixed_e_addr="1" id="BOOT_INFO" size="0"/>
            <partition reserved="0" fixed_s_addr="0" s_addr="auto" e_addr="auto" fixed_e_addr="0" id="P1" size="0"/>
            <partition reserved="0" fixed_s_addr="0" s_addr="0x00300000" e_addr="0x004CFFFF" fixed_e_addr="1" id="u-boot" size="0"/>
        </flash_device>
        <flash_loader>${{ env.DEVKIT_DEVICE_OPN }}</flash_loader>
    </flash_devices>
    <assignments>
        <assignment page="0" partition_id="P1">
            <bitstream_id>Bitstream_1</bitstream_id>
        </assignment>
        <assignment page="0" partition_id="u-boot">
            <raw_file_id>Raw_File_1</raw_file_id>
        </assignment>
    </assignments>
</pfg>
EOF
quartus_pfg -c flash.pfg
```

The following file will be created:

* `$TOP_FOLDER/helper-jic/flash.hps.jic`



<h4>Write eMMC Image</h4>

1\. Write the helper JIC to QSPI:
<ul>
<li>Power down board</li>
<li>Set MSEL dipswitch SW27 to JTAG: OFF-OFF-OFF-OFF</li>
<li>Power up the board</li>
<li>Write JIC image to QSPI:
```bash
cd $TOP_FOLDER
jtagconfig --setparam 1 JtagClock 16M
quartus_pgm -c 1 -m jtag -o "pvi;helper-jic/flash.hps.jic"
```
</li></ul>


2\. Boot to U-Boot prompt with the helper JIC:
<ul>
<li>Power down board</li>
<li>Set MSEL dipswitch SW27 to ASX4 (QSPi): OFF-ON-ON-OFF</li>
<li>Power up the board</li>
<li>Wait for U-Boot to boot, press any key to get to U-Boot console</li></ul>

3\. Use `ifconfig` on your host machine to determine the IP of your TFTP server

4\. Copy the eMMC image `$TOP_FOLDER/sd_card/sdcard.img` to your TFTP server folder

5\. Use the following U-Boot commands to download and write the eMMC image:

```bash
setenv autoload no
dhcp
setenv serverip <your_tftp_server_ip>
tftp ${loadaddr} sdcard.img
setexpr blkcnt ${filesize} / 0x200
mmc write ${loadaddr} 0 ${blkcnt}
```

<h4>Write QSPI Flash</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to JTAG: OFF-OFF-OFF-OFF

3\. Power up the board

4\. Write JIC image to QSPI:

```bash
cd $TOP_FOLDER
jtagconfig --setparam 1 JtagClock 16M
quartus_pgm -c 1 -m jtag -o "pvi;ghrd.hps.jic"
```

<h4>Boot Linux</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to ASX4 (QSPi): OFF-ON-ON-OFF

3\. Power up the board

4\. Wait for Linux to boot, use `root` as user name, and no password wil be requested.





### Boot from NAND



<h4>Setup Environment</h4>



1\. Create the top folder to store all the build artifacts:


```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.nand
mkdir ${{ env.RECIPE_PREFIX }}_boot.nand
cd ${{ env.RECIPE_PREFIX }}_boot.nand
export TOP_FOLDER=`pwd`
```



Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```






<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55 && mkdir agilex5_soc_devkit_sed_a55 && cd agilex5_soc_devkit_sed_a55
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-nand-baseline-a55.zip
unzip ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-nand-baseline-a55.zip
rm -f ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-nand-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```


The following files are created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof`
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55_hps_debug.sof`
  



<h4>Build Arm Trusted Firmware</h4>



```bash
cd $TOP_FOLDER
rm -rf arm-trusted-firmware
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware
cd arm-trusted-firmware
make -j 48 PLAT=agilex5 bl31 
cd ..
```

The following file is created:

* `$TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin`



<h4>Build U-Boot</h4>




```bash
cd $TOP_FOLDER
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from SD, do not try QSPI and NAND
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&nand;/g' arch/arm/dts/socfpga_agilex5_socdk_nand2-u-boot.dtsi
# swap gmac0 and gmac2
sed -i '/&gmac2/ { N; s/status = "okay"/status = "disabled"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
sed -i '/&gmac0/ { N; s/status = "disabled"/status = "okay"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
# link to atf
ln -s ../arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# mtd info
CONFIG_MTDIDS_DEFAULT="nor0=nor0,nand0=ffb90000.nand.0"
CONFIG_MTDPARTS_DEFAULT="mtdparts=nor0:66m(u-boot),190m(qspi_root);ffb90000.nand.0:2m(u-boot),-(root)"
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="mtdparts;ubi part root;ubi readvol \${loadaddr} kernel;ubi detach;setenv bootargs earlycon panic=-1 ubi.mtd=1 root=ubi0:rootfs rootfstype=ubifs rw rootwait;bootm \${loadaddr}#board-0;"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_nand2_defconfig
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```


The following files are created:

* `$TOP_FOLDER/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex`
  

<h4>Build QSPI Image</h4>



```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.jic \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }} \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o mode=ASX4 \
-o hps=1
```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.jic`



<h4>Build HPS RBF</h4>

This is an optional step, in which you can build an HPS RBF file, which can be used to configure the HPS through JTAG instead of QSPI though the JIC file.


```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.rbf \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o hps=1
```



The following file is created:

* `$TOP_FOLDER/ghrd.hps.rbf`

<h4>Build Linux</h4>



```bash
cd $TOP_FOLDER
rm -rf linux-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga
cd linux-socfpga
cat << EOF > config-fragment-agilex5
# Enable DHCP 
CONFIG_IP_PNP_DHCP=y
# enable kernel debugging with RiscFree
CONFIG_DEBUG_INFO=y
CONFIG_GDB_SCRIPTS=y
CONFIG_INITRAMFS_ROOT_UID=0
CONFIG_INITRAMFS_ROOT_GID=0
CONFIG_INITRAMFS_COMPRESSION_GZIP=y

# Include these configs if wanted to perform fpga reconfiguration using overlays (enable device tree overlays and fpga bridges)
# Taken from SoC Fabric Configuration from Linux Example for the Agilex™ 7 FPGA F-Series Transceiver-SoC Development Kit (P-Tiles & E-Tile) page
CONFIG_OF_RESOLVE=y
CONFIG_OF_OVERLAY=y
CONFIG_OF_CONFIGFS=y
CONFIG_FPGA_MGR_STRATIX10_SOC=y
CONFIG_FPGA_BRIDGE=y
CONFIG_FPGA_REGION=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_ALTERA_SYSID=y
# Enable access to NAND device
CONFIG_MTD_NAND_CADENCE=y
CONFIG_DW_AXI_DMAC=y
# Enable Ethernet connectivity so we can get an IP address
CONFIG_MARVELL_PHY=y
EOF
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5
make oldconfig
make -j 64 Image && make intel/socfpga_agilex5_socdk_nand.dtb
```




The following files are created:

* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_nand.dtb`
* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image`

<h4>Build Kernel.itb</h4>

Build `kernel.itb` in a FIT file containing kernel, device tree and FPGA fabric configuration file:





```bash
cd $TOP_FOLDER
rm -rf kernel_build
mkdir kernel_build && cd kernel_build
ln -s $TOP_FOLDER/ghrd.core.rbf core.rbf
ln -s $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_nand.dtb devicetree.dtb
xz --format=lzma --extreme -k -c $TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image > Image.lzma
cat << EOF > kernel.its
// SPDX-License-Identifier: GPL-2.0
/*
 * Copyright (C) 2024 Intel Corporation
 *
 */

/dts-v1/;

/ {
    description = "FIT image with kernel, DTB and FPGA core binary";
    #address-cells = <1>;

    images {
        kernel {
            description = "Linux Kernel";
            data = /incbin/("./Image.lzma");
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "lzma";
            load = <0x86000000>;
            entry = <0x86000000>;
            hash {
                algo = "crc32";
            };
        };

        fdt-0 {
            description = "Device Tree";
            data = /incbin/("./devicetree.dtb");
            type = "flat_dt";
            arch = "arm64";
            compression = "none";
            hash {
                algo = "crc32";
            };
        };

        fpga-0 {
            description = "FPGA bitstream";
            data = /incbin/("./core.rbf");
            type = "fpga";
            arch = "arm64";
            compression = "none";
            load = <0x8A000000>;
            hash {
                algo = "crc32";
            };
        };
    };

    configurations {
        default = "board-0";

        board-0 {
            description = "board_0";
            kernel = "kernel";
            fdt = "fdt-0";
            fpga = "fpga-0";
            signature {
                algo = "crc32";
                key-name-hint = "dev";
                sign-images = "fdt-0", "kernel", "fpga-0";
            };
        };
    };
};
EOF
$TOP_FOLDER/u-boot-socfpga/tools/mkimage -f kernel.its kernel.itb
```




The following file is created:

* `$TOP_FOLDER/kernel_build/kernel.itb`

<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```





The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga/module_install_dir`

<h4>Build Rootfs</h4>




```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```




The following file is created:

* `$TOP_FOLDER/buildroot/output/images/rootfs.tar.gz`

<h4> Build the rootfs.ubifs </h4>




```bash
cd $TOP_FOLDER
rm -rf nand_bin && mkdir nand_bin && cd nand_bin
mkdir rootfs 
tar -xzvf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz -C rootfs
cd rootfs
sudo cp -r $TOP_FOLDER/linux-socfpga/module_install_dir/lib/modules lib/

# Needed to mount debugfs to get available /sys/kernel/debug features
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
mkfs.ubifs -r rootfs --leb-size 1032192 --min-io-size 8192 --max-leb-cnt 8600 -o rootfs_nand.ubifs
```





The following file is created:

* `$TOP_FOLDER/nand_bin/rootfs_nand.ubifs`

<h4> Build root.ubi </h4>

The layout of the NAND image is shown in the following table:

| MTD Partition | UBI Volume            | Volume Name                              | Type                              | Image/Individual File                                        | Group File       | Flash Offset                   | Size                                     | Size in Hex                                             |
| :------------ | :-------------------- | :--------------------------------------- | :-------------------------------- | :----------------------------------------------------------- | :--------------- | :----------------------------- | :--------------------------------------- | ------------------------------------------------------- |
| 0 (u-boot)    | N/A                   | N/A                                      | RAW                               | u-boot.itb                                                   | N/A              | 0x00000000                     | 2 MB                                     | 0x200000                                                |
| 1 (root)      | 0<br>1<br>2<br>3<br>4 | env<br>script<br>kernel<br>dtb<br>rootfs | UBI<br>UBI<br>UBI<br>UBI<br>UBIFS | u-boot.env<br>boot.scr.uimg<br>kernel.itb<br>kernel.dtb<br>.ubifs | <br><br>root.ubi | <br><br>0x00200000<br> onwards | 256KB<br>128KB<br>24MB<br>256KB<br>400MB | 0x40000<br>0x20000<br>0xA00000<br>0x40000<br>0x19000000 |

Based on the table above, we have 2 partitions. One contains just the U-Boot fit image located at address 0x0 and the other contains the rest of the software components in a ubi file (with UBIFS format) located at address 0x200000. Continue with the following steps to create the NAND boot image. Here we generate the **root.ubi** file that is expected to be written at the address location of the 2nd partition.



1. Bring all the components needed to build the NAND image

  

  ```bash
  cd $TOP_FOLDER/nand_bin
  # Bring U-Boot and make it with a size of exactly 2MB:
  cp $TOP_FOLDER/u-boot-socfpga/u-boot.itb .
  uboot_part_size=2*1024*1024
  uboot_size=`wc -c < u-boot.itb`
  uboot_pad="$((uboot_part_size-uboot_size))"
  truncate -s +$uboot_pad u-boot.itb

  # Bring binize_nand.cfg and modify it as needed
  cp $TOP_FOLDER/agilex5_soc_devkit_sed_a55/software/yocto_linux/scripts/ubinize_nand.cfg ubinize_nand.cfg
  # Remove the line that provides the name of the boot.scr.uimg script and the uboot.env as they are not available
  sed -i '/uboot\.env/d' ubinize_nand.cfg
  sed -i '/boot\.scr\.uimg/d' ubinize_nand.cfg
  # Rename .ubifs
  sed -i 's|console-image-minimal-agilex5e.rootfs_nand.ubifs|rootfs_nand.ubifs|g' ubinize_nand.cfg

  # Bring other components
  ln -s $TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.bin u-boot-spl-dtb.bin
  ln -s $TOP_FOLDER/kernel_build/kernel.itb kernel.itb
  ```
  

2. Create the root.ubi file using **ubinize** command from the **mtd-tools** package:

  

  ```bash
  ubinize -o root.ubi -p 1024KiB -m 8192 -s 8192 ubinize_nand.cfg
  ```
  

The following file is created:

* $TOP_FOLDER/nand_bin/root.ubi

A capture of the output seen is shown next:

```
U-Boot SPL 2026.01-g6e59447316d0-dirty (Apr 09 2026 - 10:16:24 -0500)
Reset state: Cold
MPU          1500000 kHz
L4 Main	      400000 kHz
L4 sys free   100000 kHz
L4 MP         200000 kHz
L4 SP         100000 kHz
SDMMC         100000 kHz
init_mem_cal: Initial DDR calibration IO96B_0 succeed
DDR: Calibration success
is_mailbox_spec_compatible: IOSSM mailbox version: 1
DDR4: 8192 MiB
ecc_interrupt_status: ECC error number detected on IO96B_0: 0
SDRAM-ECC: Initialized success
DDR: size check success
DDR: firewall init success
DDR: init success
QSPI: Reference clock at 400000 kHz
Bloblist at 72000 not found (err=-2)
WDT:   Started watchdog@10d00200 with servicing every 1000ms (30s timeout)
Trying to boot from NAND
## Checking hash(es) for config board-0 ... OK
## Checking hash(es) for Image atf ... crc32+ OK
## Checking hash(es) for Image uboot ... crc32+ OK
## Checking hash(es) for Image fdt-0 ... crc32+ OK
NOTICE:  SOCFPGA: Boot Core = 0
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  SOCFPGA: Setting CLUSTERECTRL_EL1
NOTICE:  BL31: v2.14.0(release):QPDS26.1_REL_GSRD_PR
NOTICE:  BL31: Built : 10:15:26, Apr  9 2026


U-Boot 2026.01-g6e59447316d0-dirty (Apr 09 2026 - 10:16:24 -0500)socfpga_agilex5

CPU: Altera FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 SoCDK
DRAM:  2 GiB (total 8 GiB)
Core:  49 devices, 23 uclasses, devicetree: separate
WDT:   Started watchdog@10d00200 with servicing every 1000ms (30s timeout)
:
Hit any key to stop autoboot: 0

device nor0 <nor0>, # parts = 2
 #: name		size		offset		mask_flags
 0: u-boot              0x04200000	0x00000000	0
 1: qspi_root           0x0be00000	0x04200000	0

device nand0 <ffb90000.nand.0>, # parts = 2
 #: name		size		offset		mask_flags
 0: u-boot              0x00200000	0x00000000	0
 1: root                0xffe00000	0x00200000	0

active partition: nor0,0 - (u-boot) 0x04200000 @ 0x00000000

defaults:
mtdids  : nor0=nor0,nand0=ffb90000.nand.0
mtdparts: mtdparts=nor0:66m(u-boot),190m(qspi_root);ffb90000.nand.0:2m(u-boot),-(root)
UBI partition 'root' already selected
No size specified -> Using max size (25804800)
Read 25804800 bytes from volume kernel to 0000000082000000
## Loading kernel (any) from FIT Image at 82000000 ...
   Using 'board-0' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel' kernel subimage
     Description:  Linux Kernel
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x820000dc
     Data Size:    10807214 Bytes = 10.3 MiB
:
Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.18.2-gb2496f2fcb06 (rolando@rolando3-linux-lab) (aarch64-none-linux-gnu-gcc (Arm GNU Toolchain 14.3.Rel1 (Build arm-14.174)) 14.3.1 20250623, GNU ld (Arm GNU Toolchain 14.3.Rel1 (Build arm-14.174)) 2.44.0.20250616) #1 SMP PREEMPT Thu Apr  9 10:34:30 CDT 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 SoCDK NAND daughter board
[    0.000000] efi: UEFI not found.
[    0.000000] earlycon: uart0 at MMIO32 0x0000000010c02000 (options '115200n8')
[    0.000000] printk: legacy bootconsole [uart0] enabled
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000009ffffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0x9fefee400-0x9feff0a7f]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   [mem 0x0000000100000000-0x00000009ffffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000ffffffff]
[    0.000000]   node   0: [mem 0x0000000880000000-0x00000009ffffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000009ffffffff]
[    0.000000] cma: Reserved 32 MiB at 0x00000000fca00000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 25 pages/cpu s62488 r8192 d31720 u102400
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GICv3 CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: earlycon panic=-1 ubi.mtd=1 root=ubi0:rootfs rootfstype=ubifs rw rootwait
:
[    5.259596] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    5.435788] socfpga-dwmac 10810000.ethernet eth0: PHY [stmmac-0:00] driver [Marvell 88E1510] (irq=POLL)
[    5.448518] socfpga-dwmac 10810000.ethernet eth0: No Safety Features support found
[    5.457751] socfpga-dwmac 10810000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    5.466416] socfpga-dwmac 10810000.ethernet eth0: registered PTP clock
[    5.472919] socfpga-dwmac 10810000.ethernet eth0: configuring for phy/rgmii link mode
udhcpc: started, v1.37.0
udhcpc: broadcasting discover
udhcpc: no lease, forking to background
OK
Starting crond: OK
Starting dropbear sshd: [    8.964981] NET: Registered PF_INET6 protocol family
[    8.970457] Segment Routing with IPv6
[    8.974149] In-situ OAM (IOAM) with IPv6
OK
Mounting debugfs...

Welcome to Buildroot
agilex5 login: 
```

 

You can write the NAND binaries using U-Boot from the [qspi_helper.hps.jic](https://releases.rocketboards.org/2026.10/nand/agilex5_${{ env.DEVKIT_PREFIX }}_${{ env.DEVKIT_ID }}_nand.baseline-a55/qspi_helper.hps.jic ) which needs to be programmed in the QSPI image. This helper file allows you to load the NAND binaries into SDRAM using TFTP and then write them into the NAND device using the **nand** command as shown next:

<span style="color: red;"> Important Note: The helper JIC image will try to boot first from NAND, if it finds something bootable in there, otherwise will boot from QSPI.</span>

```
# In your development host machine
cp $TOP_FOLDER/nand_bin/u-boot.itb <tftp_folder>
cp $TOP_FOLDER/nand_bin/root.ubi <tftp_folder>

# In the serial terminal of the dev kit
setenv autoload no
dhcp
setenv serverip <tftp_server_ip_address>

tftp $loadaddr u-boot.itb
nand erase.part u-boot
nand write $loadaddr u-boot $filesize

tftp $loadaddr root.ubi
nand erase.part clean root
nand write.trimffs $loadaddr root $filesize
```



## HPS Test Board

This section demonstrates how to build a Linux system from separate components, targetting the HPS Test Board. Boot source is SD Card.

### Boot from SD Card 


<h4>Setup Environment</h4>


1\. Create the top folder to store all the build artifacts:


```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.test
mkdir ${{ env.RECIPE_PREFIX }}_boot.test
cd ${{ env.RECIPE_PREFIX }}_boot.test
export TOP_FOLDER=`pwd`
```


Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```






<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55 && mkdir agilex5_soc_devkit_sed_a55 && cd agilex5_soc_devkit_sed_a55
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-test-baseline-a55.zip
unzip ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-test-baseline-a55.zip
rm -f ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-test-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```

The following files are created:

* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof`
* `$TOP_FOLDER/agilex5_soc_devkit_sed_a55/output_files/baseline_a55_hps_debug.sof`


<h4>Build Arm Trusted Firmware</h4>



```bash
cd $TOP_FOLDER
rm -rf arm-trusted-firmware
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware
cd arm-trusted-firmware
make -j 48 PLAT=agilex5 bl31 
cd ..
```

The following file is created:

* `$TOP_FOLDER/arm-trusted-firmware/build/agilex5/release/bl31.bin`



<h4>Build U-Boot</h4>



```bash
cd $TOP_FOLDER
rm -rf u-boot-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/u-boot-socfpga
cd u-boot-socfpga 
# enable dwarf4 debug info, for compatibility with arm ds
sed -i 's/PLATFORM_CPPFLAGS += -D__ARM__/PLATFORM_CPPFLAGS += -D__ARM__ -gdwarf-4/g' arch/arm/config.mk
# only boot from SD, do not try QSPI and NAND
sed -i 's/u-boot,spl-boot-order.*/u-boot\,spl-boot-order = \&mmc;/g' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# disable NAND in the device tree
sed -i '/&nand {/!b;n;c\\tstatus = "disabled";' arch/arm/dts/socfpga_agilex5_socdk-u-boot.dtsi
# swap gmac0 and gmac2
sed -i '/&gmac2/ { N; s/status = "okay"/status = "disabled"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
sed -i '/&gmac0/ { N; s/status = "disabled"/status = "okay"/; }' arch/arm/dts/socfpga_agilex5_socdk.dts
# link to atf
ln -s ../arm-trusted-firmware/build/agilex5/release/bl31.bin 
# create configuration custom file. 
cat << EOF > config-fragment
# use Image instead of kernel.itb
CONFIG_BOOTFILE="Image"
# disable NAND/UBI related settings from defconfig. 
CONFIG_NAND_BOOT=n
CONFIG_SPL_NAND_SUPPORT=n
CONFIG_CMD_NAND_TRIMFFS=n
CONFIG_CMD_NAND_LOCK_UNLOCK=n
CONFIG_NAND_DENALI_DT=n
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=n
CONFIG_SPL_NAND_FRAMEWORK=n
CONFIG_CMD_NAND=n
CONFIG_MTD_RAW_NAND=n
CONFIG_CMD_UBI=n
CONFIG_CMD_UBIFS=n
CONFIG_MTD_UBI=n
CONFIG_ENV_IS_IN_UBI=n
CONFIG_UBI_SILENCE_MSG=n
CONFIG_UBIFS_SILENCE_MSG=n
# disable distroboot and use specific boot command. 
CONFIG_DISTRO_DEFAULTS=n
CONFIG_HUSH_PARSER=y
CONFIG_SYS_PROMPT_HUSH_PS2="> "
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="load mmc 0:1 \${loadaddr} ghrd.core.rbf; fpga load 0 \${loadaddr} \${filesize};bridge enable; mmc rescan; fatload mmc 0:1 82000000 Image;fatload mmc 0:1 86000000 socfpga_agilex5_socdk_debug.dtb;setenv bootargs console=ttyS0,115200 root=\${mmcroot} rw rootwait;booti 0x82000000 - 0x86000000"
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
CONFIG_DOS_PARTITION=y
CONFIG_SPL_DOS_PARTITION=y
CONFIG_CMD_PART=y
CONFIG_SPL_CRC32=y
CONFIG_LZO=y
CONFIG_CMD_DHCP=y
# enable more QSPI flash manufacturers
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_ISSI=y
EOF
# build U-Boot
make clean && make mrproper
make socfpga_agilex5_defconfig 
# use created custom configuration file to merge with the default configuration obtained in .config file. 
./scripts/kconfig/merge_config.sh -O . -m .config config-fragment
make -j 64
cd ..
```

The following files are created:

* `$TOP_FOLDER/u-boot-socfpga/u-boot.itb`
* `$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex`


<h4>Build QSPI Image</h4>



```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.jic \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }} \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o mode=ASX4 \
-o hps=1

```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.jic`


<h4>Build HPS RBF</h4>

This is an optional step, in which you can build an HPS RBF file, which can be used to configure the HPS through JTAG instead of QSPI though the JIC file.


```bash
cd $TOP_FOLDER
quartus_pfg -c agilex5_soc_devkit_sed_a55/output_files/baseline_a55.sof ghrd.rbf \
-o hps_path=$TOP_FOLDER/u-boot-socfpga/spl/u-boot-spl-dtb.hex \
-o hps=1
```

The following file is created:

* `$TOP_FOLDER/ghrd.hps.rbf



<h4>Build Linux</h4>



```bash
cd $TOP_FOLDER
rm -rf linux-socfpga
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga
cd linux-socfpga
make defconfig 
make -j 64 Image && make intel/socfpga_agilex5_socdk_debug.dtb

```

The following files are created:

* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_debug.dtb`

* `$TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image`



<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```





The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga/module_install_dir`

<h4>Build Rootfs</h4>



```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```

The following file is created:

* `$TOP_FOLDER/buildroot/output/images/rootfs.tar.gz`



<h4>Create SD Card Image</h4>



```bash
cd $TOP_FOLDER
sudo rm -rf sd_card && mkdir sd_card && cd sd_card
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py
mkdir fatfs &&  cd fatfs
cp $TOP_FOLDER/ghrd.core.rbf .
cp $TOP_FOLDER/u-boot-socfpga/u-boot.itb .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/Image .
cp $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_debug.dtb .
cd ..
mkdir rootfs && cd rootfs
sudo tar xf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
sudo cp -r $TOP_FOLDER/linux-socfpga/module_install_dir/lib/modules lib/
# Needed to mount debugfs to get available /sys/kernel/debug features
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
sudo python3 make_sdimage_p3.py -f \
-P fatfs/*,num=1,format=fat32,size=64M \
-P rootfs/*,num=2,format=ext3,size=448M \
-s 512M \
-n sdcard.img
cd ..
```

The following file is created:

* `$TOP_FOLDER/sd_card/sdcard.img`


<h4>Write SD Card</h4>

Write the SD card image `sd_card/sdcard.img` to the micro SD card using the included USB writer:

- On Linux, use the `dd` utility as shown next:
```bash
	# Determine the device asociated with the SD card on the host computer.	
	cat /proc/partitions
	# This will return for example /dev/sdx
	# Use dd to write the image in the corresponding device
	sudo dd if=sdcard.img of=/dev/sdx bs=1M
	# Flush the changes to the SD card
	sync
```
- On Windows, use the Win32DiskImager program, available at [https://win32diskimager.org/](https://win32diskimager.org/). Write the image as shown in the next figure:
![](images/win32diskimager.png) 

<h4>Write QSPI Flash</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to JTAG: OFF-OFF-OFF-OFF

3\. Power up the board

4\. Write JIC image to QSPI:

```bash
cd $TOP_FOLDER
jtagconfig --setparam 1 JtagClock 16M
quartus_pgm -c 1 -m jtag -o "pvi;ghrd.hps.jic"
```

<h4>Boot Linux</h4>

1\. Power down board

2\. Set MSEL dipswitch SW27 to ASX4 (QSPi): OFF-ON-ON-OFF

3\. Power up the board

4\. Wait for Linux to boot, use `root` as user name, and no password wil be requested.



## Direct ATF to Linux Boot on HPS Enablement Board

Starting from 24.3.1 release, the Agilex™ 5 device is provided with the support of direct booting from ATF to Linux. In this boot flow, ATF acts as a First Stage Bootloader (BL2) and also as a Secure Monitor (BL31). BL2 is also in charge of loading and launching Linux OS, so U-Boot is not used in this boot flow.

   ![](images/ATF_Linux_bootflow.svg) 

In this boot flow, the BL2 (FSBL) is included in the bitstream together with the SDM FW and Quartus design (first phase only in HPS boot first mode). When booting from QSPI, this bitstream is stored in the QSPI memory. In this boot flow, the BL31 (Secure Monitor) is packed with the Linux kernel and device tree into a FIP format image. This format provides to ATF the information about the components included in the image in a partition header. The resulting FIP image is added to the final flash image used to boot from (QSPI, SDCard, NAND or eMMC). 

When creating the flash image, it's necessary to provide the location in where ATF expects to find the FIP image (fip.bin). This is hardcoded in the ATF code (**plat/altera/soc/common/include/platform_def.h**) for each one of the flash devices in which this boot flow is supported as indicated in the next table:

| Flash Device | Definition | Location in Flash device |
| :-- | :-- | :-- | 
| QSPI | PLAT_QSPI_DATA_BASE | 0x3C00000 |
| SDCard | PLAT_SDMMC_DATA_BASE | 0x0 |
| eMMC | PLAT_SDMMC_DATA_BASE | 0x0 |
| NAND | PLAT_NAND_DATA_BASE | 0x0200000 |

The following sections provide instructions about how to generate the binaries to exercise this boot flow booting from different boot sources.  The instructions provided to build the binaries to boot form any flash device are expected to be executed togheter becuase therre are some dependencies among them. In all the cases the environment set up is needed. For dependencies, check at the beggining of each one of the sections.



### Boot from SD Card

Here we provide all the steps needed to create the binaries that allow you to exercise the ATF to Linux boot flow from a SD Card device. This includes building the Quartus design, ATF (BL2, BL31), Linux file system, and Linux. These are some notes about the build instructions:

* Exercise the HPS boot first flow.
* When building ATF, we indicate the device used to boot from. We also indicate the SDRAM memory locations where the Linux kernel image and device tree will be loaded and launched from. In this boot flow, Linux is referred to as BL33.
* The FIP image (fip.bin) is created using the ATF fiptool, indicating the binaries that integrate this image.
* The SD Card created will include 2 partitions. One in which the fip.bin file is located (raw format and type A2) and the other for the file system (ext3 format).
* If wanted to perform FPGA configuration (2nd phase) from Linux create overlay.dtb as indicated in [Reconfiguring Core Fabric from Linux](#reconfiguring-core-fabric-from-linux) section.

   ![](images/ATF_Linux_Image_SDCard.jpg) 

<h4>Toolchain Setup (ATF-To-Linux)</h4>




```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.atf2linux_sd_qspi
mkdir ${{ env.RECIPE_PREFIX }}_boot.atf2linux_sd_qspi && cd ${{ env.RECIPE_PREFIX }}_boot.atf2linux_sd_qspi
export TOP_FOLDER=`pwd`
```

Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```





<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55_sdqspi && mkdir agilex5_soc_devkit_sed_a55_sdqspi && cd agilex5_soc_devkit_sed_a55_sdqspi
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
unzip ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
rm -f ${{ env.DEVKIT_BASE_DESIGN }}-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```



The following file is created:

* $TOP_FOLDER/agilex5_soc_devkit_sed_a55_sdqspi/output_files/baseline_a55.sof



<h4>Build Arm Trusted Firmware</h4>




```bash
cd $TOP_FOLDER
rm -rf arm-trusted-firmware-sdcard
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware arm-trusted-firmware-sdcard
cd arm-trusted-firmware-sdcard
make realclean
# Setting Bootsource as SDMMC
make bl2 bl31 PLAT=agilex5 fiptool ARM_LINUX_KERNEL_AS_BL33=1  PRELOADED_BL33_BASE=0x82000000 ARM_PRELOADED_DTB_BASE=0x90000000 SOCFPGA_BOOT_SOURCE_SDMMC=1
cd ..
```



The following files are created:

* $TOP_FOLDER/arm-trusted-firmware-sdcard/build/agilex5/release/bl2.bin
* $TOP_FOLDER/arm-trusted-firmware-sdcard/build/agilex5/release/bl31.bin

<h4>Build Linux</h4>




```bash
cd $TOP_FOLDER
rm -rf linux-socfpga-sdcard
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga linux-socfpga-sdcard
cd linux-socfpga-sdcard

cat << EOF > config-fragment-agilex5
# Enable DHCP 
CONFIG_IP_PNP_DHCP=y
# enable kernel debugging with RiscFree
CONFIG_DEBUG_INFO=y
CONFIG_GDB_SCRIPTS=y
CONFIG_INITRAMFS_ROOT_UID=0
CONFIG_INITRAMFS_ROOT_GID=0
CONFIG_INITRAMFS_COMPRESSION_GZIP=y

# Include these configs if wanted to perform fpga reconfiguration using overlays (enable device tree overlays and fpga bridges)
# Taken from SoC Fabric Configuration from Linux Example for the Agilex™ 7 FPGA F-Series Transceiver-SoC Development Kit (P-Tiles & E-Tile) page
CONFIG_OF_RESOLVE=y
CONFIG_OF_OVERLAY=y
CONFIG_OF_CONFIGFS=y
CONFIG_FPGA_MGR_STRATIX10_SOC=y
CONFIG_FPGA_BRIDGE=y
CONFIG_FPGA_REGION=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_ALTERA_SYSID=y

# Needed for netwrok connectivity
CONFIG_MARVELL_PHY=y
EOF

make clean && make mrproper
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5

make oldconfig
make -j 64 Image dtbs
```




The following files are created:

* $TOP_FOLDER/linux-socfpga-sdcard/arch/arm64/boot/Image
* $TOP_FOLDER/linux-socfpga-sdcard/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_sdmmc_atfboot.dtb



<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga-sdcard
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```





The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga-sdcard/module_install_dir`


<h4>Build Rootfs</h4>





```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_ROOTFS_JFFS2=y
BR2_TARGET_ROOTFS_JFFS2_CUSTOM=y
BR2_TARGET_ROOTFS_JFFS2_CUSTOM_EBSIZE=0x10000
BR2_TARGET_ROOTFS_JFFS2_EBSIZE=0x10000
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```



The following files are created:

* $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
* $TOP_FOLDER/buildroot/output/images/rootfs.jffs2

<h4>Build QSPI Image</h4>




```bash
cd $TOP_FOLDER
rm -rf jic_sdcard
mkdir jic_sdcard && cd jic_sdcard
# Convert fsbl
aarch64-none-linux-gnu-objcopy -v -I binary -O ihex --change-addresses 0x00000000 $TOP_FOLDER/arm-trusted-firmware-sdcard/build/agilex5/release/bl2.bin fsbl.hex
ln -s $TOP_FOLDER/agilex5_soc_devkit_sed_a55_sdqspi/output_files/baseline_a55.sof baseline_a55.sof
# Create .jic file
quartus_pfg -c baseline_a55.sof \
design_atf.jic \
-o hps_path=fsbl.hex \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }}  \
-o mode=ASX4 \
-o hps=1
```



The following files are created:

* $TOP_FOLDER/jic_sdcard/design_atf.hps.jic
* $TOP_FOLDER/jic_sdcard/design_atf.core.rbf

<h4>Build SD Card Image</h4>



```bash
cd $TOP_FOLDER
sudo rm -rf sd_card
mkdir sd_card && cd sd_card
## Create FIP image
$TOP_FOLDER/arm-trusted-firmware-sdcard/build/agilex5/release/tools/fiptool/fiptool create \
--soc-fw $TOP_FOLDER/arm-trusted-firmware-sdcard/build/agilex5/release/bl31.bin \
--nt-fw $TOP_FOLDER/linux-socfpga-sdcard/arch/arm64/boot/Image \
--nt-fw-config $TOP_FOLDER/linux-socfpga-sdcard/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_sdmmc_atfboot.dtb fip.bin

# Build now the SDCard
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py
# remove mkfs.fat parameter which has some issues on Ubuntu 22.04
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py
mkdir rootfs && cd rootfs
sudo tar -xf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
sudo cp $TOP_FOLDER/jic_sdcard/design_atf.core.rbf root/
sudo cp -r $TOP_FOLDER/linux-socfpga-sdcard/module_install_dir/lib/modules lib/
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
sudo python3 make_sdimage_p3.py -f \
-P fip.bin,num=1,format=raw,size=64M,type=a2 \
-P rootfs/*,num=2,format=ext3,size=448M \
-s 512M -n sdimage_atf.img

```



The following file is created:

* $TOP_FOLDER/sd_card/sdimage_atf.img

You can exercise ATF to Linux boot flow from SD Card using the following binaries generated:

* $TOP_FOLDER/sd_card/sdimage_atf.img
* $TOP_FOLDER/jic_sdcard/design_atf.hps.jic

When booting with the binaries generated, this is the log that you will see. This is the log is just a refenrece and captured by the time the page was created and in the future the versions in the components may change.

```
NOTICE:  DDR: Reset type is 'Power-On'
NOTICE:  IOSSM: Calibration success status check...
NOTICE:  IOSSM: All EMIF instances within the IO96 have calibrated successfully!
NOTICE:  DDR: Calibration success
NOTICE:  DDR: DDR size configured is (2048 MiB)
NOTICE:  DDR: Mismatch with hardware size (8192 MiB).
NOTICE:  ###DDR:init success###
NOTICE:  SOCFPGA: SDMMC boot
NOTICE:  BL2: v2.11.1(release):QPDS24.1STD_REL_GSRD_PR-dirty
NOTICE:  BL2: Built : 11:05:13, Mar 25 2025
NOTICE:  BL2: Booting BL31
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  BL31: v2.11.1(release):QPDS24.1STD_REL_GSRD_PR-dirty
NOTICE:  BL31: Built : 11:05:18, Mar 25 2025
NOTICE:  BL31: Initializing runtime services
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.6.51-g7dddbad0a3a7-dirty (rolando@rolando3-linux-lab) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Mon Mar 31 17:31:03 CDT 2025
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 SoCDK
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] earlycon: uart0 at MMIO32 0x0000000010c02000 (options '115200n8')
[    0.000000] printk: bootconsole [uart0] enabled
:
[    0.000000] Kernel command line: console=ttys0,115200 earlycon panic=-1 root=/dev/mmcblk0p2 rw rootwait
:
[    8.026580] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[    8.034175] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    8.043140] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[    8.050111] socfpga-dwmac 10830000.ethernet eth0: FPE workqueue start
[    8.056545] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii link mode
[   12.156912] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
[   18.401711] dw-apb-uart 10c02000.serial: failed to request DMA

agilex5 login: root
root@agilex5:~# 

```

### Boot from QSPI

This section provides instructions to build binaries to exercise ATF to Linux direct boot flow booting from a QSPI device.

**NOTE:** This section depends on some steps from the [ATF to Linux from SD Card](#atf-to-linux-from-sd-card) section. So, to build the binaries in this section, the instructions in the following sections need to be executed earlier:

* [Toolchain Setup (ATF-To-Linux)](#toolchain-setup-atf-to-linux)
* [Build Quartus Design SD_QSPI (ATF-To-Linux)](#build-quartus-design-sd_qspi-atf-to-linux)
* [Build Linux File System  (ATF-To-Linux)](#build-linux-file-system-atf-to-linux)

ATF requires to be rebuilt to enable booting from QSPI by setting **SOCFPGA_BOOT_SOURCE_QSPI** to '1'. Linux also need to be rebuild since this time we are including a JFFS2 file system and since booting from QSPI we need to change some parameters in the device tree. The FIP image is created in the same way but this time the FIP image is put into the QSPI image using a specific .pfg file. In this .pfg file, we are indicating that the fip file will be located at **0x3C00000** location in the QSPI since this is also indicated by the **PLAT_QSPI_DATA_BASE** definition in the ATF.

   ![](images/ATF_Linux_Image_QSPI.jpg) 

<h4>Build Arm Trusted Firmware</h4>




```bash
cd $TOP_FOLDER
# Building ATF
rm -rf arm-trusted-firmware-qspi
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware arm-trusted-firmware-qspi
cd arm-trusted-firmware-qspi

make realclean
# Setting Bootsource as QSPI
make bl2 bl31 PLAT=agilex5 fiptool ARM_LINUX_KERNEL_AS_BL33=1  PRELOADED_BL33_BASE=0x82000000 ARM_PRELOADED_DTB_BASE=0x90000000 SOCFPGA_BOOT_SOURCE_QSPI=1
cd ..
```



The following files are created:

* $TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/bl2.bin 
* $TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/bl31.bin
* $TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/tools/fiptool/fiptool

<h4>Build Linux</h4>




```bash
cd $TOP_FOLDER
rm -rf linux-socfpga-qspi
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga linux-socfpga-qspi
cd linux-socfpga-qspi

## Modify QSPI clock frequency to 50 MHz to match ATF and modify the QSPI partitions ranges to fit the current images
sed -i  's/spi-max-frequency = <100000000>;/spi-max-frequency = <50000000>;/g' arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dts

## Adjust the partitions so the commponents in QSPI can fit
sed -i  's/reg = <0x0 0x04200000>;/reg = <0x0 0x07000000>;/g' arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dts
sed -i  's/root: partition@4200000/root: partition@7000000/g' arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dts
sed -i  's/reg = <0x04200000 0x0be00000>/reg = <0x07000000 0x09000000>/g' arch/arm64/boot/dts/intel/socfpga_agilex5_socdk.dts

cat << EOF > config-fragment-agilex5
# Enable DHCP 
CONFIG_IP_PNP_DHCP=y
# enable kernel debugging with RiscFree
CONFIG_DEBUG_INFO=y
CONFIG_GDB_SCRIPTS=y
CONFIG_INITRAMFS_ROOT_UID=0
CONFIG_INITRAMFS_ROOT_GID=0
CONFIG_INITRAMFS_COMPRESSION_GZIP=y

# Include these configs if wanted to perform fpga reconfiguration using overlays (enable device tree overlays and fpga bridges)
# Taken from SoC Fabric Configuration from Linux Example for the Agilex™ 7 FPGA F-Series Transceiver-SoC Development Kit (P-Tiles & E-Tile) page
CONFIG_OF_RESOLVE=y
CONFIG_OF_OVERLAY=y
CONFIG_OF_CONFIGFS=y
CONFIG_FPGA_MGR_STRATIX10_SOC=y
CONFIG_FPGA_BRIDGE=y
CONFIG_FPGA_REGION=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_ALTERA_SYSID=y
# Enabling JFFS2 File system
CONFIG_JFFS2_FS=y
# WA: Needed from 26.1.1 on for ES-14728 Won't be fixed
# See https://community.altera.com/kb/knowledge-base/why-does-linux-fail-to-access-qspi-flash-components-across-all-supported-devices/356427
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS=n
# Needed for netwrok connectivity
CONFIG_MARVELL_PHY=y
EOF

make clean && make mrproper
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5

make oldconfig
make -j 64 Image dtbs
```




The output files from this stage are:

* $TOP_FOLDER/linux-socfpga-qspi/arch/arm64/boot/Image
* $TOP_FOLDER/linux-socfpga-qspi/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_qspi_atfboot.dtb

<h4>Buid QSPI Image</h4>



```bash
cd $TOP_FOLDER
rm -rf jic_qspi
mkdir jic_qspi && cd jic_qspi

## Create .pfg to create the .jic
cat << EOF > qspi_flash_image_agilex5_boot.pfg
<pfg version="1">
  <settings custom_db_dir="./" mode="ASX4"/>
  <output_files>
      <output_file name="flash_image_atf_qspi" directory="." type="JIC">
          <file_options/>
          <secondary_file type="MAP" name="flash_image_atf_qspi_jic">
              <file_options/>
          </secondary_file>
          <secondary_file type="SEC_RPD" name="flash_image_atf_qspi_jic">
              <file_options bitswap="1"/>
          </secondary_file>
          <flash_device_id>Flash_Device_1</flash_device_id>
      </output_file>
  </output_files>
  <bitstreams>
      <bitstream id="Bitstream_1">
          <path hps_path="./fsbl.hex">./baseline_a55.sof</path>
      </bitstream>
  </bitstreams>
  <raw_files>
      <raw_file bitswap="1" type="RBF" id="Raw_File_1">fip.bin</raw_file>
      <raw_file bitswap="1" type="RBF" id="Raw_File_2">rootfs.bin</raw_file>
  </raw_files>
  <flash_devices>
      <flash_device type="MT25QU02G" id="Flash_Device_1">
          <partition reserved="1" fixed_s_addr="1" s_addr="0x00000000" e_addr="0x001FFFFF" fixed_e_addr="1" id="BOOT_INFO" size="0"/>
          <partition reserved="0" fixed_s_addr="0" s_addr="auto" e_addr="auto" fixed_e_addr="0" id="P1" size="0"/>
          <partition reserved="0" fixed_s_addr="0" s_addr="0x03C00000" e_addr="auto" fixed_e_addr="0" id="fip" size="0"/>
          <partition reserved="0" fixed_s_addr="0" s_addr="0x07000000" e_addr="auto" fixed_e_addr="0" id="Rootfs" size="0"/>
      </flash_device>
      <flash_loader>${{ env.DEVKIT_DEVICE_OPN }}</flash_loader>
  </flash_devices>
  <assignments>
      <assignment page="0" partition_id="P1">
          <bitstream_id>Bitstream_1</bitstream_id>
      </assignment>
      <assignment page="0" partition_id="fip">
          <raw_file_id>Raw_File_1</raw_file_id>
      </assignment>
      <assignment page="0" partition_id="Rootfs">
          <raw_file_id>Raw_File_2</raw_file_id>
      </assignment>
  </assignments>
</pfg>
EOF

# Convert bl2.bin
aarch64-none-linux-gnu-objcopy -v -I binary -O ihex --change-addresses 0x00000000 $TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/bl2.bin fsbl.hex

# Build FIP Image  
$TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/tools/fiptool/fiptool create \
--soc-fw $TOP_FOLDER/arm-trusted-firmware-qspi/build/agilex5/release/bl31.bin \
--nt-fw $TOP_FOLDER/linux-socfpga-qspi/arch/arm64/boot/Image \
--nt-fw-config $TOP_FOLDER/linux-socfpga-qspi/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_qspi_atfboot.dtb fip.bin

# Create the jic file
ln -s $TOP_FOLDER/agilex5_soc_devkit_sed_a55_sdqspi/output_files/baseline_a55.sof baseline_a55.sof
ln -s $TOP_FOLDER/buildroot/output/images/rootfs.jffs2 rootfs.bin
quartus_pfg -c qspi_flash_image_agilex5_boot.pfg

```



After building, you can use the following binary to exercise the ATF to Linux boot flow booting from QSPI:

* $TOP_FOLDER/jic_qspi/flash_image_atf_qspi.jic



When booting with the binaries generated, this is the log that you will see. This is the log is just a refenrece and captured by the time the page was created and in the future the versions in the components may change.

```
NOTICE:  DDR: Reset type is 'Power-On'
NOTICE:  IOSSM: Calibration success status check...
NOTICE:  IOSSM: All EMIF instances within the IO96 have calibrated successfully!
NOTICE:  DDR: Calibration success
NOTICE:  ###DDR:init success###
NOTICE:  SOCFPGA: QSPI boot
NOTICE:  BL2: v2.11.1(release):QPDS24.1STD_REL_GSRD_PR-dirty
NOTICE:  BL2: Built : 13:04:50, Mar 25 2025
NOTICE:  BL2: Booting BL31
NOTICE:  SOCFPGA: Boot Core = 0
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  BL31: v2.11.1(release):QPDS24.1STD_REL_GSRD_PR-dirty
NOTICE:  BL31: Built : 13:04:57, Mar 25 2025
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.6.51-g7dddbad0a3a7-dirty (rolando@rolando3-linux-lab) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Mon Mar 31 17:55:55 CDT 2025
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 SoCDK
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] earlycon: uart0 at MMIO32 0x0000000010c02000 (options '115200n8')
[    0.000000] printk: bootconsole [uart0] enabled
:
[    0.000000] Kernel command line: console=ttys0,115200 earlycon panic=-1 root=/dev/mtdblock1 rw rootfstype=jffs2 rootwait
:
[    5.420883] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:00] driver [Generic PHY] (irq=POLL)
[    5.430051] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[    5.437626] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    5.446552] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[    5.453515] socfpga-dwmac 10830000.ethernet eth0: FPE workqueue start
[    5.459947] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii link mode
[    9.565492] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
[   15.047704] dw-apb-uart 10c02000.serial: failed to request DMA


agilex5 login: root
root@agilex5:~# 

```

**NOTE: ** In case you need a service from **/sys/kernel/debug** in Linux, you need to manually mount **debugfs**  with the following command:

```
mount -t debugfs none /sys/kernel/debug/
```





### Boot from eMMC

This section provides instructions to build binaries to exercise ATF to Linux direct boot flow booting from a eMMC card.

The Quartus design must be re-built as this time it's required a Quartus design specific to boot from eMMC.  ATF also requires to be rebuilt to enable booting from eMMC by setting SOCFPGA_BOOT_SOURCE_SDMMC to '1' and setting MMC_DEVICE_TYPE to '0' (eMMC used instead of SD Card). The FIP image and the eMMC image are created in the same way than for the SD Card use case.

   ![](images/ATF_Linux_Image_eMMC.jpg) 

<h4>Toolchain Setup (ATF-To-Linux)</h4>




```bash
sudo rm -rf ${{ env.RECIPE_PREFIX }}_boot.atf2linux_emmc
mkdir ${{ env.RECIPE_PREFIX }}_boot.atf2linux_emmc && cd ${{ env.RECIPE_PREFIX }}_boot.atf2linux_emmc
export TOP_FOLDER=`pwd`
```

Download the compiler toolchain, add it to the PATH variable, to be used by the GHRD makefile to build the HPS Debug FSBL:


```bash
cd $TOP_FOLDER
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/\
arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar xf arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
rm -f arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
export PATH=`pwd`/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

Enable Quartus tools to be called from command line:


```bash
source ~/altera_pro/26.3/qinit.sh
```






<h4>Build Quartus Design</h4>




```bash
cd $TOP_FOLDER
rm -rf agilex5_soc_devkit_sed_a55_emmc && mkdir agilex5_soc_devkit_sed_a55_emmc && cd agilex5_soc_devkit_sed_a55_emmc
wget https://github.com/altera-fpga/agilex5-ed-hps-baseline/releases/download/QPDS26.3_REL_BASELINE_PR/${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
unzip ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
rm -f ${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip
make baseline_a55-build
pushd software/hps_debug && ./build.sh && popd
quartus_pfg -c output_files/baseline_a55.sof \
  output_files/baseline_a55_hps_debug.sof \
  -o hps_path=software/hps_debug/hps_wipe.ihex
cd ..
```



The following file is created:

* $TOP_FOLDER/agilex5_soc_devkit_sed_a55_emmc/output_files/baseline_a55.sof

**NOTE:** In this example we build the Quartus design using **${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip** which uses one of the **a55** cores (core 0) as the **boot core** . You can also start with the **${{ env.DEVKIT_PREFIX }}-${{ env.DEVKIT_ID }}-emmc-baseline-a55.zip** to use one of the **a76** cores (core 2) as the **boot core**. In that case, the **make baseline_a76-build** command would be required to build the Quartus design producing the **baseline_a76.sof** file. 




<h4>Build Arm Trusted Firmware</h4>




```bash
cd $TOP_FOLDER
# Building ATF
rm -rf arm-trusted-firmware-emmc
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/arm-trusted-firmware arm-trusted-firmware-emmc
cd arm-trusted-firmware-emmc
# Indicate that we will boot from eMMC instead of SDCard
sed -i 's/\#define MMC_DEVICE_TYPE.*/\#define MMC_DEVICE_TYPE						0  \/\* MMC = 0, SD = 1 \*\//g' plat/intel/soc/agilex5/include/socfpga_plat_def.h
make realclean
# Setting Bootsource as SDMMC
make bl2 bl31 PLAT=agilex5 fiptool  ARM_LINUX_KERNEL_AS_BL33=1  PRELOADED_BL33_BASE=0x82000000 ARM_PRELOADED_DTB_BASE=0x90000000 SOCFPGA_BOOT_SOURCE_SDMMC=1
cd ..

```



The following files are created:

* $TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/bl2.bin 
* $TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/bl31.bin
* $TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/tools/fiptool/fiptool

<h4>Build Linux</h4>




```bash
cd $TOP_FOLDER
rm -rf linux-socfpga-emmc
git clone -b QPDS26.3_REL_BASELINE_PR https://github.com/altera-fpga/linux-socfpga linux-socfpga-emmc
cd linux-socfpga-emmc


cat << EOF > config-fragment-agilex5
# Enable DHCP 
CONFIG_IP_PNP_DHCP=y
# enable kernel debugging with RiscFree
CONFIG_DEBUG_INFO=y
CONFIG_GDB_SCRIPTS=y
CONFIG_INITRAMFS_ROOT_UID=0
CONFIG_INITRAMFS_ROOT_GID=0
CONFIG_INITRAMFS_COMPRESSION_GZIP=y

# Include these configs if wanted to perform fpga reconfiguration using overlays (enable device tree overlays and fpga bridges)
# Taken from SoC Fabric Configuration from Linux Example for the Agilex™ 7 FPGA F-Series Transceiver-SoC Development Kit (P-Tiles & E-Tile) page
CONFIG_OF_RESOLVE=y
CONFIG_OF_OVERLAY=y
CONFIG_OF_CONFIGFS=y
CONFIG_FPGA_MGR_STRATIX10_SOC=y
CONFIG_FPGA_BRIDGE=y
CONFIG_FPGA_REGION=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_ALTERA_SYSID=y

# Needed for netwrok connectivity
CONFIG_MARVELL_PHY=y
EOF

make clean && make mrproper
make defconfig
# Apply custom Configs in file
./scripts/kconfig/merge_config.sh -O ./ ./.config ./config-fragment-agilex5

make oldconfig
make -j 64 Image dtbs
```




The output files from this stage are:

* $TOP_FOLDER/linux-socfpga-emmc/arch/arm64/boot/Image
* $TOP_FOLDER/linux-socfpga-emmc/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_emmc_atfboot.dtb

<h4>Build Linux Kernel Modules</h4>

This is an optional step that should be executed in case that you need the kernel drivers module (.ko files) available in your Linux file system, so these could be loaded using the **modprobe** or **insmod** commands. These modules will be found under the **/lib/modules** directory in Linux (these are copied there when creating the sdcard/emmc image).




```bash
# Build and install the Kernel modules
cd $TOP_FOLDER/linux-socfpga-emmc
make -j 32 modules
rm -rf module_install_dir && mkdir module_install_dir
make -j 32 modules_install INSTALL_MOD_PATH=`pwd`/module_install_dir
```





The built modules are created under the following directory:

* `$TOP_FOLDER/linux-socfpga-emmc/module_install_dir`

<h4>Build QSPI Image</h4>




```bash
cd $TOP_FOLDER
rm -rf jic_emmc
mkdir jic_emmc && cd jic_emmc
# Convert fsbl
aarch64-none-linux-gnu-objcopy -v -I binary -O ihex --change-addresses 0x00000000 $TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/bl2.bin fsbl.hex
ln -s $TOP_FOLDER/agilex5_soc_devkit_sed_a55_emmc/output_files/baseline_a55.sof baseline_a55.sof
# Create .jic file
quartus_pfg -c baseline_a55.sof \
emmc_atf.jic \
-o hps_path=fsbl.hex \
-o device=MT25QU128 \
-o flash_loader=${{ env.DEVKIT_DEVICE_OPN }}  \
-o mode=ASX4 \
-o hps=1
```



The following files are created:

* $TOP_FOLDER/jic_emmc/emmc_atf.hps.jic
* $TOP_FOLDER/jic_emmc/emmc_atf.core.rbf

<h4>Build Rootfs</h4>





```bash
cd $TOP_FOLDER 
rm -rf buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2026.08
mkdir -p overlay/etc/profile.d/
# Use regular prompt used in our devices root@<device>:~# instead of only #
echo "export PS1='\\u@\\h:\\w\\$ '" >> overlay/etc/profile.d/prompt.sh
# Adding applications that we normally need
cat > configs/agilex5_defconfig <<EOT
BR2_aarch64=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_KERNEL_HEADERS_6_12=y
BR2_PACKAGE_HOST_GDB=y
BR2_GDB_VERSION_17=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_DROPBEAR=y
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_HOSTNAME="agilex5"
BR2_ROOTFS_OVERLAY="overlay"
EOT
make agilex5_defconfig
make -j 64
```



The following file is created:

* $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz

<h4>Build eMMC Image</h4>




```bash
cd $TOP_FOLDER
sudo rm -rf emmc_image
mkdir emmc_image && cd emmc_image
## Create FIP image
$TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/tools/fiptool/fiptool create \
--soc-fw $TOP_FOLDER/arm-trusted-firmware-emmc/build/agilex5/release/bl31.bin \
--nt-fw $TOP_FOLDER/linux-socfpga-emmc/arch/arm64/boot/Image \
--nt-fw-config $TOP_FOLDER/linux-socfpga-emmc/arch/arm64/boot/dts/intel/socfpga_agilex5_socdk_emmc_atfboot.dtb fip.bin

# Build now the SDCard
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py
# remove mkfs.fat parameter which has some issues on Ubuntu 22.04
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py
mkdir rootfs && cd rootfs
sudo tar -xf $TOP_FOLDER/buildroot/output/images/rootfs.tar.gz
sudo cp $TOP_FOLDER/jic_emmc/emmc_atf.core.rbf root/
sudo cp -r $TOP_FOLDER/linux-socfpga-emmc/module_install_dir/lib/modules lib/
cat << EOF > ../S99mountSysKrnDbg.sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-only

### BEGIN INIT INFO
# Provides: banner
# Required-Start:
# Required-Stop:
# Default-Start:     S
# Default-Stop:
### END INIT INFO
echo "Mounting debugfs..."
mount -t debugfs none /sys/kernel/debug/
EOF
sudo cp ../S99mountSysKrnDbg.sh etc/init.d/
sudo chmod +x etc/init.d/S99mountSysKrnDbg.sh
cd ..
sudo python3 make_sdimage_p3.py -f \
-P fip.bin,num=1,format=raw,size=64M,type=a2 \
-P rootfs/*,num=2,format=ext3,size=448M \
-s 512M -n emmc_atf.img
```



The following file is created:

* $TOP_FOLDER/emmc_image/emmc_atf.img



You can exercise ATF to Linux boot flow from SD Card using the following binaries generated:

* $TOP_FOLDER/emmc_image/emmc_atf.img
* $TOP_FOLDER/jic_emmc/emmc_atf.hps.jic

When booting with the binaries generated, this is the log that you will see. This is the log is just a refenrece and captured by the time the page was created and in the future the versions in the components may change.

```
NOTICE:  DDR: Reset type is 'Power-On'
NOTICE:  IOSSM: Calibration success status check...
NOTICE:  IOSSM: All EMIF instances within the IO96 have calibrated successfully!
NOTICE:  DDR: Calibration success
NOTICE:  DDR: ECC is enabled
NOTICE:  IOSSM: Memory initialized successfully on IO96B
NOTICE:  ###DDR:init success###
NOTICE:  DFI interface selected successfully to SDEMMC
NOTICE:  SOCFPGA: SDMMC boot
NOTICE:  BL2: v2.12.1(release):410b93702-dirty
NOTICE:  BL2: Built : 20:10:16, Jul 31 2025
NOTICE:  BL2: Booting BL31
NOTICE:  SOCFPGA: Boot Core = 0
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  SOCFPGA: Setting CLUSTERECTRL_EL1
NOTICE:  BL31: v2.12.1(release):410b93702-dirty
NOTICE:  BL31: Built : 20:10:21, Jul 31 2025
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.12.19-g7b497655d942-dirty (rolando@rolando3-linux-lab) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Thu Jul 31 19:25:32 CDT 2025
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 SoCDK
[    0.000000] efi: UEFI not found.
[    0.000000] earlycon: uart0 at MMIO32 0x0000000010c02000 (options '115200n8')
[    0.000000] printk: legacy bootconsole [uart0] enabled
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xffbf1bc0-0xffbf41ff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000ffffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] cma: Reserved 32 MiB at 0x00000000fba00000 on node -1
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 25 pages/cpu s61720 r8192 d32488 u102400
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=ttys0,115200 earlycon panic=-1 root=/dev/mmcblk0p2 rw rootwait
:
[    1.666798] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    1.682241] EXT4-fs (mmcblk0p2): mounted filesystem c3b5fe0a-760b-4d2d-89dc-022dc29cde2f r/w with ordered data mode. Quota mode: none.
[    1.694467] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    1.703706] devtmpfs: mounted
[    1.718302] Freeing unused kernel memory: 10496K
[    1.723362] Run /sbin/init as init process
[    2.063314] udevd[108]: starting version 3.2.14
[    3.807993] random: crng init done
[    3.849113] udevd[109]: starting eudev-3.2.14
[    4.124172] EXT4-fs (mmcblk0p2): re-mounted c3b5fe0a-760b-4d2d-89dc-022dc29cde2f r/w. Quota mode: none.
[    4.785687] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[    4.796266] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[    4.807002] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[    4.818280] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[    4.829721] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[    4.840131] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[    4.851595] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[    4.862012] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    5.044042] socfpga-dwmac 10810000.ethernet eth0: PHY [stmmac-0:00] driver [Marvell 88E1510] (irq=POLL)
[    5.054381] socfpga-dwmac 10810000.ethernet eth0: No Safety Features support found
[    5.062117] socfpga-dwmac 10810000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    5.071233] socfpga-dwmac 10810000.ethernet eth0: registered PTP clock
[    5.077845] socfpga-dwmac 10810000.ethernet eth0: configuring for phy/rgmii link mode
[    9.345961] socfpga-dwmac 10810000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
[   15.171626] dw-apb-uart 10c02000.serial: failed to request DMA

agilex5 login: 

```


## Reconfiguring Core Fabric from U-Boot
The HPS (Legacy and Baseline) System Example Design configures the FPGA core fabric only once by U-boot during the Linux launch using the **bootm** command. In the bootloaders build flow, the reconfiguration is done in the U-Boot Shell through the **fpga load** command.

**Important**: If the FPGA fabric is already configured and bridges are enabled, you must call the **bridge disable** command from U-Boot before issuing the **bootm** or **fpga load** commands to reconfigure the fabric. Only do this if you are using an **arm-trusted-firmware** version more recent than the following:

* v2.7.1 = [https://github.com/altera-fpga/arm-trusted-firmware/commit/0a5edaed853e0dc1e687706ccace8e844b2a8db7](https://github.com/altera-fpga/arm-trusted-firmware/commit/0a5edaed853e0dc1e687706ccace8e844b2a8db7)
* v2.8.0 = [https://github.com/altera-fpga/arm-trusted-firmware/commit/bf933536d4582d63d0e29434e807a641941f3937](https://github.com/altera-fpga/arm-trusted-firmware/commit/bf933536d4582d63d0e29434e807a641941f3937)


The example below shows the steps to perform FPGA configuration from the U-boot.

1\. First, write the sdcard.img into an SD card. (Rename the wic file to 'sdcard.img')<br>
2\. Copy the configuration bitstream, ghrd.core.rbf, into the same SD Card.<br>
3\. Insert the SD Card to the board, boot the board up, and enter the U-boot shell when prompted.<br>
4\. In U-boot shell, run the following commands in sequence to perform FPGA configuration:<br>

* fatload mmc 0:1 [address] [ghrd.core.rbf]<br>
* fpga load [device] [address] [file_size]<br>

5\. The message "FPGA reconfiguration OK!" will be printed out upon successful transaction.<br>


Here is an example for Agilex® 7 device, but the same steps apply for Stratix® 10, Agilex® 5, and Agilex® 3 SoC FPGA devices.

```bash
Hit any key to stop autoboot:  0 /// Hit any key at this point to enter the U-boot Shell ///

SOCFPGA_AGILEX #
SOCFPGA_AGILEX # fatload mmc 0:1 ${loadaddr} ghrd.core.rbf
2404352 bytes read in 116 ms (19.8 MiB/s)
SOCFPGA_AGILEX # fpga load 0 ${loadaddr} ${filesize}
…FPGA reconfiguration OK!
```

## Reconfiguring Core Fabric from Linux

Reconfiguration of FPGA Core Fabric can be implemented by using the Linux device tree overlay mechanism, it is a powerful and flexible mechanism to enable the customization of the device tree during in run-time.

**Note**:

* This feature is supported with Linux* kernel v4.9 LTSI and onwards. 
* The Linux* kernel for Stratix® and Agilex® SoC FPGA devices allow you to enable the programming of FPGA from within the OS.
* Refer to *Build Linux* for the prerequisite work.

To implement the FPGA reconfiguration at kernel level, the following changes must be made to the kernel source code:

1\. Create a new overlay file, use filename "overlay.dts" as example, and add the overlay information of the RBF file:

```bash
cd $TOP_FOLDER
vi linux-socfpga/arch/arm64/boot/dts/intel/overlay.dts

# Add the DTS file content:
==============================================================
/dts-v1/;
/plugin/;
/ {
	fragment@0 {
		target-path = "/soc/base_fpga_region";
		#address-cells = <2>;
		#size-cells = <2>;
		__overlay__ {
			#address-cells = <2>;
			#size-cells = <2>;

			firmware-name = "overlay.rbf";
			config-complete-timeout-us = <30000000>;
		};
	};
};
==============================================================
```

The explanation of the keywords:

<table class="extended-table">
  <tr>
    <th>Keyword</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td>fragment@0</td>
    <td>Node Name of the Overlay</td>
  </tr>
  <tr>
    <td>target-path</td>
    <td>Refers to base_fpga_region located in arch/arm64/boot/dts/intel/socfpga_agilex.dtsi. This will invoke the driver: drivers/fpga/of-fpga-region.c</td>
  </tr>
  <tr>
    <td>fragment@0 <br>#address-cells<br>#size-cells</td>
    <td>This specifies the number of cells (32-bit size) to be used for the child's address map. For overlays, this value must be set to avoid "default_addr_size" errors</td>
  </tr>
  <tr>
    <td>\_\_overlay__ <br>#address-cells<br>#size-cells</td>
    <td>These fields should match those in arch/arm64/boot/dts/intel/socfpga_agilex.dtsi</td>
  </tr>
  <tr>
    <td>firmware-name = "overlay.rbf"</td>
    <td>The fabric's file name</td>
  </tr>
  <tr>
    <td colspan="2"></td>
  </tr>
</table>


2\. Add the newly created overlay file **overlay.dtb** into the Makefile:

```bash
cd $TOP_FOLDER
vi linux-socfpga/arch/arm64/boot/dts/intel/Makefile

# Append to existing Makefile content, continue with ONE Device Tree Blob according to your device:
==============================================================
# Stratix® 10 SoC FPGA device:
dtb-$(CONFIG_ARCH_AGILEX) += socfpga_stratix10_socdk.dtb
dtb-$(CONFIG_ARCH_INTEL_SOCFPGA) += overlay.dtb

# Agilex® 7 SoC FPGA device:
dtb-$(CONFIG_ARCH_AGILEX) += socfpga_agilex_socdk.dtb
dtb-$(CONFIG_ARCH_INTEL_SOCFPGA) += overlay.dtb

# Agilex® 5 SoC FPGA device:
dtb-$(CONFIG_ARCH_AGILEX) += socfpga_agilex5_socdk.dtb
dtb-$(CONFIG_ARCH_INTEL_SOCFPGA) += overlay.dtb

# Agilex® 3 SoC FPGA device:
dtb-$(CONFIG_ARCH_AGILEX) += socfpga_agilex3_socdk.dtb
dtb-$(CONFIG_ARCH_INTEL_SOCFPGA) += overlay.dtb

==============================================================
```

3\. The commands to configure and build the Linux kernel are:

```bash
cd $TOP_FOLDER 
cd linux-socfpga
make clean && make mrproper
make defconfig
# enable device tree overlays and fpga bridges
./scripts/config --set-val CONFIG_INTEL_STRATIX10_SERVICE y
./scripts/config --set-val CONFIG_FPGA y
./scripts/config --set-val CONFIG_FPGA_BRIDGE y
./scripts/config --set-val CONFIG_FPGA_MGR_STRATIX10_SOC y
./scripts/config --set-val CONFIG_FPGA_REGION y
./scripts/config --set-val CONFIG_OF_FPGA_REGION y
./scripts/config --set-val CONFIG_FW_LOADER y
./scripts/config --set-val CONFIG_FW_LOADER_PAGED_BUF y
./scripts/config --set-val CONFIG_FW_LOADER_SYSFS y
./scripts/config --set-val CONFIG_FW_LOADER_USER_HELPER y

# Build the Linux kernel image, continue with ONE command according to your device:
# Stratix® 10 SoC FPGA device:
make -j 48 Image && make intel/socfpga_stratix10_socdk.dtb && make intel/overlay.dtb

# Agilex® 7 SoC FPGA device:
make -j 48 Image && make intel/socfpga_agilex_socdk.dtb && make intel/overlay.dtb

# Agilex® 5 SoC FPGA device:
make -j 48 Image && make intel/socfpga_agilex5_socdk.dtb && make intel/overlay.dtb

# Agilex® 3 SoC FPGA device:
make -j 48 Image && make intel/socfpga_agilex3_socdk.dtb && make intel/overlay.dtb
```

When you build the Linux* kernel for this feature, two <*.dtb> files are generated under $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/:

* socfpga_*DEVICE*_socdk.dtb --- The default *.dtb file used with the kernel image to boot the system.
* overlay.dtb --- The *.dtb file used to trigger FPGA configuration in OS.


4\. In your hardware design compilation output folder, rename the FPGA configuration file (.rbf) to "overlay.rbf". Then, copy both the **overlay.rbf** and the **overlay.dtb** files to the Root File System:

```bash
$ mkdir -p $TOP_FOLDER/sd_card/rootfs/lib/firmware

$ cd $TOP_FOLDER/linux-socfpga/arch/arm64/boot/dts/intel/
$ cp overlay.dtb $TOP_FOLDER/sd_card/rootfs/lib/firmware/

$ cd [GHRD_OUTPUT_DIR i.e. ghrd/output_files/]
$ mv <DEVICE_GHRD>.core.rbf overlay.rbf
# e.g. mv ghrd_a5ed065bb32ae5s.core.rbf overlay.rbf
$ cp overlay.rbf $TOP_FOLDER/sd_card/rootfs/lib/firmware/

# To create the SD Card Image:
cd $TOP_FOLDER/sd_card/

# Get the make_sdimage_p3.py
wget https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py

# remove mkfs.fat parameter which has some issues on Ubuntu 22.04
sed -i 's/\"\-F 32\",//g' make_sdimage_p3.py
chmod +x make_sdimage_p3.py

sudo python3 make_sdimage_p3.py -f \
-P fatfs/*,num=1,format=fat32,size=512M \
-P rootfs/*,num=2,format=ext3,size=512M \
-s 1024M \
-n sdcard.img
```

**Note**: Refer to *Create SD Card Image* for the full instructions.


5\. The changes above allow you to program the FPGA in Linux* by applying an overlay on the system. Next, you may boot your device to Linux.

```bash
# In the U-boot Shell, run the following commands to load the kernel image and boot to Linux. 
# This step is not required if your device boots to Linux automatically.
Hit any key to stop autoboot:  0 /// Hit any key at this point to enter the U-boot Shell ///

# Stratix® 10 SoC FPGA device:
mmc rescan
fatload mmc 0:1 01000000 Image
fatload mmc 0:1 08000000 socfpga_stratix10_socdk.dtb
setenv bootargs console=ttyS0,115200 root=${mmcroot} rw rootwait;
booti 0x01000000 - 0x08000000

# Agilex® 7 SoC FPGA device:
mmc rescan
fatload mmc 0:1 02000000 Image
fatload mmc 0:1 06000000 socfpga_agilex_socdk.dtb
setenv bootargs console=ttyS0,115200 root=${mmcroot} rw rootwait;
booti 0x02000000 - 0x06000000

# Agilex® 5 SoC FPGA device:
mmc rescan
fatload mmc 0:1 82000000 Image
fatload mmc 0:1 86000000 socfpga_agilex5_socdk.dtb
setenv bootargs console=ttyS0,115200 root=${mmcroot} rw rootwait;
booti 0x82000000 - 0x86000000

# Agilex® 3 SoC FPGA device:
mmc rescan
fatload mmc 0:1 82000000 Image
fatload mmc 0:1 86000000 socfpga_agilex3_socdk.dtb
setenv bootargs console=ttyS0,115200 root=${mmcroot} rw rootwait;
booti 0x82000000 - 0x86000000

```

6\. After you boot to Linux and log in with root privilege, use the following command to begin FPGA configuration:

```bash
mkdir /sys/kernel/config/device-tree/overlays/0
cd /lib/firmware/
echo overlay.dtb > /sys/kernel/config/device-tree/overlays/0/path
```

7\. If you want to re-apply the overlay, you have to first remove the existing overlay, and then re-run the previous steps:

```bash
rmdir /sys/kernel/config/device-tree/overlays/0
mkdir /sys/kernel/config/device-tree/overlays/0
cd /lib/firmware/
echo overlay.dtb >/sys/kernel/config/device-tree/overlays/0/path
```

## Notices & Disclaimers

Altera<sup>&reg;</sup> Corporation technologies may require enabled hardware, software or service activation.
No product or component can be absolutely secure. 
Performance varies by use, configuration and other factors.
Your costs and results may vary. 
You may not use or facilitate the use of this document in connection with any infringement or other legal analysis concerning Altera or Intel products described herein. You agree to grant Altera Corporation a non-exclusive, royalty-free license to any patent claim thereafter drafted which includes subject matter disclosed herein.
No license (express or implied, by estoppel or otherwise) to any intellectual property rights is granted by this document, with the sole exception that you may publish an unmodified copy. You may create software implementations based on this document and in compliance with the foregoing that are intended to execute on the Altera or Intel product(s) referenced in this document. No rights are granted to create modifications or derivatives of this document.
The products described may contain design defects or errors known as errata which may cause the product to deviate from published specifications.  Current characterized errata are available on request.
Altera disclaims all express and implied warranties, including without limitation, the implied warranties of merchantability, fitness for a particular purpose, and non-infringement, as well as any warranty arising from course of performance, course of dealing, or usage in trade.
You are responsible for safety of the overall system, including compliance with applicable safety-related requirements or standards. 
<sup>&copy;</sup> Altera Corporation.  Altera, the Altera logo, and other Altera marks are trademarks of Altera Corporation.  Other names and brands may be claimed as the property of others. 

OpenCL* and the OpenCL* logo are trademarks of Apple Inc. used by permission of the Khronos Group™. 


