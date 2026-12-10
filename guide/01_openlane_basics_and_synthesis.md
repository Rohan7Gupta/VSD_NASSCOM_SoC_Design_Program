# 1 · OpenLane Basics and Synthesis

[🏠 Home](../README.md) · **Next →** [2 · Floorplan and Placement](02_floorplan_and_placement.md)

In this chapter you open OpenLane in interactive mode, prepare the `picorv32a` design, and synthesize it to a gate-level netlist built from Sky130 standard cells.

---

## 1.1 The open-source toolchain

OpenLane is not a single tool. It is a set of Tcl scripts that drives a chain of open-source EDA tools (Yosys, OpenROAD, Magic, Netgen and others) through the complete RTL-to-GDSII flow on the open SkyWater 130 nm PDK.

<p align="center"><img src="../images/01_synthesis/open_source_eda_tools.png" width="80%"><br><em>Open-source EDA tools used in the flow</em></p>

<p align="center"><img src="../images/01_synthesis/openlane_asic_flow.png" width="80%"><br><em>OpenLane ASIC flow</em></p>

<p align="center"><img src="../images/01_synthesis/rtl_to_gdsii_flow.png" width="80%"><br><em>RTL-to-GDSII stages</em></p>

## 1.2 Directory layout (workshop VM)

| Path | What it holds |
|---|---|
| `~/Desktop/work/tools/openlane_working_dir/openlane` | OpenLane root (mounted as `/openLANE_flow` inside Docker) |
| `.../openlane/designs/picorv32a/` | The design: `src/` (Verilog, SDC, LIB/LEF) and `config.tcl` |
| `.../openlane/designs/picorv32a/runs/<RUN_TAG>/` | One folder per run: `results/`, `reports/`, `logs/`, `tmp/` |
| `~/Desktop/work/tools/openlane_working_dir/pdks/sky130A/` | The Sky130 PDK (tech files, standard-cell libraries) |

<p align="center"><img src="../images/01_synthesis/openlane_directory.png" width="80%"><br><em>Exploring the OpenLane directory</em></p>

## 1.3 Start the interactive flow

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
docker                        # workshop alias that starts the OpenLane container
./flow.tcl -interactive       # open the OpenLane Tcl shell
```

Inside the OpenLane shell:

```tcl
package require openlane 0.9
prep -design picorv32a        # creates runs/<RUN_TAG>/ and merges the LEFs
```

<p align="center"><img src="../images/01_synthesis/interactive_flow.png" width="80%"><br><em>OpenLane in interactive mode</em></p>

> **Tip:** `prep -design picorv32a -tag <RUN_TAG> -overwrite` reuses an existing run folder instead of creating a new one.

## 1.4 Run synthesis

```tcl
run_synthesis
```

Yosys maps the RTL to Sky130 cells, and ABC optimizes the result. OpenSTA then runs a first timing check.

<p align="center"><img src="../images/01_synthesis/synthesis_result.png" width="80%"><br><em>Synthesis completed</em></p>

The outputs land in the run folder:

| File | Contents |
|---|---|
| `results/synthesis/picorv32a.synthesis.v` | Gate-level netlist |
| `reports/synthesis/*` | Cell counts, area, pre-layout timing |
| `logs/synthesis/*` | Yosys and STA logs |

<p align="center"><img src="../images/01_synthesis/synthesis_output_files.png" width="80%"><br><em>Synthesis output files</em></p>

## ✅ Exercise: flip-flop ratio

Divide the number of D flip-flops in the synthesis report by the total number of cells:

$$\text{Flop ratio} = \frac{1613}{14876} = 0.1084 \approx \mathbf{10.84\%}$$

---

**Next →** [2 · Floorplan and Placement](02_floorplan_and_placement.md)
