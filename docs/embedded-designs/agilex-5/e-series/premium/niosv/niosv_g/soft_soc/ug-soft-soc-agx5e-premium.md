




## Introduction

### Nios® V/g Soft-SoC System Example Design Overview

 This design demonstrates the Soft-SoC System Example Design for a Nios® V/g processor in Agilex™ 5 FPGA E-Series 065B Premium Development Kit. </br>
 The design is built with popular peripherals required for common application execution:

 - LPDDR4 External Memory Interface (EMIF) IP with Address Span Extender IP for large data or application.
 - On-Chip Memory II IP for small data or application.
 - Modular Scatter-Gather DMA (MSGDMA) IP to offload data transfer from the processor.
 - Mailbox Client IP for SDM-related tasks (such as SDM QSPI data transfer).
 - Avalon I2C (Host) IP for I2C communication.
 - SPI (4 Wire Serial) IP for SPI communication.
 - System ID IP for design identification.
 - Interval Timer IP for periodic interrupt servicing.
 - JTAG UART IP for serial UART output.
 - Parallel Input/Output IP for IO control (such as LED and Pushbutton).

### Prerequisites

 - Agilex™ 5 FPGA E-Series 065B Premium Development Kit, ordering code DK-A5E065BB32AES1. </br> Refer to the board documentation for more information about the development kit.
 - Mini and Micro USB Cable. Included with the development kit.
 - Host PC with 64 GB of RAM. Less will be fine for only exercising the prebuilt binaries, and not rebuilding the design.
 - Quartus® Prime Pro Edition Software version 26.1.1
 - Ashling* RiscFree* IDE for Altera® FPGAs
 
### Release Contents  

