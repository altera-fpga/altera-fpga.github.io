

# HPS PCIe Root Port System Example Design for the Agilex™ 7 FPGA M-Series Development Kit – HBM2e

## Summary

PCIe root port is the downstream port of Root Complex which establish the PCIe link with any PCIe Endpoint or PCIe Bridge.

This reference design demonstrates a PCIe root port running on Agilex™ 7 FPGA M-Series FPGA M-Series Development Kit – HBM2e connected to end point. A Gen5x4 link is shown. The root port reference design is based on the Agilex 7 Golden System Reference Design, with PCIe root port and necessary Linux software infrastructure added.

Refer to the [GitHub repository](https://github.com/altera-fpga/agilex7-ed-pcie-rp) for the Quartus Project and Yocto Project files.

## Required Components

- Root Port Host Board.
  * Agilex™ 7 FPGA M-Series Development Kit – HBM2e.

- Hardware needed for End Point.
  * PCI Express NVMe Gen 5.0 x4 M.2 SSD[^1]
  * PCIe Gen5 capable x4 U.2 to M.2 Adapter
  * PCIe Gen5 MCIO x4 for U.2 2x2 Dual Port[^2]
- [Pre-compiled Software/Firmware](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/tag/26.3-1).

- Tools and software.
  * System with supported Linux distribution with Ubuntu 22.04 (LTS)
  * Intel ® Quartus ®Prime Design Suite software 26.3 version 
  * Serial terminal application such as Putty


![img](images/newSetUp.png)

*Full setup with the Agilex™ 7 FPGA M-Series Development Kit – HBM2e, MCIO cables, adapter & NVMe.


![img](images/newAdapter.png)

*NVMe connected to the U.2 to M.2 adapter.


## Helpful Reference Documentation 

* [Agilex ® 7 FPGA M-Series Development Kit – HBM2e](https://www.altera.com/products/devkit/po-3207/agilex-7-fpga-m-series-development-kit-hbm2e-edition-3x-f-tile-1x-r-tile)

* [Multi Channel DMA IP for PCI Express User Guide](https://docs.altera.com/r/docs/683821/25.3.1/multi-channel-dma-ip-for-pci-express-user-guide/before-you-begin)

* [R-Tile Avalon ® Streaming IP for PCI Express](https://docs.altera.com/r/docs/683501/26.1.1/r-tile-avalon-streaming-ip-for-pci-express-user-guide/about-the-r-tile-avalon-streaming-ip-for-pci-express)

 
## Release Content

Release note and pre-build binaries can be found in the [GitHub repository](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/tag/26.3-1)

The pre-build binaries [Agilex7_Mseries_Rtile_Q26.3_binaries.zip](https://github.com/altera-fpga/agilex7-ed-pcie-rp/releases/download/26.3-1/Agilex7_Mseries_Rtile_Q26.3_artifacts.zip) contain the files below.

* baseline.core.rbf
* console-image-minimal-agilex7m.rootfs.cpio
* Image
* Image.lzma
* kernel.itb
* sdimage.tar
* socfpga_agilex7m_socdk_pcie_root_port.dtb
* top.core.rbf
* top.hps.rbf
* top.sof
* top_hps_auto.sof
* u-boot.itb
* u-boot-spl-dtb.hex

## Hardware Description

![image-20241214093228785](images/RP_Block_Diagram.png)


### Memory Map

#### HPS H2F Memory Map
| Address Offset | Size (Bytes) | Peripheral      | Remarks         |
|----------------|--------------|-----------------|-----------------|
|0x90000000      |256M          |BAS              |	Avalon MM Slave of MCDMA BAS port (28-bit address space)|
|0xA0000000      |2M            |PCIe HIP Reconfig|Avalon MM Slave of PCIe HIP Reconfiguration port|

#### HPS LWH2F Memory Map
<div class="hps-lwh2f-memory-map" markdown="1">

<table class="extended-table">
  <tr>
    <th>Address Offset</th>
    <th>Size (Bytes)</th>
    <th>Peripheral</th>
    <th>Remarks</th>
  </tr>
  <tr>
    <td>0xF9000000</td>
    <td>8</td>
    <td>System ID</td>
    <td>Hardware configuration system ID</td>
  </tr>
  <tr>
    <td>0xF9000210</td>
    <td>16</td>
    <td>CCT</td>
    <td>Cache Coherent Translator</td>
  </tr>
  <tr>
    <td>0xF9010000</td>
    <td>16k</td>
    <td>CS</td>
    <td>Avalon MM Slave of PCIe Configuration Slave port (14b address space)</td>
  </tr>
  <tr>
    <td>0xF9018000</td>
    <td>128</td>
    <td colspan="2">MSI-to-GIC Vector</td>
  </tr>
  <tr>
    <td>0xF9018080</td>
    <td>16</td>
    <td>MSI-to-GIC CSR</td>
    <td>Avalon MM Slave of MSI-to-GIC CSR port</td>
  </tr>
  <tr>
    <td>0xF90180A0</td>
    <td>32</td>
    <td>Performance Counter</td>
    <td>Hardware timer for benchmarking purposes</td>
  </tr>
  <tr>
    <td>0xF90180C0</td>
    <td>1k</td>
    <td>AVMM CS Cpl TimeOut & System level Reg. map</td>
    <td>Error registers along with Timeout values</td>
  </tr>
</table>

</div>

#### MCDMA BAM interface
| Address Offset | Size (Bytes) | Peripheral      | Remarks         |
|----------------|--------------|-----------------|-----------------|
|0xF901_8000      |128           |MSI-to-GIC       |MSI/MSI-X transactions from PCIe Endpoint. These should be aligned addresses to avoid any re-alignment on BAM AVMM interface.|
|0x0000_0000 to 0x7FFF_FFFF      |2G            |F2H          | FPGA to HPS interface (SDRAM access). Expandable.|
|0x10_8000_0000 to 0x11_FFFF_FFFF      |6G            |F2H          | FPGA to HPS interface (SDRAM access) - expanded memory range. Actual allocation is 8G (from 0x10_0000_0000 to 0x11_FFFF_FFFF) to match the 2 power of <Num. of bits>.|

## Building the PCIe Root Port Design

Here are the steps to build either HW and SW files:

- [SW_Readme](https://github.com/altera-fpga/agilex7-ed-pcie-rp/blob/rel/26.3/dk-dev-agm039fes-oobe/pcie-rp/software/yocto_linux/README.md)
- [HW_Readme](https://github.com/altera-fpga/agilex7-ed-pcie-rp/blob/rel/26.3/dk-dev-agm039fes-oobe/pcie-rp/syn/README.md)

Both links show how to build the files needed for the project, according with the [Altera® SoC FPGA Golden Software Reference Design (GSRD)](https://github.com/altera-fpga/gsrd-socfpga)

### Setting up the environment

```bash
 git clone https://github.com/altera-fpga/agilex7-ed-pcie-rp.git
 cd agilex7-ed-pcie-rp
 git checkout 26.3-1
 export TOP_FOLDER=`pwd`
```


### Building the Hardware Files

Enable Quartus tools to be called from command line:

```bash
export QUARTUS_ROOTDIR=~/altera_pro/26.3/quartus/
export PATH=$QUARTUS_ROOTDIR/bin:$QUARTUS_ROOTDIR/linux64:$QUARTUS_ROOTDIR/../qsys/bin:$PATH
```

Building the Hardware files:

```bash
cd $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/syn/
make all
```

### Building the Software Files

This flow uses the SOF from the hardware build above (`syn/output_files/top.sof`), or an existing compiled SOF.


#### 1. Building the Yocto SD Image from an Existing SOF

```bash
cd $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/
mkdir -p output_files
cp $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/syn/output_files/top.sof $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/output_files/baseline.sof
make dk-dev-agm039fes-oobe-baseline-pcie-rp-software-yocto_linux_sd-build-sw
```

This build generates:
- `output_files/baseline.core.rbf`: a core-only RBF made before Yocto (`hps_core_only=ON`). It doesn't need the SPL hex.
- `software/yocto_linux/build/tmp/deploy/images/agilex7m/kernel.itb`
- `software/yocto_linux/build/tmp/deploy/images/agilex7m/gsrd-console-image-agilex7m.rootfs.wic`
- `software/yocto_linux/build/tmp/deploy/images/agilex7m/u-boot-spl-dtb.hex`

> If the build fails with file-lock or resource errors, set `BB_NUMBER_THREADS=8` and `PARALLEL_MAKE=-j8`. Keep the BitBake TMPDIR on local ext4/xfs, not NFS.

#### 2. Generate the programming files (after Yocto)

Run from the project root:

```bash
cd $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp
make sd-postprocess
```

This step reads Yocto's `u-boot-spl-dtb.hex`, puts the FSBL into the SOF, and creates the HPS/core RBF pair:
- `ghrd.hps.rbf`
- `ghrd.core.rbf`

For reference, it runs this `quartus_pfg` command:
```bash
quartus_pfg -c -o hps=ON \
  -o hps_path=u-boot-spl-dtb.hex \
  baseline_yocto_linux_sd.sof ghrd.rbf
```

> Note: `baseline.core.rbf` (core-only, made before Yocto) is not the same as the `ghrd.hps.rbf` / `ghrd.core.rbf` pair (made after Yocto). Use the pair for HPS-first boot.

#### 3. Package the release artifacts
```bash
make dk-dev-agm039fes-oobe-baseline-pcie-rp-install
```

| Location | Contents |
|---|---|
| `install/binaries/` | SOF, reports, and revision-level binaries |
| `install/binaries/software/yocto_linux_sd/` | WIC archive, kernel, U-Boot, SPL, HPS/core RBF |
| `install/artifacts/software/yocto_linux_sd/` | Detailed U-Boot and image build artifacts |
| `software/yocto_linux/build/tmp/deploy/images/agilex7m/` | Raw Yocto deploy outputs |

> When you publish `gsrd-console-image-agilex7m.rootfs.wic`, dereference the symlinks first.





### Adding PCIe root port in dts

## Running the System Example Design

Write the SD card image `gsrd-console-image-agilex7m.rootfs.wic` to the microSD card. It is generated in `$TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/software/yocto_linux/build/tmp/deploy/images/agilex7m/`.

* On Linux, use the `dd` utility:

```bash
# Go to the folder that contains the image
cd $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/software/yocto_linux/build/tmp/deploy/images/agilex7m/
# Find the device for the SD card on the host computer (for example /dev/sdX)
cat /proc/partitions
# Unmount any mounted partitions of the card
sudo umount /dev/sdX*
# Write the image
sudo dd if=gsrd-console-image-agilex7m.rootfs.wic of=/dev/sdX bs=4M status=progress conv=fsync
# Flush the changes to the SD card
sync
```

* On Windows, use [Win32DiskImager](https://sourceforge.net/projects/win32diskimager). First rename `gsrd-console-image-agilex7m.rootfs.wic` to an `.img` file (for example `sdcard.img`), then write it as shown below:

![](images/win32diskimager.png)

Program the development kit with the `ghrd.hps.rbf` file. `make sd-postprocess` generates it, and the `-install` step copies it to `install/binaries/software/yocto_linux_sd/`:

```bash
cd $TOP_FOLDER/dk-dev-agm039fes-oobe/pcie-rp/install/binaries/software/yocto_linux_sd/
jtagconfig
quartus_pgm -c 1 -m jtag -o "p;ghrd.hps.rbf@1"
```

> By default, the board boots from SD using `kernel.itb#board-0`. Use `board-2` only when the matching core RBF was loaded separately. If you load the core manually, run bridge enable before booting Linux.

Open a serial terminal (for example PuTTY) to see the board boot.

### Linux and PCIe/NVMe Validation

```bash
uname -a
cat /etc/os-release
lspci
```

`lspci` shows the Root Port (`00:00.0`) and the Endpoint (`01:00.0`). For details on the Root Port and link status:

```bash
lspci -vvv
dmesg | grep -Ei 'pcie|pci|nvme|aer|error'
nvme list
cat /proc/interrupts | grep -i nvme
nvme smart-log /dev/nvme0
```

Expected results:
- **Link:** Root Port and NVMe enumerate, the expected speed and width are negotiated (Gen5 x4), a BAR is assigned, and the driver is bound.
- **Interrupts:** MSI/MSI-X vectors increase under I/O, with no synchronous aborts or unexpected completions.
- **Errors:** AER `UESta`/`CESta` stay clear before and after the direct-I/O tests.

### fio Transactions

> **Warning:** fio write tests to `/dev/nvme0n1` overwrite all data on the SSD.
>
> Use `--direct=1` for PCIe/NVMe throughput. Buffered fio results include page-cache performance.

Write and verify data integrity:

```bash
fio --name=verify --filename=/dev/nvme0n1 --rw=write --verify=crc32c --direct=1 --bs=1M --size=2G --iodepth=16
```

Write throughput:

```bash
fio --filename=/dev/nvme0n1 --rw=write --direct=1 --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=<num_of_jobs>
```

Read throughput:

```bash
fio --filename=/dev/nvme0n1 --rw=read --direct=1 --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=<num_of_jobs>
```

#### Note

You can change `--size` (2G or 8G), `--rw` (write or read), and `--numjobs` (4, 8, 16, or 20). For example:

```bash
fio --filename=/dev/nvme0n1 --rw=write --direct=1 --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=4
fio --filename=/dev/nvme0n1 --rw=read  --direct=1 --gtod_reduce=1 --blocksize=64k --size=2G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=8
fio --filename=/dev/nvme0n1 --rw=write --direct=1 --gtod_reduce=1 --blocksize=64k --size=8G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=16
fio --filename=/dev/nvme0n1 --rw=read  --direct=1 --gtod_reduce=1 --blocksize=64k --size=8G --iodepth=2 --group_reporting --name=myjob --ioengine=libaio --numjobs=20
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
