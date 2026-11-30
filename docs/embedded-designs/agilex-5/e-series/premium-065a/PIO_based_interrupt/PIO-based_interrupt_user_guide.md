


# PIO-based Interrupt Example Design

## Introduction

The target system may contain many soft peripherals in the FPGA fabric—such as I²C controllers, GPIOs, and UARTs—whose events must reach the Agilex 5 HPS/Linux interrupt framework without consuming one HPS interrupt input per peripheral.

Altera implementation uses `altera_avalon_pio` as a PIO-based interrupt aggregator. Each peripheral interrupt is connected to a dedicated PIO input bit. The PIO produces one parent interrupt toward the HPS; the Linux `gpio-altera` driver exposes the PIO as a cascaded interrupt controller and forwards each event as an individual child IRQ to the leaf driver, such as `i2c-altera`.

## Functional Mapping

| Agilex 5 implementation | Function |
| --- | --- |
| `altera_avalon_pio` input-only PIO | Aggregates interrupt inputs |
| One PIO IRQ toward an HPS `f2s_fpga_irq[]` input | Connects the aggregator to the HPS |
| `gpio-altera` | Handles cascaded IRQs |
| Leaf driver, for example `i2c-altera` | Receives the mapped child IRQ |

`HPS GIC → PIO interrupt controller → peripheral child node`

## Reference Architecture

```text
I2C IRQ[0] ─┐
I2C IRQ[1] ─┼──> PIO input bits ──> PIO IRQ ──> HPS f2s_fpga_irq[n]
I2C IRQ[n] ─┘

I2C IRQ[0] ─┐
I2C IRQ[1] ─┼──> PIO input bits ──> PIO IRQ ──> HPS f2s_fpga_irq[n+1] ──> GIC/Linux
I2C IRQ[n] ─┘

I2C IRQ[0] ─┐
I2C IRQ[1] ─┼──> PIO input bits ──> PIO IRQ ──> HPS f2s_fpga_irq[n+2]
I2C IRQ[n] ─┘
```

```text
I²C and PIO Avalon-MM interfaces ──> HPS lightweight H2F bridge
```

The key rule is to keep every source separate: do not OR the I²C interrupt signals together before they reach the PIO. The PIO input bit becomes the Linux child-interrupt number, so the hardware connection and device-tree mapping must remain consistent.

## Scope and Assumptions

* Target platform: Agilex 5 HPS with an FPGA fabric design based on the matching  Baseline SED.
* Example peripherals: Avalon I²C host controllers, with the pattern extensible to other interrupt-producing fabric IP.
* Software: Linux with the Altera GPIO/PIO and Avalon I²C drivers enabled.
* The HPS lightweight H2F bridge and the selected `f2s_fpga_irq[]` path are available.
* The exact compatible strings, interrupt-cell format, IRQ mapping, and configuration symbols must be checked against the target kernel branch.


## Hardware Integration in Platform Designer

### Prepare the SED Baseline

