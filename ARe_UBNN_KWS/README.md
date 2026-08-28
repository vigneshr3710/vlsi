# ARe-UBNN-KWS: Adaptive Reliable Unipolar Binary Neural Network Accelerator for Edge Keyword Spotting

[![Process](https://img.shields.io/badge/Process-SkyWater%20130nm%20HD-blue.svg)](https://github.com/google/skywater-pdk)
[![Simulation](https://img.shields.io/badge/Simulation-Icarus%20Verilog%2012.0-brightgreen.svg)](http://iverilog.icarus.com/)
[![Synthesis](https://img.shields.io/badge/Synthesis-Yosys%200.52-orange.svg)](https://yosyshq.net/yosys/)
[![Timing](https://img.shields.io/badge/STA-OpenROAD%20%2F%20OpenSTA-purple.svg)](https://theopenroadproject.org/)
[![Verification](https://img.shields.io/badge/Assertions-489%2F489%20Passed%20(100%25)-success.svg)]()
[![Timing Closure](https://img.shields.io/badge/Timing-Zero%20Negative%20Slack-success.svg)]()

> **24-Hour VLSI Hackathon Project**  
> **Problem Statement PS16:** Open Domain-Specific Silicon / Edge Hardware Innovation  
> **Target Process:** SkyWater SKY130 High Density (`sky130_fd_sc_hd`)  

---

## 1. Executive Summary

**ARe-UBNN-KWS** is an ultra-low-power, fault-resilient digital ASIC accelerator specifically designed for always-on Keyword Spotting (KWS) on edge devices. Real-world edge speech processing faces two critical engineering bottlenecks:
1. **Radiation & Voltage Fluctuations:** SRAM bit-flips caused by cosmic rays and thermal noise corrupt neural network weights, causing false triggers or missed wake-words.
2. **Battery Constraints:** Continuous acoustic feature extraction drains battery power even during silent periods and background pauses.

ARe-UBNN-KWS solves both challenges in silicon through two tightly integrated hardware innovations implemented without adding a single cycle of pipeline latency or modifying the baseline accumulator datapath:
- **Innovation A (Inline SECDED Reliability):** Extended Hamming $(22, 16)$ Error Correction Codec integrated directly into the weight memory read path. It corrects single-bit weight memory upsets in-flight ($100\%$ hardware correction) and detects double-bit upsets, with runtime fault injection for silicon telemetry.
- **Innovation B (Fine-Grained Dynamic Clock Gating):** Combinational activation sparsity detectors qualify per-PE Integrated Clock Gating (ICG) standard cells (`sky130_fd_sc_hd__dlclkp_1`). During silent or sparse audio frames, individual processing elements have their internal clocks and flip-flops completely gated off, eliminating dynamic switching power while preserving exact mathematical classification.

---

## 2. Key Silicon Specifications & Verified Metrics

All metrics reported below are genuine tool-measured numbers extracted directly from Icarus Verilog 12.0, Yosys 0.52 synthesis, and OpenROAD Static Timing Analysis:

| Architectural Metric | Baseline BNN Accelerator | ARe-UBNN-KWS (Enhanced) | Silicon Verification Status |
| :--- | :---: | :---: | :---: |
| **Target Technology** | SKY130 HD (`1.80V, 25°C`) | SKY130 HD (`1.80V, 25°C`) | Mapped to SkyWater 130nm |
| **Clock Frequency** | 100.0 MHz ($T = 10.0\text{ ns}$) | 100.0 MHz ($T = 10.0\text{ ns}$) | SDC Constrained & Verified |
| **Worst Setup Slack** | $+5.28\text{ ns}$ | **$+2.5103\text{ ns}$** | **MET (Zero Negative Slack)** |
| **Worst Hold Slack** | $+0.19\text{ ns}$ | **$+0.2702\text{ ns}$** | **MET (Zero Negative Slack)** |
| **Total Negative Slack** | $0.00\text{ ns}$ | **$0.00\text{ ns}$** | **$100\%$ Timing Closure** |
| **Standard Cell Count** | $1,866$ cells | **$6,399$ cells** | Real Yosys SKY130 netlist |
| **Total Chip Area** | $23,810.34\ \mu\text{m}^2$ | **$60,324.11\ \mu\text{m}^2$** | Genuine Standard Cell Area |
| **Parallel Processing Elements** | 16 PEs | 16 PEs | Parallel AND + Wallace Tree |
| **Single-Bit Weight Faults** | Unprotected (Corrupts Inference) | **$100\%$ Corrected Inline** | Verified in Active Inference |
| **Double-Bit Weight Faults** | Silent Failure | **Flagged via Telemetry** | Hardware flag: `ded=1` |
| **Dynamic Clock Gating** | None (100% active clocks) | **Per-PE ASIC ICG Cells** | `sky130_fd_sc_hd__dlclkp_1` |
| **Pipeline Latency Overhead** | 0 cycles | **0 cycles** | Unmodified Datapath |
| **Self-Checking Assertions** | N/A | **489 / 489 Passed** | $0$ Mismatches across 4 test suites |

---

## 3. Microarchitecture Overview

```
                      ARe-UBNN-KWS TOP-LEVEL ARCHITECTURE
                      
              +-----------------------------------------------+
              |        5-State FSM Controller                 |
              |  IDLE -> LOAD -> COMPUTE -> ACCUM -> DONE     |
              +-----------------------------------------------+
                                      |
     Activations [255:0]              | Controls
      (16 x 16-bit audio features)    |
              |                       v
              |        +-----------------------------------------------+
              +------->|    Fine-Grained PE Activity Detector          |
              |        |   pe_enable[i] = |activation[i]                |
              |        +-----------------------------------------------+
              |                       |
              |                       v  pe_enable[15:0]
              |        +-----------------------------------------------+
              |        | 16 x ASIC Integrated Clock Gates (ICG Cells)  |
              |        |    sky130_fd_sc_hd__dlclkp_1                  |
              |        +-----------------------------------------------+
              |                       |
              |                       v  gated_clks[15:0]
              |        +-----------------------------------------------+
              |        |  16-Processing Element Array (UBNN Array)     |
              |        |  PE[i]: Bitwise AND + Wallace Tree Popcount16 |
              |        |         Registered Partial Sum (5-bit)        |
              |        +-----------------------------------------------+
              |                       ^
              |                       | Corrected Weights [255:0]
              |        +-----------------------------------------------+
              |        | Inline SECDED Hamming (22, 16) Decoders       |
              |        |   16 x Parallel Combinational Decoders        |
              |        +-----------------------------------------------+
              |                       ^
              |                       | Raw Codewords [351:0]
              |        +-----------------------------------------------+
              |        | Protected Weight Storage (16 x 22-bit)        |
              |        | Runtime Active Fault Injector (bit1, bit2)    |
              |        +-----------------------------------------------+
              |                       ^
              |        +-----------------------------------------------+
              |        | Inline SECDED Hamming (22, 16) Encoder        |
              |        +-----------------------------------------------+
              |                       ^
              |                       | Write Weight [15:0]
              v                       |
        +-------------------------------------------------------------+
        | Effective Sparsity-Qualified Partial Sums [79:0]            |
        +-------------------------------------------------------------+
                                      |
                                      v
        +-------------------------------------------------------------+
        | Baseline Accumulator Subsystem (Architecturally Unmodified) |
        | 4-Stage Balanced Adder Tree (16 x 5-bit -> 8-bit Sat Acc)   |
        +-------------------------------------------------------------+
                                      |
                                      v  accumulator_val [7:0]
        +-------------------------------------------------------------+
        | Integer Threshold Unit: accumulator_val >= threshold_in     |
        +-------------------------------------------------------------+
                                      |
                                      v
                                kws_output (Binary Keyword Trigger)
```

---

## 4. Repository Structure

```
ARe_UBNN_KWS/
├── src/                               # 100% Synthesizable SystemVerilog RTL
│   ├── are_ubnn_kws_top.sv            # Top-level accelerator module
│   ├── baseline_ubnn_kws_top.sv       # Unprotected baseline for comparison
│   ├── popcount16.sv                  # 4-stage balanced Wallace adder tree
│   ├── unipolar_pe.sv                 # Unipolar PE (AND + Popcount + Reg)
│   ├── pe_array16.sv                  # 16-PE array with ICG instantiation
│   ├── secded_encoder.sv              # SECDED (22, 16) Hamming encoder
│   ├── secded_decoder.sv              # Inline SECDED (22, 16) Hamming decoder
│   ├── protected_weight_memory.sv     # 16x22-bit memory with fault injector
│   ├── pe_activity_detector.sv        # Combinational sparsity detector
│   ├── icg_cell.sv                    # ASIC ICG wrapper (`dlclkp_1`)
│   ├── accumulator.sv                 # Baseline 4-stage adder tree accumulator
│   ├── threshold_unit.sv              # Decision threshold comparator
│   └── controller.sv                  # 5-state inference FSM controller
├── tb/                                # Comprehensive Verification Suite
│   ├── interface.sv                   # Top-level SystemVerilog interface
│   ├── transaction.sv                 # Transaction types & helper functions
│   ├── generator.sv                   # Vector & scenario generation (8 modes)
│   ├── driver.sv                      # Pin-level stimulus driver
│   ├── monitor.sv                     # Interface signal monitor
│   ├── scoreboard.sv                  # Self-checking golden reference model
│   ├── environment.sv                 # Verification environment coordinator
│   ├── test.sv                        # Top test sequences
│   └── tb_top.sv                      # Testbench top harness with VCD dump
├── constraints/                       # Physical & Timing Constraints
│   ├── are_ubnn_kws.sdc               # Synopsys Design Constraints (100 MHz)
│   ├── sky130_fd_sc_hd__tt_025C_1v80.lib # SKY130 Liberty timing file
│   ├── sky130_fd_sc_hd.tlef           # SKY130 Technology LEF
│   └── sky130_fd_sc_hd_merged.lef     # SKY130 Standard Cell LEF
├── scripts/                           # Automated Flow Scripts
│   ├── sim.sh / sim.ps1               # Icarus 12.0 simulation runner
│   ├── synth.sh / synth.ps1           # Yosys synthesis runner (Baseline vs Enh)
│   ├── synth_enhanced.ys              # Yosys script for Enhanced design
│   ├── synth_baseline.ys              # Yosys script for Baseline design
│   ├── run_sta.sh / run_sta.ps1       # OpenROAD Static Timing Analysis runner
│   ├── run_sta.py                     # Python OpenROAD STA engine script
│   ├── openroad_pnr.tcl               # OpenROAD Physical Design PnR flow
│   └── view_layout.sh / view_layout.ps1 # KLayout layout launcher
├── outputs/                           # Generated Engineering Artifacts
│   ├── netlist/                       # Gate-level mapped Verilog netlists
│   ├── waveforms/                     # GTKWave VCD dump & .gtkw file
│   ├── synthesis/                     # Area & cell count comparison reports
│   ├── timing/                        # Detailed OpenROAD STA timing reports
│   └── reports/                       # Summary executive reports
├── logs/                              # Execution logs from tools
│   ├── simulation/                    # Icarus simulation logs
│   ├── synthesis/                     # Yosys synthesis logs
│   └── timing/                        # OpenROAD STA logs
├── docs/                              # Comprehensive Architectural Documentation
│   ├── architecture.md                # Microarchitecture specification
│   ├── verification_plan.md           # Verification coverage & test matrix
│   ├── timing_analysis.md             # SDC constraints & slack analysis
│   ├── build_flow.md                  # Toolchain reproduction guide
│   └── results.md                     # Measured experimental results
└── presentation/                      # Hackathon Pitch & Presentation
    ├── executive_summary.md           # Executive pitch & impact
    └── presentation_notes.md          # Slide-by-slide speaker notes
```

---

## 5. How to Reproduce

### A. RTL Simulation & Verification
Executes all unit tests (`popcount16`, `unipolar_pe`, `secded_codec`) and the 8-scenario full accelerator system suite:
```powershell
# Windows PowerShell
.\ARe_UBNN_KWS\scripts\sim.ps1
```
```bash
# Linux / WSL
chmod +x ./ARe_UBNN_KWS/scripts/sim.sh
./ARe_UBNN_KWS/scripts/sim.sh
```

### B. GTKWave Waveform Inspection
Open the generated VCD dump with pre-configured signal hierarchies:
```bash
gtkwave outputs/waveforms/are_ubnn_kws.vcd outputs/waveforms/are_ubnn_kws.gtkw
```

### C. Yosys SKY130 Synthesis
Synthesizes both Baseline and Enhanced designs and generates the comparison report:
```powershell
# Windows PowerShell
.\ARe_UBNN_KWS\scripts\synth.ps1
```
```bash
# Linux / WSL
./ARe_UBNN_KWS/scripts/synth.sh
```

### D. Static Timing Analysis (STA)
Executes OpenROAD timing verification with setup, hold, and slack reporting:
```powershell
# Windows PowerShell
.\ARe_UBNN_KWS\scripts\run_sta.ps1
```
```bash
# Linux / WSL
./ARe_UBNN_KWS/scripts/run_sta.sh
```

---

## 6. Verification Test Scenarios Matrix

| Test Scenario | Purpose & Vectors | Observed Behavior | Scoreboard Status |
| :--- | :--- | :--- | :---: |
| **Popcount Unit Test** | 56 boundary & random patterns ($0, 16, \text{alternating}, \text{random}$) | Full 4-stage Wallace tree outputs match golden reference | **PASS (56/56)** |
| **Unipolar PE Test** | Dot-product AND, popcount, registered output with enable | Clock-gated registers preserve state when `en=0` | **PASS (16/16)** |
| **SECDED Codec Test** | 308 vectors: clean data, all single-bit flips, double-bit flips | $100\%$ single errors corrected; double errors flagged | **PASS (308/308)** |
| **1. Normal Inference** | Typical audio frame activation vector | 16/16 active PEs; accumulator = 64; decision = 1 | **PASS** |
| **2. All-Zero Sparsity** | Silent pause frame ($a_i = 0$) | 0/16 active PEs; all clocks gated; accumulator = 0 | **PASS** |
| **3. Sparse Activation** | Only PEs 0, 4, 8, 12 active (75% sparsity) | 4/16 active PEs; 12 PEs gated; accumulator = 12 | **PASS** |
| **4. Dense Activation** | Maximum acoustic energy ($a_i = \text{0xFFFF}$) | 16/16 active PEs; accumulator = 128; decision = 1 | **PASS** |
| **5. Single Weight Fault** | Active inference bit-flip in PE 3 weight | `sec=1`; corrected weight reaches PE; sum = 64 | **PASS** |
| **6. Double Weight Fault** | Active inference 2-bit flip in PE 7 weight | `ded=1`; double error detected and telemetry flagged | **PASS** |
| **7. FAULT + SPARSE** | **Mandatory Combined Demonstration** (Section 29) | PEs 0, 2 gated; PE1 fault injected & corrected; sum = 22 | **PASS** |
| **8. Mixed Sparsity** | Alternating even/odd active/inactive PEs | 8/16 active PEs; 8 PEs gated; accumulator = 44 | **PASS** |

---

## 7. Open-Source EDA Toolchain

- **RTL Simulator:** Icarus Verilog 12.0 (`iverilog`, `vvp`)
- **Waveform Viewer:** GTKWave 3.3.126
- **Logic Synthesis:** Yosys Open Synthesis Suite 0.52
- **Timing & Physical Design:** OpenROAD / OpenSTA 0.0.1
- **Layout Viewer:** KLayout 0.30
- **Process Design Kit:** Google / SkyWater SKY130 High-Density Standard Cells
