# 5 · Plugging the Custom Cell into OpenLane

[🏠 Home](../README.md) · **← Prev** [4 · Magic DRC Labs](04_magic_drc_labs.md) · **Next →** [6 · STA and Clock Tree Synthesis](06_sta_and_cts.md)

Place and route doesn't need the transistors inside a cell. It only needs the cell's outline, pins and blockages. That abstract view is the **LEF**, and it also protects the IP. This chapter turns the inverter layout into a LEF, adds it to `picorv32a`, and re-runs synthesis, floorplan and placement with the cell in the design.

---

## 5.1 Two rules the layout must follow

1. **Input and output ports must sit on the intersection of the horizontal and vertical routing tracks**, so the router can reach them.
2. **The cell width must be an odd multiple of the horizontal track pitch, and the cell height an odd multiple of the vertical track pitch.**

The track pitches come from `pdks/sky130A/libs.tech/openlane/sky130_fd_sc_hd/tracks.info`. For `li1`, the x pitch is **0.46 µm** and the y pitch is **0.34 µm**.

<p align="center"><img src="https://github.com/user-attachments/assets/1ef3d8bf-9e24-44dd-954e-7345609f80c0" width="80%"><br><em>tracks.info</em></p>

Set Magic's grid to match the tracks (tkcon), then check the ports against the grid:

```tcl
grid 0.46um 0.34um 0.23um 0.17um
```

<p align="center"><img src="https://github.com/user-attachments/assets/dfdd9266-0b6c-41b0-ac7a-5d8fb62f4fd8" width="80%"><br><em>Checking the ports and the cell width against the track grid</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/d518011e-ef3e-4d6b-b2d0-ad74a06ae127" width="45%"> <img src="https://github.com/user-attachments/assets/9071f0ef-32f4-42bd-a645-a3fc7cbb7de0" width="45%"><br><em>Checking the cell dimensions against the grid</em></p>

## 5.2 Define the ports and write the LEF

For each label (`A`, `Y`, `VPWR`, `VGND`), use *Edit → Text* to make it a port and set its class (input, output, inout) and use (signal, power, ground). Then save the cell and write the LEF:

```tcl
save sky130_rohang.mag
lef write
```

<p align="center"><img src="https://github.com/user-attachments/assets/57c42b6f-5c79-4db5-8985-e5285f3ced5a" width="80%"><br><em>Writing the LEF</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/4904538e-fa4c-4d9b-a6ea-1e73762bbb67" width="80%"><br><em>The extracted cell</em></p>

## 5.3 Add the cell to the design

Copy the LEF, and the characterized libraries that contain the cell's timing, into the design's `src` folder:

```bash
OL=~/Desktop/work/tools/openlane_working_dir/openlane
cp sky130_rohang.lef $OL/designs/picorv32a/src/
cp libs/sky130_fd_sc_hd__*.lib $OL/designs/picorv32a/src/
```

Point the design configuration (`designs/picorv32a/config.tcl`) at these libraries and LEFs:

```tcl
set ::env(LIB_SYNTH)   "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__typical.lib"
set ::env(LIB_FASTEST) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__fast.lib"
set ::env(LIB_SLOWEST) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__slow.lib"
set ::env(LIB_TYPICAL) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__typical.lib"
set ::env(EXTRA_LEFS)  [glob $::env(OPENLANE_ROOT)/designs/$::env(DESIGN_NAME)/src/*.lef]
```

<p align="center"><img src="https://github.com/user-attachments/assets/0559ae21-a16c-4029-9354-3d318d793b5a" width="80%"><br><em>config.tcl</em></p>

## 5.4 Re-run synthesis with the custom cell

```tcl
prep -design picorv32a -tag <RUN_TAG> -overwrite
set lefs [glob $::env(DESIGN_DIR)/src/*.lef]
add_lefs -src $lefs
run_synthesis
```

<p align="center"><img src="https://github.com/user-attachments/assets/b1244542-58d7-4475-b6e7-89ad4ccbf2d7" width="80%"><br><em>Running synthesis</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/21263085-2018-499a-a1a2-640e296cf9d0" width="45%"> <img src="https://github.com/user-attachments/assets/df51b846-1d54-47fd-84ef-be88216f9fc2" width="45%"><br><em>The custom cell in the synthesized netlist (left) and in the synthesis log (right)</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/d611627e-19c2-4be0-beb9-feb16b1c779b" width="80%"><br><em>Synthesis successful</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/dd583e97-2428-4653-b106-c3649c63824b" width="80%"><br><em>Pre-layout timing</em></p>

## 5.5 Trade area for timing

The default strategy optimizes for area, and the timing fails. Switch to a delay-oriented strategy and turn on buffering and gate sizing:

```tcl
echo $::env(SYNTH_STRATEGY)
set ::env(SYNTH_STRATEGY) "DELAY 0"
set ::env(SYNTH_BUFFERING) 1
set ::env(SYNTH_SIZING) 1
run_synthesis
```

<p align="center"><img src="https://github.com/user-attachments/assets/8e023432-fd70-4090-be61-1e146e086498" width="80%"><br><em>Changing the synthesis strategy</em></p>

| Strategy | Chip area (µm²) | TNS (ns) | WNS (ns) |
|---|---|---|---|
| `AREA 0` | 147,712.92 | −711.59 | −23.89 |
| `DELAY 0` | 196,832.53 | **0.00** | **0.00** |

Timing now closes, for about 33% more area.

<p align="center"><img src="https://github.com/user-attachments/assets/7f659ac7-e8db-4e8f-a8e4-1d880f131eb5" width="45%"> <img src="https://github.com/user-attachments/assets/3c9b41be-3b7a-4838-a19e-b2b4b7ac4aeb" width="45%"><br><em>Synthesis buffering and sizing settings</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5841f2d1-412e-44f9-b9ff-eeb576bfa32b" width="80%"><br><em>Settings applied</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/a46033f8-a6ef-4963-8e3e-c93f0f768db8" width="80%"><br><em>Synthesis re-run: the custom cell is in merged.lef</em></p>

## 5.6 Floorplan and place with the custom cell

`run_floorplan` fails in the workshop VM at this point, so run the steps individually:

```tcl
init_floorplan
place_io
tap_decap_or
run_placement
```

<p align="center"><img src="https://github.com/user-attachments/assets/a0669636-4ea6-4884-a779-805ef45258c4" width="80%"><br><em>Floorplan done</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/ddc21f9c-4d55-4198-a527-0d1724f52c0d" width="45%"> <img src="https://github.com/user-attachments/assets/c601d0ae-345c-4def-80d4-2bd3d1bf3c35" width="45%"><br><em>Placement done</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/7462d9dd-d203-4f93-83c0-45a232023fc6" width="80%"><br><em>The custom inverter (sky130_rohang) in the placed layout</em></p>

---

**← Prev** [4 · Magic DRC Labs](04_magic_drc_labs.md) · **Next →** [6 · STA and Clock Tree Synthesis](06_sta_and_cts.md)
