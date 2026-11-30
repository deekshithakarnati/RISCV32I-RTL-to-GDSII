# 32-Bit RISC-V (RV32I) Microprocessor — RTL-to-GDSII

A custom 32-bit RISC-V (RV32I) processor designed in Verilog HDL and taken through the complete open-source ASIC physical design flow—from RTL synthesis to a DRC- and LVS-clean GDSII layout—using **OpenLane** and the **SkyWater 130nm (`sky130A`) PDK**.

---

## Architecture & RTL Modules (`src/`)

* **`cpu.v`** — Top-level processor module (`DESIGN_NAME: "cpu"`) integrating the datapath, control signals, and 32-bit `debug_out[31:0]` interface
* **`fetch.v`** — Program Counter (PC) and instruction fetch logic
* **`decoder.v`** — RV32I instruction decoder and control unit
* **`regfile.v`** — 32-bit general-purpose register file
* **`alu.v`** — 32-bit Arithmetic Logic Unit

---

## Toolchain & Flow Configuration

* **EDA Flow:** OpenLane v1.0.2 (Yosys, OpenROAD, TritonCTS, TritonRoute, OpenSTA, Magic, Netgen, KLayout)
* **Process Node:** SkyWater 130nm (`sky130_fd_sc_hd`)
* **Synthesis Strategy:** `AREA 0` | **Floorplan Utilization:** `50%` (`53.03%` post-placement) | **Aspect Ratio:** `1:1`
* **Target Clock:** `10.0 ns` (`100.0 MHz`) on port `clk`
* **Sign-Off Run:** `runs/RUN_2026.11.29_07.31.31/` (Total flow runtime: `1m 43s`)

---

## Physical Design PPA & Sign-Off Summary (`metrics.csv`)

| Category | Metric | Value | Source Key (`metrics.csv`) |
| :--- | :--- | :--- | :--- |
| **Area & Cells** | **Die Area** | `19,807.18 µm²` (`0.01981 mm²`) | `DIEAREA_mm^2` |
| | **Core Area** | `15,202.08 µm²` | `CoreArea_um^2` |
| | **Synthesized Cells** | `707` (`899` post-CTS/buffering logic cells) | `synth_cell_count` / `NonPhysCells` |
| | **Total Placed Cells** | `2,043` *(899 logic + 590 decap + 211 welltap + 343 fill)* | `TotalCells` |
| **Timing** | **Target Clock Period** | `10.0 ns` (`100.0 MHz`) | `CLOCK_PERIOD` |
| | **Critical Path Delay** | `4.71 ns` *(~212.3 MHz max theoretical frequency)* | `critical_path_ns` |
| | **Post-SPEF WNS / TNS** | `0.0 ns` / `0.0 ns` (0 setup/hold violations) | `spef_wns` / `spef_tns` |
| **Power (Typical)** | **Internal Power** | `0.00106 µW` | `power_typical_internal_uW` |
| | **Switching Power** | `0.00043 µW` | `power_typical_switching_uW` |
| | **Leakage Power** | `5.39 × 10⁻⁹ µW` | `power_typical_leakage_uW` |
| | **Total Typical Power** | `0.00149 µW` (`1.49 nW`) | Sum of typical components |
| **Routing & Sign-Off** | **Total Wirelength / Vias** | `18,784 µm` / `5,561` vias | `wire_length` / `vias` |
| | **DRC & Antenna Errors** | `0` Magic DRC, `0` TritonRoute, `0` Antenna | `Magic_violations` / `tritonRoute_violations` |
| | **LVS Sign-Off** | `0` errors (Netlist matches layout) | `lvs_total_errors` |

---

## Physical Layout (KLayout GDSII)

<img width="1915" height="1020" alt="physical_layout" src="https://github.com/user-attachments/assets/4da725f7-01f9-4349-99e4-0b8fdca5217a" />

---

## How to Reproduce

```bash
cd ~/OpenLane
make mount
./flow.tcl -design RISCV_Project