Every Nios V processor design example is maintained based on this folder structure. </br>
Here is the Github link to root directory of this design example: [Nios® V/g Soft-SoC System Example Design Github link](https://github.com/altera-fpga/agilex5-ed-niosv/tree/rel/26.1.1/niosv_g/niosv_g_soft_soc_system_example_design)

```mermaid 
---
title: Release Contents File Structure
config:
  flowchart:
---

graph LR
    A[niosv_g_soft_soc_system_example_design] --> B[docs]
    A --> C[img]
    A --> D[ready_to_test]
    A --> E[sources]
    B -->|contains| F{{Design Example MD file}}
    C -->|contains| G{{Figures or Illustrations}}
    D -->|contains| H{{Prebuilt Binary Files}}
    E --> I[hw]
    E --> J[scripts]
    E --> K[sw]
    E --> L[custom_logic]
    I -->|contains| M{{Custom Hardware Design Files}}
    J -->|contains| N{{Scripts to Generate Hardware Design}}
    K -->|contains| P{{Custom Software Source Code}}
    L -->|contains| Q{{Custom IP Blocks}}

```


## Nios® V/g Soft-SoC System Example Design Architecture
 This example design includes a Nios® V/g processor connected to multiple soft IP peripherals. </br>
 The objective of the design is to accomplish data transfer between the processor and soft IP peripherals:

 - Read and Write Memory operation with LPDDR4 External Memory Interface (EMIF) IP.
 - Assign On-Chip Memory II IP as the processor instruction and data memory.
 - Offload memory data transfer from processor using Modular Scatter-Gather DMA (MSGDMA) IP.
 - Read and Write SDM QSPI Flash operation with Mailbox Client IP.
 - Demonstrate I2C communication between Avalon I2C (Host) IP and a I2C agent.
 - Demonstrate SPI communication between SPI (4 Wire Serial) IP and a SPI agent.
 - Verify device identification with System ID IP.
 - Setup periodic interrupts using Interval Timer IP or ALARM HAL API.
 - JTAG UART IP for printf outputs.
 - Toggle LED with Parallel Input/Output IP.

Note: The Nios V/g processor controls all embedded peripheral IP in the processor-subsystem. </br>
To simplify the block diagram, this relationship is omitted.

```mermaid 
---
title: Design Block Diagram
config:
  flowchart:
---

flowchart LR
    W[LPDDR4 EMIF]
    U[SDM QSPI Flash]
    T[LED Output]
    S[Push Button Input]
    V[SDM]
subgraph top-level-subsystem
    Z[Clock Source]
    Y[Reset Source]
    X[IO Debounce Logic]
subgraph processor-subsystem
    A[Nios V/g Processor]
    A <---> G[LPDDR4 EMIF Controller]
    A <----> C[On-Chip RAM II]
    A <---> H[MSGDMA with Source RAM + Destination RAM]
    A <----> K[Mailbox Client]
    A <----> L[Avalon I2C Host]
    A <----> M[SPI 4 Wire Serial]
    A <---> F[System ID]
    A <----> N[Interval Timer]
    A <---> D[JTAG UART]
    A <----> E[Parallel IO]
    A <---> B[Parallel IO]
end
subgraph agent-subsystem
    O[I2C Slave to Avalon-MM Master Bridge]
    P[SPI Slave to Avalon-MM Master Bridge]
    O & P <--> Q[4KB RAM]
end
end
Z --> processor-subsystem
Y --> processor-subsystem
X --> E
B --> T
S ---> X
G <--> W
K <--> V
V <--> U 
L <--> O
M <--> P 
```

### Nios® V/g Processor IP
- General-purpose 32-bit CPU for high performance applications with larger logic area utilization.
- Implements RV32IMZicsr_Zicbom (optionally with “F” and "Smclic" extension) instruction set.
- Supports five-stages pipelined datapath.
- It is a customizable soft-core processor, that can be tailored to meet specific application requirements, providing flexibility and scalability in embedded system designs.
 
### Embedded Peripheral IP Cores
The following embedded peripheral IPs are used in this design:

 - LPDDR4 External Memory Interface (EMIF) IP
 - On-Chip Memory II IP
 - Modular Scatter-Gather DMA (MSGDMA) IP
 - Mailbox Client IP
 - Avalon I2C (Host) IP
 - SPI (4 Wire Serial) IP
 - System ID IP
 - Interval Timer IP
 - JTAG UART IP
 - Parallel Input/Output IP

### System Components
The following components are used in this design:

- Clock Source (Clock Bridge with IO PLL)
- Reset Source (Reset Release IP)
- IO Debounce Logic
- Address Span Extender IP

### Nios® V/g Processor Address Map Details
<table class="extended-table">
  <tr>
    <th>Address Offset</th>
    <th>Size (Bytes)</th>
    <th>Peripheral</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>0x0000_0000</td>
    <td>512KB</td>
    <td>On-Chip Memory II IP</td>
    <td>To store application</td>
  </tr>
  <tr>
    <td>0x0009_0000</td>
    <td>64</td>
    <td>Mailbox Client IP</td>
    <td>To communicate with SDM</td>
  </tr>
  <tr>
    <td>0x0009_0040</td>
    <td>64</td>
    <td>Avalon I2C (Host) IP</td>
    <td>To communicate through I2C</td>
  </tr>
  <tr>
    <td>0x0009_00c0</td>
    <td>32</td>
    <td>Interval Timer IP</td>
    <td>To produce a periodic interrupt once every second</td>
  </tr>
  <tr>
    <td>0x0009_00e0</td>
    <td>32</td>
    <td>SPI (4 Wire Serial) IP</td>
    <td>To communicate through SPI</td>
  </tr>
  <tr>
    <td>0x0009_0100</td>
    <td>32</td>
    <td>MSGDMA IP</td>
    <td>To offload data transfer operation from processor</td>
  </tr>
  <tr>
    <td>0x0009_0120</td>
    <td>16</td>
    <td>Parallel Input/Output IP 1</td>
    <td>To receive input from pushbutton on board</td>
  </tr>
  <tr>
    <td>0x0009_0130</td>
    <td>16</td>
    <td>Parallel Input/Output IP 0</td>
    <td>To toggle LED connection on board</td>
  </tr>
  <tr>
    <td>0x0009_0140</td>
    <td>16</td>
    <td>MSGDMA IP Descriptor Agent Interface</td>
    <td>To support extended descriptors</td>
  </tr>
  <tr>
    <td>0x0009_0150</td>
    <td>8</td>
    <td>System ID</td>
    <td>Hardware configuration system ID (0xa5)</td>
  </tr>
  <tr>
    <td>0x0009_0158</td>
    <td>8</td>
    <td>JTAG UART</td>
    <td>Communication between a host PC and the Nios V processor system</td>
  </tr>
  <tr>
    <td>0x000c_0000</td>
    <td>256KB</td>
    <td>LPDDR4 EMIF</td>
    <td>To store data through Address Span Extender IP</td>
  </tr>
  <tr>
    <td>0x00D0_0000</td>
    <td>1MB</td>
    <td>Destination RAM</td>
    <td>The destination memory for MSGDMA IP data transfer</td>
  </tr>
  <tr>
    <td>0x00E0_0000</td>
    <td>1MB</td>
    <td>Source RAM</td>
    <td>The source data for MSGDMA IP data transfer</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

## Development Kit Setup

Refer to [Agilex™ 5 FPGA Premium Development Kit User Guide](https://docs.altera.com/r/docs/814550/current/agilex-5-fpga-e-series-065b-premium-development-kit-user-guide/overview) to setup the development kit. </br> Set the MSEL DIP switch SW27[3:1] as ASx4 FAST [on on off] or ASx4 Normal [on off off].

![Development Kit](./images/devkit.png?raw=true)

## Environment Setup

Download the Quartus® Prime Pro Edition and Ashling* RiscFree* IDE for Altera® FPGAs (software version 26.1.1) from the [Quartus® Prime Design Software - Download](https://www.altera.com/products/development-tools/quartus#download) from Altera website. </br>
Follow the on-screen instructions to complete the installation process.

Next, set up the Quartus® Prime Pro Edition and Ashling* RiscFree* IDE tools in the PATH.
```console
export QUARTUS_ROOTDIR=~/altera_pro/26.1.1/quartus/
export PATH=$QUARTUS_ROOTDIR/bin:$QUARTUS_ROOTDIR/linux64:$QUARTUS_ROOTDIR/../qsys/bin:$QUARTUS_ROOTDIR/../riscfree/RiscFree:$QUARTUS_ROOTDIR/../niosv/bin/:$PATH
```

## Exercising Prebuilt Binaries

### Program Hardware Binary SOF
1. Connect the development kit to the host PC using USB Blaster II.
2. Change the JTAG clock frequency to 6 MHz, and probe the JTAGServer to get the JTAG scan chain.
3. Execute the quartus_pgm command to program the SOF file with the correct device number. </br>Based on the JTAG scan chain below, the FPGA is at device number 2. You may require to provide a different device number if your JTAG chain is different from the given example.

```console
jtagconfig --setparam 1 JtagClock 6M
jtagconfig -d
quartus_pgm --cable=1 -m jtag -o 'p;ready_to_test/top.sof@2'
```

Example of JTAG Scan Chain:
```console
 1) Agilex 5E065B Premium DK
  4BA06477   ARM_CORESIGHT_SOC_600 (IR=4)
  0364F0DD   A5E(C065BB32AR0|D065BB32AR0) (IR=10)
  020D10DD   VTAP10 (IR=10)
    Design hash    2696B57EB10A539DFB3F
    + Node 08586E00  (110:11) #0
    + Node 0C006E00  JTAG UART #0
    + Node 0C206E00  JTAG PHY #0
    + Node 19104600  Nios II #0
    + Node 30006E00  Signal Tap #0
 
  Captured DR after reset = (4BA064770364F0DD020D10DD) [96]
  Captured IR after reset = (100555) [24]
  Captured Bypass after reset = (0) [3]
  Captured Bypass chain = (0) [3]
  JTAG clock speed auto-adjustment is enabled. To disable, set JtagClockAutoAdjust parameter to 0
  JTAG clock speed 6 MHz
```


### Program Software Image ELF
1. Ensure that the development kit is successfully configured with the Hardware Binary SOF file.
2. Launch the Nios V Command Shell. You may skip this if the shell is active.
3. Pick any of the prebuilt ELF files to download.
4. Execute the following command to download the ELF file.

```console
niosv-shell
niosv-download -g ready_to_test/app_<peripheral>.elf -c 1
```

### Run Serial Console
You may proceed to display the application printouts, and verify the design.

```console
juart-terminal -d 1 -c 1 -i 0 
```

For example, you should see similar display at the end of the application.

#### DMA Operation from Source to Destination RAM by MSGDMA 

![JTAG UART Display - MSGDMA](./images/app_dma_ocm.png?raw=true)

#### Simple Read Write Operation in LPDDR4 EMIF 

![JTAG UART Display - LPDDR4](./images/app_emif_1.png?raw=true)

![JTAG UART Display - LPDDR4](./images/app_emif_2.png?raw=true)

#### I2C Operation 

![JTAG UART Display - I2C](./images/app_i2c.png?raw=true)

#### Toggling LEDs and Polling PushButton Inputs 

![JTAG UART Display - PIO](./images/app_pio.png?raw=true)

#### Simple Read Write Operation in SDM QSPI Flash 

![JTAG UART Display - QSPI](./images/app_qspi.png?raw=true)

#### SPI Operation

![JTAG UART Display - SPI](./images/app_spi.png?raw=true)

#### Periodic Interrupt with Interval Timer IP and Alarm HAL API

![JTAG UART Display - Timer](./images/app_timer.png?raw=true)

## Rebuilding the Design 

### Generate Hardware Binary SOF
Run the following command in the terminal from the *sources* directory. </br> 
Copy the custom IP in the *hw* directory, and execute the build script. </br> 
The script performs the following tasks, which generates the hardware binary SOF file of this design.

1. Create a new project
2. Create a new Platform Designer system
3. Configure assignments and constraints
4. Compile the project
5. Generate a hardware binary SOF file
 
```console
cp custom_logic/emif_axi_adaptor_hw.tcl hw 
cp custom_logic/emif_axi_handler.sv hw 
quartus_py ./scripts/build_sof.py
```

### Generate Software Image ELF
After the hardware binary SOF file is ready, you may begin building the software design. </br>
It consists of the following steps:

1. Create a board support package (BSP) project.
2. Select the interested peripherals.
3. Create a Nios® V processor application project with each peripherals' source code.
4. Build the application.
5. Generate a software image ELF file.

Launch the Nios V Command Shell. You may skip this if the shell is active. </br>
Run the following command in the shell from the *sources* directory.
```console
niosv-shell
niosv-bsp -c --quartus-project=hw/top.qpf --system=hw/src/vds/qsys_top/qsys_top.vds --type=hal sw/bsp/settings.bsp

# app_dma_ocm
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_dma_ocm --srcs=sw/app_dma_ocm/main.c
cmake -S ./sw/app_dma_ocm -B sw/app_dma_ocm/build -G "Unix Makefiles"
make -C sw/app_dma_ocm/build

# app_emif
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_emif --srcs=sw/app_emif/main.c
cmake -S ./sw/app_emif -B sw/app_emif/build -G "Unix Makefiles"
make -C sw/app_emif/build

# app_i2c
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_i2c --srcs=sw/app_i2c/i2c.c
cmake -S ./sw/app_i2c -B sw/app_i2c/build -G "Unix Makefiles"
make -C sw/app_i2c/build

# app_pio
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_pio --srcs=sw/app_pio/main.c
cmake -S ./sw/app_pio -B sw/app_pio/build -G "Unix Makefiles"
make -C sw/app_pio/build

# app_qspi
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_qspi --srcs=sw/app_qspi/main.c
cmake -S ./sw/app_qspi -B sw/app_qspi/build -G "Unix Makefiles"
make -C sw/app_qspi/build

# app_spi
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_spi --srcs=sw/app_spi/
cmake -S ./sw/app_spi -B sw/app_spi/build -G "Unix Makefiles"
make -C sw/app_spi/build

# app_timer
niosv-app --bsp-dir=sw/bsp --app-dir=sw/app_timer --srcs=sw/app_timer/main.c
cmake -S ./sw/app_timer -B sw/app_timer/build -G "Unix Makefiles"
make -C sw/app_timer/build

```

### Program Hardware Binary SOF
1. Connect the development kit to the host PC using USB Blaster II.
2. Change the JTAG clock frequency to 6 MHz, and probe the JTAGServer to get the JTAG scan chain.
3. Execute the quartus_pgm command to program the SOF file with the correct device number. </br>Based on the JTAG scan chain below, the FPGA is at device number 2. You may require to provide a different device number if your JTAG chain is different from the given example.

```console
jtagconfig --setparam 1 JtagClock 6M
jtagconfig -d
quartus_pgm --cable=1 -m jtag -o 'p;hw/output_files/top.sof@2'
```

Example of JTAG Scan Chain:
```console
 1) Agilex 5E065B Premium DK
  4BA06477   ARM_CORESIGHT_SOC_600 (IR=4)
  0364F0DD   A5E(C065BB32AR0|D065BB32AR0) (IR=10)
  020D10DD   VTAP10 (IR=10)
    Design hash    2696B57EB10A539DFB3F
    + Node 08586E00  (110:11) #0
    + Node 0C006E00  JTAG UART #0
    + Node 0C206E00  JTAG PHY #0
    + Node 19104600  Nios II #0
    + Node 30006E00  Signal Tap #0
 
  Captured DR after reset = (4BA064770364F0DD020D10DD) [96]
  Captured IR after reset = (100555) [24]
  Captured Bypass after reset = (0) [3]
  Captured Bypass chain = (0) [3]
  JTAG clock speed auto-adjustment is enabled. To disable, set JtagClockAutoAdjust parameter to 0
  JTAG clock speed 6 MHz
```


### Program Software Image ELF
1. Ensure that the development kit is successfully configured with the Hardware Binary SOF file.
2. Launch the Nios V Command Shell. You may skip this if the shell is active.
3. Execute the following command to download the ELF file.

```console
niosv-shell
niosv-download -g sw/app_<peripheral>/build/app_<peripheral>.elf -c 1
```

### Run Serial Console
You may proceed to display the application printouts, and verify the design.

```console
juart-terminal -d 1 -c 1 -i 0 
```

For example, you should see similar display at the end of the application.

#### DMA Operation from Source to Destination RAM by MSGDMA 

![JTAG UART Display - MSGDMA](./images/app_dma_ocm.png?raw=true)

#### Simple Read Write Operation in LPDDR4 EMIF 

![JTAG UART Display - LPDDR4](./images/app_emif_1.png?raw=true)

![JTAG UART Display - LPDDR4](./images/app_emif_2.png?raw=true)

#### I2C Operation 

![JTAG UART Display - I2C](./images/app_i2c.png?raw=true)

#### Toggling LEDs and Polling PushButton Inputs 

![JTAG UART Display - PIO](./images/app_pio.png?raw=true)

#### Simple Read Write Operation in SDM QSPI Flash 

![JTAG UART Display - QSPI](./images/app_qspi.png?raw=true)

#### SPI Operation

![JTAG UART Display - SPI](./images/app_spi.png?raw=true)

#### Periodic Interrupt with Interval Timer IP and Alarm HAL API

![JTAG UART Display - Timer](./images/app_timer.png?raw=true)
