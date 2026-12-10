<h1 align="center">RTL to GDSII with OpenLane: A Hands-On Guide</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Flow-OpenLane-blue" alt="OpenLane">
  <img src="https://img.shields.io/badge/PDK-SkyWater%20130nm-orange" alt="Sky130">
  <img src="https://img.shields.io/badge/Design-picorv32a%20(RISC--V)-green" alt="picorv32a">
  <img src="https://img.shields.io/badge/Program-VSD%20×%20NASSCOM-lightgrey" alt="VSD x NASSCOM">
</p>

<p align="center">
A step-by-step walkthrough of the open-source physical design flow. It takes the <b>picorv32a</b> RISC-V core from RTL to a routed, timing-clean layout on the <b>SkyWater 130 nm</b> PDK, including designing a <b>custom standard cell</b> and placing it in the design.<br>
It is based on my work in the <i>Digital VLSI SoC Design and Planning</i> program by VSD and NASSCOM.
</p>

<p align="center"><img src="https://github.com/user-attachments/assets/8d78d017-2779-49ac-999c-370e2956e27b" width="80%"></p>

---

## 📚 Chapters

| # | Chapter | What you do | Key commands |
|---|---|---|---|
| 1 | [OpenLane Basics and Synthesis](guide/01_openlane_basics_and_synthesis.md) | Start the interactive flow, prepare the design, synthesize | `prep`, `run_synthesis` |
| 2 | [Floorplan and Placement](guide/02_floorplan_and_placement.md) | Set the die/core, I/O pins, tap/decap cells and PDN; place cells; view them in Magic | `run_floorplan`, `run_placement` |
| 3 | [Custom Inverter Cell](guide/03_custom_inverter_cell.md) | Characterization theory; extract an inverter from Magic, simulate it in ngspice, measure its timing | `extract`, `ext2spice`, `ngspice` |
| 4 | [Magic DRC Labs](guide/04_magic_drc_labs.md) | Find and fix missing DRC rules in the Sky130 tech file | `drc check`, `tech load` |
| 5 | [Custom Cell in OpenLane](guide/05_custom_cell_in_openlane.md) | Write a LEF, plug the cell into `picorv32a`, trade area for timing | `lef write`, `add_lefs` |
| 6 | [STA and Clock Tree Synthesis](guide/06_sta_and_cts.md) | Fix setup timing in OpenSTA, build the clock tree, check setup and hold in OpenROAD | `sta`, `run_cts`, `openroad` |
| 7 | [PDN, Routing and Post-Route STA](guide/07_pdn_routing_and_post_route_sta.md) | Build the power grid, route with TritonRoute, run timing with parasitics | `gen_pdn`, `run_routing` |

---

## 🔁 The flow at a glance

```mermaid
flowchart LR
    A[RTL<br>picorv32a.v] --> B[Synthesis<br>Yosys + ABC]
    B --> C[Floorplan<br>+ I/O + tap/decap]
    C --> D[Placement<br>global + detailed]
    D --> E[CTS<br>TritonCTS]
    E --> F[PDN<br>gen_pdn]
    F --> G[Routing<br>TritonRoute]
    G --> H[Post-route STA<br>OpenROAD + SPEF]
    H --> I[GDSII<br>Magic]
    X[Custom cell<br>Magic → LEF + LIB] -.-> B
    S[STA<br>OpenSTA] -.-> B
    S -.-> E
```

---

## 📊 Results summary

| Stage | Metric | Result |
|---|---|---|
| Synthesis | Flip-flop ratio | 1613 / 14876 = **10.84%** |
| Floorplan | Die area | 660.685 × 671.405 µm = **443,587 µm²** |
| Custom inverter | Rise / fall transition | 0.0611 ns / 0.0590 ns |
| Custom inverter | Rise / fall delay | 0.0032 ns / 0.0366 ns |
| Synthesis strategy | `AREA 0` → `DELAY 0` | WNS −23.89 → **0.00 ns**; area 147,713 → 196,833 µm² |
| Pre-CTS STA | Slack after fanout and cell fixes | −2.68 ns (handed on to CTS) |
| Post-CTS STA | Hold / setup slack | **0.1407 ns / 5.2886 ns** ✅ (after the clock buffer fix) |
| Routing | DRC violations | **0** ✅ |

---

## ⚡ Command cheat sheet

The whole interactive flow, in order. `<RUN_TAG>` is the run folder name, such as `20-08_02-38`.

```tcl
# start (in the OpenLane root)
docker
./flow.tcl -interactive
package require openlane 0.9

# prepare the design, including the custom cell's LEF
prep -design picorv32a -tag <RUN_TAG> -overwrite
set lefs [glob $::env(DESIGN_DIR)/src/*.lef]
add_lefs -src $lefs

# synthesis, optimized for timing
set ::env(SYNTH_STRATEGY) "DELAY 0"
set ::env(SYNTH_SIZING) 1
run_synthesis

# floorplan and placement
init_floorplan
place_io
tap_decap_or
run_placement

# clock tree
run_cts

# power grid and routing
gen_pdn
run_routing
```

Open any stage's DEF in Magic (from `runs/<RUN_TAG>/results/<stage>/`):

```bash
magic -T <PDK>/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.lef def read picorv32a.<stage>.def &
```

---

## 📁 Repository layout

```
├── README.md                 ← you are here
├── guide/                    ← the 7 chapters
├── images/                   ← screenshots used in chapters 1–3
└── cells/
    └── sky130_inv.spice      ← extracted and edited SPICE deck of the custom inverter
```

## 🛠 Tools

| Stage | Tool |
|---|---|
| Flow orchestration | OpenLane |
| Synthesis | Yosys, ABC |
| Floorplan, placement, CTS, PDN | OpenROAD |
| Routing | TritonRoute |
| Timing | OpenSTA |
| Layout, DRC, extraction | Magic |
| Circuit simulation | ngspice |

## 🙏 Acknowledgements

- [VLSI System Design (VSD)](https://www.vlsisystemdesign.com/) and Kunal Ghosh, for the program and lab setup
- NASSCOM, for the *Digital VLSI SoC Design and Planning* program
- Nickson Jose, for [vsdstdcelldesign](https://github.com/nickson-jose/vsdstdcelldesign)
- The [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) and [SkyWater PDK](https://github.com/google/skywater-pdk) communities