1. Start from the matching [Agilex 5 Baseline SED 26.1 branch](https://altera-fpga.github.io/rel-26.1/embedded-designs/agilex-5/e-series/premium-065a/gsrd/ug-gsrd-agx5e-premium-065a/), device, board, Quartus version, and Linux baseline.
2. Build the untouched  Baseline SED first and confirm that it boots.
3. Confirm that the HPS lightweight H2F bridge and the HPS FPGA-to-SoC interrupt inputs are present.
4. Keep the `.vds`, Quartus project, generated hardware metadata, FPGA image, DTS, kernel, and DTB tied to the same hardware revision.

### Add One Avalon I²C Instance per Bus

In Platform Designer, add one `altera_avalon_i2c` instance for each soft I²C bus:

* Connect each Avalon-MM slave interface to the HPS lightweight H2F bridge.
* Connect clock and reset to the  Baseline SED peripheral clock/reset domain.
* Export SDA and SCL to the top-level FPGA design.
* Connect each I²C IRQ output to one dedicated PIO input bit.
* Assign unique instance names and non-overlapping Avalon-MM base addresses.
* Configure the required I²C speed and FIFO settings.
* Implement SDA/SCL as bidirectional open-drain signals with the board-required external pull-ups.

The Avalon I²C core is a memory-mapped host-mode controller with interrupt and FIFO support; its documented maximum bit rate is 400 kbit/s.

### Add the PIO Interrupt Aggregator

Add `altera_avalon_pio` and configure it as follows:

* Direction: input-only.
* Width: number of aggregated interrupt sources.
* Edge capture: enabled.
* Interrupt generation: enabled.
* Avalon-MM interface: connected to the HPS lightweight H2F bridge.
* Each I²C interrupt: connected to a separate PIO input bit.
* PIO IRQ: connected directly to one HPS `f2s_fpga_irq[n]` input.

For example, connect `i2c0.irq` to PIO bit 0 and `i2c1.irq` to PIO bit 1. For a larger design, extend the PIO width and maintain an explicit source-to-bit table for every peripheral.

Do not use PIO-to-PIO cascading. If more than one aggregator is required, connect each PIO directly to a separate HPS FPGA interrupt input rather than nesting PIO interrupt controllers.

The referenced Platform Designer integration includes:

* Added `i2c_32x_subsystem.qsys`.
* Exported I²C serial and IRQ bundle signals.
* Connected the PIO interrupt-concentrator IRQ output to the FPGA interrupt input.


![Platform Designer integration and PIO interrupt mapping](images/PIO_1.png)
![Platform Designer integration and PIO interrupt mapping](images/PIO_2.png)

*Figure 1 and 2: Platform Designer view showing the PIO interrupt concentrator, I²C subsystem connections, exported IRQ bundle, and HPS FPGA interrupt mapping.*

### Generate and Freeze the Hardware Handoff

Before compilation, verify:

* Every I²C instance has a unique name, base address, span, clock/reset, and PIO bit.
* The PIO width equals the number of connected sources.
* No Avalon-MM address ranges overlap.
* No two interrupt sources share a PIO input bit.
* The PIO IRQ is connected to the intended HPS `f2s_fpga_irq[]` input.
* SDA/SCL pins, I/O standards, voltage settings, and pull-ups match the target board.

Regenerate Platform Designer HDL, compile the Quartus project, and collect the final `.sof`/`.rbf`, `.sopcinfo` or equivalent metadata, address map, pin report, and source-to-bit mapping. Use the  Baseline SED-supported flow rather than editing generated HDL.

Create a handoff table before editing Linux:

| Item | Value to record |
| --- | --- |
| PIO base/span | `<PIO_BASE>`, `<PIO_SPAN>` |
| PIO width | `<NUM_SOURCES>` |
| PIO HPS interrupt | `<F2S_SPI_NUMBER>` or generated mapping |
| I²C instance base/span | `<I2C_BASE>`, `<I2C_SPAN>` per instance |
| I²C-to-PIO mapping | `i2c0 → bit 0`, `i2c1 → bit 1`, etc. |

Use the mapping generated for the selected  Baseline SED; do not hard-code a generic IRQ number.

### Device Tree and Linux Driver Integration

#### Device-Tree Hierarchy

The device tree describes both the memory-mapped devices and the interrupt hierarchy:

```dts
/* Parent is the HPS GIC node used by this  Baseline SED. */
i2c_irq_pio: gpio@<PIO_BASE> {
    compatible = "altr,pio-1.0";
    reg = <0x0 <PIO_BASE> 0x0 <PIO_SPAN>>;
    altr,gpio-bank-width = <<NUM_SOURCES>>;
    altr,interrupt-type = <<PIO_TRIGGER_TYPE>>;
    gpio-controller;
    #gpio-cells = <2>;
    interrupt-controller;
    #interrupt-cells = <2>;
    interrupt-parent = <&intc>;
    interrupts = <GIC_SPI <F2S_SPI_NUMBER> IRQ_TYPE_LEVEL_HIGH>;
};

soft_i2c0: i2c@<I2C0_BASE> {
    compatible = "<generated Avalon I2C compatible>";
    reg = <0x0 <I2C0_BASE> 0x0 <I2C_SPAN>>;
    interrupt-parent = <&i2c_irq_pio>;
    interrupts = <0 IRQ_TYPE_LEVEL_HIGH>;
    status = "okay";
};

soft_i2c1: i2c@<I2C1_BASE> {
    compatible = "<generated Avalon I2C compatible>";
    reg = <0x0 <I2C1_BASE> 0x0 <I2C_SPAN>>;
    interrupt-parent = <&i2c_irq_pio>;
    interrupts = <1 IRQ_TYPE_LEVEL_HIGH>;
    status = "okay";
};
```

Replace every placeholder using values from the final hardware build and the binding for the target Linux branch. In particular:

* The PIO node is the interrupt controller below the HPS GIC.
* Each I²C node uses `interrupt-parent = <&i2c_irq_pio>`.
* The first child interrupt cell identifies the PIO input bit—not the HPS GIC IRQ.
* Do not point the I²C node directly at the HPS GIC; that bypasses the child mapping.
* Do not copy `#interrupt-cells` or interrupt specifiers from another kernel release without checking the target `gpio-altera` binding.

#### Kernel Drivers and Configuration

The validated path reuses existing Linux drivers:

1. `gpio-altera` binds to the PIO and registers it with the GPIO and interrupt-controller frameworks.
2. The PIO driver handles the parent interrupt and identifies the active input bit(s).
3. Each child interrupt is dispatched to the corresponding leaf driver.
4. `i2c-altera` binds to each Avalon I²C node and handles the I²C interrupt/status registers.

Typical configuration symbols are:

```text
CONFIG_GPIO_ALTERA=y
CONFIG_I2C_ALTERA=y
CONFIG_I2C_CHARDEV=y
CONFIG_GPIO_CDEV=y
```

Use `y` or `m` according to the product boot flow. If modules are selected, include the `.ko` files and module metadata in the root filesystem. The exact symbol names and menu locations can vary by kernel branch, so confirm the final `.config` rather than relying on an older defconfig.

#### Build and Deploy

Build the kernel and DTB with the same source revision and board configuration used for the FPGA image. Deploy the matching kernel Image, board DTB, modules, and FPGA `.sof`/`.rbf` according to the  Baseline SED boot flow.

Do not mix a DTB generated for one FPGA image with a different image. The FPGA image and Linux DTB must agree on the memory map, PIO width, source-to-bit mapping, clock/reset relationships, and HPS interrupt connection.

Expected results are:

* The PIO binds to `altera-gpio`.
* `/proc/interrupts` shows separate child entries associated with the PIO.
``` text
root@agilex5e:~# i2cdetect -l
i2c-0   i2c             20010100.i2c                            I2C adapter
i2c-1   i2c             20010140.i2c                            I2C adapter

root@agilex5e:~# grep -Ei 'i2c|pio|gpio|20010100|20010140' /proc/interrupts
 80:          0          0          0          0 altera-gpio   0 Level     20010100.i2c
 81:          0          0          0          0 altera-gpio   1 Level     20010140.i2c
```


## Limitations and Design Rules

* All child IRQs behind one PIO share the PIO hardware trigger type; do not mix sources with incompatible trigger behavior.
* The pattern provides no interrupt prioritization.
* Level-triggered sources must remain asserted until the leaf driver clears the source status.
* Do not use PIO-to-PIO cascading.
* Keep the hardware image, generated metadata, DTS, kernel, and DTB synchronized.

