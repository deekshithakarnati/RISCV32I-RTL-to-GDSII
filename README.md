# 32-Bit RISC-V (RV32I) Microprocessor — RTL-to-GDSII

A custom 32-bit RISC-V (RV32I) processor designed in Verilog HDL and taken through the complete open-source ASIC physical design flow—from RTL synthesis to a DRC-clean GDSII layout—using **OpenLane** and the **SkyWater 130nm (`sky130A`) PDK**.

---

## Architecture & RTL Modules (`src/`)

* **`cpu.v`** — Top-level processor module (`DESIGN_NAME: "cpu"`) integrating the datapath, control signals, and 32-bit `debug_out[31:0]` interface
* **`fetch.v`** — Program Counter (PC) and instruction fetch logic
* **`decoder.v`** — RV32I instruction decoder and control unit
* **`regfile.v`** — 32-bit general-purpose register file
* **`alu.v`** — 32-bit Arithmetic Logic Unit

---

## Toolchain & Flow Configuration

* **EDA Flow:** OpenLane v1.0.2 (Yosys, OpenROAD, TritonCTS, TritonRoute, OpenSTA, Magic, KLayout)
* **Process Node:** SkyWater 130nm (`sky130_fd_sc_hd`)
* **Target Clock Period:** `10.0 ns` (100 MHz) on port `clk`
* **Sign-Off Run:** `runs/RUN_2026.11.29_07.31.31/`

---

## Physical Design PPA Summary (`metrics.csv`)

| Metric | Value | Source Column (`metrics.csv`) |
| :--- | :--- | :--- |
| **Die Area** | `[Paste value]` µm² | `design__die__area` |
| **Core Area** | `[Paste value]` µm² | `design__core__area` |
| **Standard Cell Area** | `[Paste value]` µm² | `design__instance__area` |
| **Clock Period** | `10.0 ns` | `signoff__clk__period` |
| **Setup Worst Slack** | `[Paste value]` ns (0 violations) | `signoff__setup__ws` |
| **Hold Worst Slack** | `[Paste value]` ns (0 violations) | `signoff__hold__ws` |
| **Total Power** | `[Paste value]` W | `signoff__power__total` |
| **DRC Violations** | `0` (Clean Sign-off) | `signoff/drc.rpt` |

---

## Physical Layout (KLayout GDSII)

> *After pushing to GitHub, edit this `README.md` in your browser and drag-and-drop your KLayout `cpu.gds` screenshot right here.*

---

## How to Reproduce

```bash
cd ~/OpenLane
make mount
./flow.tcl -design RISCV_Project