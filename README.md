# 11T SRAM cell for dual-direction in-memory logic and CAM

Transistor-level implementation, in **Cadence Virtuoso at 28 nm**, of the 11T SRAM cell proposed by Wei, Cui, Zhang and Zhang ("An 11T SRAM Cell for the Dual-Direction In-Array Logic/CAM Operations"). One cell supports four modes, plain SRAM, in-memory AND/OR logic, binary CAM and ternary CAM, in **both row and column directions**, so data never has to be transposed between modes.

EE 617 VLSI Design, IIT Gandhinagar, Aug–Nov 2025 · Group 6 · Portfolio page: <https://vignesh-gmaxx.github.io/#sram11t>

<p align="center"><img src="figures/11t-cell-schematic.webp" width="560" alt="11T SRAM cell schematic in Virtuoso"></p>

## What I did

My part of the project (slides 2–21 of the [deck](slides/EE617_11T_SRAM_Group6.pdf)) was the device characterisation, the full 6T baseline design and analysis, the 11T cell sizing and the 8×8 array.

1. **Device characterisation.** Equal drain currents at NMOS W = 100 nm and PMOS W = 190 nm give a mobility ratio of about **1.9**. Extracted **Vtn = 0.285 V** and **Vtp = 0.299 V**.
2. **6T SRAM baseline.** Derived the cell ratio from the read-stability condition (1.40, rounded to **1.5**): pull-down 150 nm, access 100 nm, pull-up 100 nm. Sized a 900 nm precharge PMOS for the bitline capacitance and a write driver with PMOS about twice the NMOS.
3. **Latency and noise margins across corners, VDD and temperature** (tables below), with hold and read SNM from butterfly curves and write margin from a flip-point sweep.
4. **11T cell sizing**, reusing the 6T strategy: N_PD 150 nm, P_PU 100 nm, horizontal and vertical access 100 nm, the read-path pull-down N_R1 150 nm and N_R2/N_R3 100 nm.
5. **8×8 array** of 11T cells with precharge circuits, used by the team for every array-level experiment.

### 6T read and write latency (VDD 0.9 V, TT, 27 °C unless varied)

Read latency runs from word-line activation to a 200 mV bitline difference. Write latency runs from WL at VDD/2 to the cell node crossing VDD/2.

| Condition | Read (ps) | Write (ps) |
|---|---:|---:|
| SS | 185 | 27 |
| SF | 160 | 23 |
| **TT** | **102** | **14** |
| FS | 71 | 11 |
| FF | 66 | 9 |
| VDD 0.8 V | 173 | 23 |
| VDD 1.0 V | 70 | 10 |
| −40 °C | 106 | 15 |
| 0 °C | 104 | 14 |
| 80 °C | 102 | 13 |
| 125 °C | 98 | 13 |

### 6T noise margins (mV)

| Condition | Hold | Read | Write |
|---|---:|---:|---:|
| FF | 303 | 119 | 345 |
| FS | 326 | 87 | 407 |
| **TT** | **327** | **150** | **356** |
| SF | 422 | 186 | 366 |
| SS | 337 | 148 | 385 |
| VDD 0.8 V | 291 | 122 | 278 |
| VDD 0.9 V | 327 | 150 | 321 |
| VDD 1.0 V | 368 | 163 | 356 |
| −40 °C | 353 | 156 | 324 |
| 0 °C | 347 | 139 | 317 |
| 27 °C | 327 | 150 | 321 |
| 80 °C | 326 | 125 | 319 |
| 125 °C | 320 | 122 | 320 |

Values as reported in the deck; the nominal write margin appears as 356 mV in the corner sweep and 321 mV in the VDD and temperature sweeps.

Takeaways: SS with low VDD and low temperature is the latency worst case and FF with high VDD the best; slow-NMOS corners hurt most because NMOS dominates both read and write paths. SF gave the best overall noise margins, and margins shrink with lower VDD or higher temperature.

| Read transient (TT) | Hold SNM butterfly (TT) |
|---|---|
| <img src="figures/6t-read-latency.webp" alt="6T read transient showing BLB discharge"> | <img src="figures/6t-hold-snm.webp" alt="Butterfly curve for hold static noise margin"> |

## Team results

Array-level operations on the 8×8 11T array (credits as in the deck):

- **BCAM and TCAM search** (Panga Viswanadham): in the slow corner (SS), column-wise BCAM search falls from 650 ps with one discharging match line path to 163 ps with four, and row-wise TCAM search takes 650, 325 and 217 ps for one, two and three paths. At TT the TCAM search takes 246, 123 and 82 ps. Search energy is about **0.4–1.8 fJ per bit** across corners.
- **In-memory OR and AND logic** (Sonagiri Thoshith): 8×8 OR at TT in 107 ps and 35.6 fJ, AND in 48 ps and 11.8 fJ, with full process, VDD and temperature sweeps.
- **11T read and 8×8 write/read** (Roshin Gelasious): single-cell read paths and array write/read built from bus-indexed instances.

<p align="center"><img src="figures/8x8-array.webp" width="440" alt="8x8 array of 11T cells in Virtuoso"> <img src="figures/bcam-8x8-array.webp" width="520" alt="8x8 array wired for column-wise BCAM search"></p>

## Files

- [`slides/EE617_11T_SRAM_Group6.pdf`](slides/EE617_11T_SRAM_Group6.pdf): the full 155-slide project deck (images recompressed for size)
- `figures/`: schematic, array and analysis figures used above

## Credits

Team: Govindu Vignesh, Panga Viswanadham, Sonagiri Thoshith, Roshin Gelasious. Advisors: Prof. Joycee M. Mekie and Prof. Dinesh Kumar Sharma, with teaching assistants Pratipati Teja Sivanarayana and Anirudh Sreeram. The cell architecture is from Wei et al., cited above; this repository documents our implementation and analysis of it.
