# 2 · Floorplan and Placement

[🏠 Home](../README.md) · **← Prev** [1 · Basics and Synthesis](01_openlane_basics_and_synthesis.md) · **Next →** [3 · Custom Inverter Cell](03_custom_inverter_cell.md)

This chapter sets the die and core size, places I/O pins, tap and decap cells and the power grid, and then places the standard cells.

---

## 2.1 What floorplanning decides

- **Die and core size**, from the core utilization and aspect ratio
- **Pre-placed cells** (macros, IPs) and their locations
- **Decoupling capacitors** around pre-placed cells, which act as local charge reservoirs during switching
- **Power planning**: VDD/VSS rings and straps, so that no region starves
- **Pin placement** of the I/O ports around the core
- **Placement blockages**: areas where logic cells must not go

## 2.2 Run the floorplan

```tcl
run_floorplan
```

If `run_floorplan` fails (it does in the workshop VM after a custom cell is added; see [Chapter 5](05_custom_cell_in_openlane.md)), run the individual steps:

```tcl
init_floorplan
place_io
tap_decap_or
```

<p align="center"><img src="../images/02_floorplan_placement/floorplan_config.png" width="80%"><br><em>Floorplan settings picked up from the configuration</em></p>

<p align="center"><img src="../images/02_floorplan_placement/floorplan_pdn_log.png" width="80%"><br><em>End of the floorplan run: PDN generated successfully</em></p>

<p align="center"><img src="../images/02_floorplan_placement/floorplan_complete.png" width="80%"><br><em>Floorplan complete</em></p>

<p align="center"><img src="../images/02_floorplan_placement/floorplan_log_1.png" width="45%"> <img src="../images/02_floorplan_placement/floorplan_log_2.png" width="45%"><br><em>Exploring the floorplan logs and reports</em></p>

## ✅ Exercise: die area

The floorplan DEF gives the die area in database units (1000 per µm):

```
DIEAREA ( 0 0 ) ( 660685 671405 )
```

$$\text{Die area} = 660.685\ \mu m \times 671.405\ \mu m \approx \mathbf{443{,}587\ \mu m^2}$$

## 2.3 View the floorplan in Magic

Run this from `runs/<RUN_TAG>/results/floorplan/`:

```bash
magic -T ~/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech \
      lef read ../../tmp/merged.lef \
      def read picorv32a.floorplan.def &
```

> **Magic tips:** press `s` to select, `v` to fit the view, and `z` to zoom. Type `what` in the tkcon window to identify the selected object.

<p align="center"><img src="../images/02_floorplan_placement/floorplan_layout.png" width="80%"><br><em>Floorplan layout</em></p>

<p align="center"><img src="../images/02_floorplan_placement/decap_cells.png" width="45%"> <img src="../images/02_floorplan_placement/preplaced_cells.png" width="45%"><br><em>Left: decap cells · Right: pre-placed cells</em></p>

> **Experiment:** `set ::env(FP_IO_MODE) 2` followed by `run_floorplan` changes how the I/O pins are distributed. Compare the pin placement with the default.

## 2.4 Placement

Placement binds the netlist to physical cells and optimizes their positions for wire length and capacitance. Long nets get repeaters (buffers) to keep slew under control, at the cost of extra area.

```tcl
run_placement
```

This runs global placement followed by detailed (legalized) placement. View the result from `runs/<RUN_TAG>/results/placement/`:

```bash
magic -T ~/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech \
      lef read ../../tmp/merged.lef \
      def read picorv32a.placement.def &
```

<p align="center"><img src="../images/02_floorplan_placement/placement_1.png" width="45%"> <img src="../images/02_floorplan_placement/placement_2.png" width="45%"><br><em>Placement results</em></p>

<p align="center"><img src="../images/02_floorplan_placement/placed_cells.png" width="45%"> <img src="../images/02_floorplan_placement/placed_cells_zoom.png" width="45%"><br><em>Standard cells placed in rows</em></p>

---

**← Prev** [1 · Basics and Synthesis](01_openlane_basics_and_synthesis.md) · **Next →** [3 · Custom Inverter Cell](03_custom_inverter_cell.md)
