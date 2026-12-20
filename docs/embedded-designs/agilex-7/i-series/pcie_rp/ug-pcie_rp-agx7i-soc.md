

# HPS PCIe Root Port System Example Design for the Agilex™ 7 I-Series Transceiver-SoC Development Kit

## Introduction

This page demonstrate PCIe root port design example running on Agilex™ 7 I-Series Transceiver-SoC Development Kit with an end point.

## Release Content

Release note and pre-build binaries can be found in the [GitHub repository](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/tag/26.3-1)

The pre-build binaries [Agilex7_Iseries_Ftile_Q26.3_artifacts.zip](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/download/26.3-1/Agilex7_Iseries_Ftile_Q26.3_artifacts.zip) contain the files below.

* top.core.rbf
* top.hps.rbf
* Image.lzma
* kernel.itb
* sdimage.tar.gz
* socfpga_agilex7i_socdk_pcie_root_port.dtb
* u-boot.itb

## System Example Design Overview

This design is based on the Agilex 7 SoC Development Golden Hardware Reference Design (GHRD) which is part of the Golden System Reference Design (GSRD). This design demonstrate the Root port capability, configures the PCIe Subsystem to work in Root port mode and use MCDMA Bridge logic that converts the incoming TLPs from PCIe Subsystem into Memory mapped interface.

![](images/RP_Block_Diagram.png)

The block diagram show 3 paths between HPS and PCIe subsystem(PCIe HIP + AVMM bridge).

* F2H AXI4 (burst enabled)/ACELite interface for data transfers from PCIe EP.
* H2F AXI4 (burst enabled) interface is used for PCIe EP downstream application configuration space as well as any higher data rate transfers initiated by HPS depending on the application. And also, for PCIe EP configuration address space access.
* H2F Light weight AXI-4 interface is used for CSR to different block in the design.

### Helpful Reference Documentation

* [Agilex™ 7 FPGA I-Series Transceiver-SoC Development Kit User Guide](https://docs.altera.com/r/docs/721605/current/agilex-7-fpga-i-series-transceiver-soc-development-kit-user-guide/overview)
* [Multi Channel DMA for PCI Express IP User Guide](https://docs.altera.com/r/docs/683821/25.3.1/multi-channel-dma-ip-for-pci-express-user-guide/before-you-begin)
* [Altera HPS FPGA Golden Software Reference User Guide (GSRD)](https://altera-fpga.github.io/rel-26.3/embedded-designs/agilex-7/i-series/soc/gsrd/ug-gsrd-agx7i-soc/)

## Hardware Description

### Memory Map

#### HPS H2F Memory Map

| Address Offset | Size (Bytes) | Peripheral      | Remarks         |
|----------------|--------------|-----------------|-----------------|
|0x8000_0000      |256K          |On Chip Memory   |Block memory implemented in the FPGA fabric|
|0x9000_0000      |256M          |BAS              |Avalon MM Slave of AVMM Bridge’s BAS port|
|0xA000_0000      |2M            |PCIe SS AXI-Lite interface|AXI-Lite of PCIe SS|

#### HPS LWH2F Memory Map

| Address Offset | Size (Bytes) | Peripheral      | Remarks         |
|----------------|--------------|-----------------|-----------------|
|0xF900_0000     |8             |System ID        |Hardware configuration system ID|
|0xF900_0200     |16            |CCT              |Cache Coherent Translator|
|0xF901_0000     |16k           |PCIe CS         |Avalon MM Slave of PCIe Configuration Slave port (14b address space)|
|0xF901_8000     |128           |MSI-to-GIC Vector| |
|0xF901_8080     |16            |MSI-to-GIC CSR   |Avalon MM Slave of MSI-to-GIC CSR port|
|0xF901_80A0     |32            |Performance Counter|Hardware timer for benchmarking purposes|
|0xF901_80C0     |1K            |AVMM CS Cpl TimeOut & System level Reg. map |Error registers along with Timeout values |

#### PCIe BAM interface

| Address Offset | Size (Bytes) | Peripheral      | Remarks         |
|----------------|--------------|-----------------|-----------------|
|0xF901_8000      |128           |MSI-to-GIC Vector|MSI/MSI-X Transactions from PCIe Endpoint. These should be aligned addresses to avoid any re-alignment on BAM AVMM interface.|
|0x0000_0000 to 0x7FFF_FFFF      |2G            |HPS F2H          | HPS FPGA to HPS interface (SDRAM access)|
|0x10_8000_0000 to 0x11_FFFF_FFFF|6G            |HPS F2H          | HPS FPGA to HPS interface (SDRAM access) -Expanded memory range. Actual allocation is 8G (0x10_0000_0000 to 0x11_FFFF_FFFF) to match the 2 power of <Num of bits).|

### Memory Range Support Expansion

HPS support additional memory for F2H interface. For this example design, memory range support start from initial 2GB at the address offset of 0x8000_0000 and additional 6G memory at address offset of 0x08_8000_0000 to 0x09_FFFF_FFFF.
BAM to HPS F2H have multiple path with different Address Expander range as shown in the block diagram.

| Memory Range | Address |
|----------------|-----------|
| Base 2GB |0x8000_0000 to 0xFFFF_FFFF      |
| Additional 30GB |0x08_8000_0000 to 0x0F_FFFF_FFFF|

## Setup Configuration

This design tested with the following setup:

* [Agilex 7 I-Series Premium Development Kit (DK-SI-AGI027FD)](https://www.altera.com/products/devkit/po-3013/agilex-7-fpga-i-series-transceiver-soc-development-kit-4x-f-tile)
* [PCIe FMC+ Hitech Daughter Card](https://www.hitechglobal.com/FMCModules/FMC+_X16PCIExpress.htm)
* MCIO to U.2/NVME cable

* Tested End Point:
  * PCI Express NVMe Gen4 SSD (Samsung 980 PRO PCIe 4.0 NVMe)
  * PCI Express Network Interface Card (Intel I350/I210)

* Tools and software:
  * Ubuntu 22.04 LTS or later
  * Altera® Quartus ®Prime Design Suite software 26.3 version
  * Bash as `/bin/sh`
  * Python 3.10 virtual environment and KAS 5.4
  * At least 32 GiB RAM and 140–200 GiB free disk space
  * Local ext4/xfs filesystem for BitBake `TMPDIR` rather than NFS
  * Serial terminal application such as Putty

## Board Setup

### Configuring board

Configuration switches on the board are as below:

| Switch | Position |
|----------|-----------|
| S19 [1:4] | OFF/OFF/ON/ON |
| S20 [1:4] | ON/ON/ON/ON |
| S9 [1:4] |  ON/ON/ON/X |
| S10 [1:4] | ON/ON/ON/ON |
| S15 [1:4] | ON/ON/ON/OFF |
| S1 [1:4] | OFF/OFF/OFF/OFF |
| S6 [1:4] | OFF/OFF/OFF/OFF |
| S22 [1:4] | ON/ON/ON/ON |
| S23 [1:4] | ON/ON/ON/ON |
| S4 [1:4] | ON/ON/ON/ON |

## Building the PCIe Root Port Design

Here are the steps to build either HW and SW files:

* [HW_Readme](https://github.com/altera-fpga/agilex7-ed-pcie-rp/blob/rel/26.3/dk-si-agi027fd-oobe/pcie-rp/syn/README.md)
* [SW_Readme](https://github.com/altera-fpga/agilex7-ed-pcie-rp/blob/rel/26.3/dk-si-agi027fd-oobe/pcie-rp/software/yocto_linux/README.md)

### Software Stack

Release `26.3-1` uses the HPS baseline `QPDS26.3_REL_BASELINE_PR`.

| Component | Branch / tag |
|-----------|--------------|
| Linux | `socfpga-6.18.37-lts` |
| U-Boot | `socfpga_v2026.07` |
| Arm Trusted Firmware | `socfpga_v2.15.0` |
| BitBake | `2.18` |
| openembedded-core | `wrynose` |
| meta-yocto | `wrynose` |
| meta-openembedded | `wrynose` |
| meta-clang | `wrynose` |
| meta-altera-fpga | `QPDS26.3_REL_BASELINE_PR` |

### Setting up the environment

```bash
git clone https://github.com/altera-fpga/agilex7-ed-pcie-rp.git
cd agilex7-ed-pcie-rp/
git checkout 26.3-1
export TOP_FOLDER=$PWD
```

For file-lock or resource failures, use `BB_NUMBER_THREADS=8` and `PARALLEL_MAKE=-j8`, passed through to BitBake.



### Building the Hardware Files

Enable Quartus tools to be called from command line:

```bash
export QUARTUS_ROOTDIR=~/altera_pro/26.3/quartus/
export PATH=$QUARTUS_ROOTDIR/bin:$QUARTUS_ROOTDIR/linux64:$QUARTUS_ROOTDIR/../qsys/bin:$PATH
```

For the preferred complete hardware and software build:

```bash
cd $TOP_FOLDER/dk-si-agi027fd-oobe/pcie-rp
make dk-si-agi027fd-oobe-baseline-pcie-rp-all
```

Alternatively, build the hardware files in stages:

```bash
cd $TOP_FOLDER/dk-si-agi027fd-oobe/pcie-rp
cd syn/
make all
cd ..
mkdir -p output_files
cp syn/output_files/top.sof output_files/baseline.sof
```

Before building the software, generate the core-only RBF. This does not require the SPL hex:

```bash
cd output_files
quartus_pfg -c baseline.sof baseline.core.rbf \
  -o hps=ON -o hps_core_only=ON
cd ..
```

### Building the Software Files

Building the Software files:

```bash
make dk-si-agi027fd-oobe-baseline-pcie-rp-software-yocto_linux_sd-build-sw
```

After the software build, generate the programming files. This consumes Yocto's `u-boot-spl-dtb.hex` and generates `ghrd.hps.rbf` and `ghrd.core.rbf`:

```bash
cd $TOP_FOLDER/dk-si-agi027fd-oobe/pcie-rp
make sd-postprocess
```

Collect the release artifacts from the project directory:

```bash
make dk-si-agi027fd-oobe-baseline-pcie-rp-install
```

The artifact locations are:

* `install/binaries/` — SOF, reports, and revision-level binaries
* `install/binaries/software/yocto_linux_sd/` — WIC archive, kernel, U-Boot, SPL, and HPS/core RBF files
* `install/artifacts/software/yocto_linux_sd/` — detailed U-Boot and image build artifacts
* `software/yocto_linux/build/tmp/deploy/images/agilex7/` — raw Yocto deploy outputs

Use `gsrd-console-image-agilex7.rootfs.wic` for the I-Series release and dereference symlinks when publishing it.

### Adding PCIe root port in dts

Refer to [socfpga_agilex_pcie_root_port.dtsi](https://github.com/altera-fpga/linux-socfpga/blob/QPDS26.3_REL_BASELINE_PR/arch/arm64/boot/dts/intel/socfpga_agilex_pcie_root_port.dtsi) for adding PCIe Root Port bindings to your custom DTS.

## Running the System Example Design

1\. Download SD card image from the prebuilt binaries [Agilex7_Iseries_Ftile_Q26.3_artifacts.zip](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/download/26.3-1/Agilex7_Iseries_Ftile_Q26.3_artifacts.zip). Extract the ZIP, then extract `sdimage.tar.gz` to obtain `gsrd-console-image-agilex7.rootfs.wic`.

2\. Write the gsrd-console-image-agilex7.rootfs.wic SD card image to the micro SD card using the included USB writer in the host computer:

* On Linux, use the `dd` utility as shown next:

**Warning:** `dd` overwrites the selected disk. Verify the SD-card device carefully and replace `/dev/sdX` with that device before running these commands.

```bash
# Determine the device associated with the SD card on the host computer.
cat /proc/partitions
sudo umount /dev/sdX*
sudo dd if=gsrd-console-image-agilex7.rootfs.wic of=/dev/sdX \
  bs=4M status=progress conv=fsync
sync
```

* On Windows, use the Win32DiskImager program, available at [https://sourceforge.net/projects/win32diskimager](https://sourceforge.net/projects/win32diskimager). For this, first rename the gsrd-console-image-agilex7.rootfs.wic to an .img file (sdcard.img for example) and write the image as shown in the next figure:

![image1](images/win32diskimager.png)

Program the development kit with the matching 26.3 `ghrd.hps.rbf` from the release artifacts or build output. Use `jtagconfig` to identify the cable and JTAG index, then replace the placeholders in the programming command:

```bash
jtagconfig
quartus_pgm -c <cable> -m jtag -o "p;<path-to-ghrd.hps.rbf>@<index>"
```

Default SD boot uses `kernel.itb#board-0`. Use `board-2` only when the matching core RBF has been loaded separately. When manually loading the core RBF, enable the bridges before Linux starts.

Open the Putty serial terminal, it will show the board boot-up process.

Execute the `lspci` command to display information about all PCI devices on the system

```bash
lspci
```

Verify that both the PCIe Root Port and Endpoint are listed.

Run the following command to retrieve detailed information about the PCIe Root Port:
```bash
        lspci -vvv
```

Check the Linux version, PCIe and NVMe messages, NVMe devices, interrupts, and SMART log. Replace `/dev/nvme0` if the intended controller has a different name.

```bash
uname -a
cat /etc/os-release
dmesg | grep -Ei 'pcie|pci|nvme|aer|error'
nvme list
cat /proc/interrupts | grep -i nvme
nvme smart-log /dev/nvme0
```

Verify that the Root Port and NVMe enumerate, the expected speed and width are negotiated, a BAR is assigned, and the driver is bound. MSI/MSI-X counts should increment under I/O, with no synchronous aborts or unexpected completions. AER UESta and CESta should remain clear before and after direct I/O.

### fio transactions

**Warning:** The write commands below overwrite data on the selected NVMe device. Use only a disposable test device and verify its name before running them.

Run direct-I/O verification:

```bash
fio --name=verify --filename=/dev/nvme0n1 \
  --rw=write --verify=crc32c --direct=1 \
  --bs=1M --size=2G --iodepth=16
```

Use `direct=1` for PCIe/NVMe throughput measurements. Buffered results include page-cache performance.

Recommended command to perform write transactions on an NVMe SSD:

```bash
        fio --filename=/dev/nvme0n1 --rw=write --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=num_of_job
```

Recommended command to perform read transactions on an NVMe SSD:

```bash
        fio --filename=/dev/nvme0n1 --rw=read --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=num_of_job
```

#### Note

```bash
    You could change the parameters ==--size=**xG**== with 2G or 8G, ==--rw=**x**== with write or read, ==--numjobs=**x**== with values 4, 8, 16 or 20, i.e.:

    * fio --filename=/dev/nvme0n1 --rw= ==**write**== --gtod_reduce=1 --blocksize=64k --size= ==**2G**== --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs= ==**4**==
    
    * fio --filename=/dev/nvme0n1 --rw= ==**read**== --gtod_reduce=1 --blocksize=64k --size= ==**2G**== --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs= ==**8**==
    
    * fio --filename=/dev/nvme0n1 --rw= ==**write**== --gtod_reduce=1 --blocksize=64k --size= ==**8G**== --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs= ==**16**==
    
    * fio --filename=/dev/nvme0n1 --rw= ==**read**== --gtod_reduce=1 --blocksize=64k --size= ==**8G**== --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs= ==**20**==
```

## Notices & Disclaimers

Altera® Corporation technologies may require enabled hardware, software or service activation. No product or component can be absolutely secure. Performance varies by use, configuration and other factors. Your costs and results may vary. You may not use or facilitate the use of this document in connection with any infringement or other legal analysis concerning Altera or Intel products described herein. You agree to grant Altera Corporation a non-exclusive, royalty-free license to any patent claim thereafter drafted which includes subject matter disclosed herein. No license (express or implied, by estoppel or otherwise) to any intellectual property rights is granted by this document, with the sole exception that you may publish an unmodified copy. You may create software implementations based on this document and in compliance with the foregoing that are intended to execute on the Altera or Intel product(s) referenced in this document. No rights are granted to create modifications or derivatives of this document. The products described may contain design defects or errors known as errata which may cause the product to deviate from published specifications. Current characterized errata are available on request. Altera disclaims all express and implied warranties, including without limitation, the implied warranties of merchantability, fitness for a particular purpose, and non-infringement, as well as any warranty arising from course of performance, course of dealing, or usage in trade. You are responsible for safety of the overall system, including compliance with applicable safety-related requirements or standards. © Altera Corporation. Altera, the Altera logo, and other Altera marks are trademarks of Altera Corporation. Other names and brands may be claimed as the property of others.