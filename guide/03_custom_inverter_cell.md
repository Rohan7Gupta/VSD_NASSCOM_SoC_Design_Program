# 3 · Designing and Characterizing a Custom Inverter Cell

[🏠 Home](../README.md) · **← Prev** [2 · Floorplan and Placement](02_floorplan_and_placement.md) · **Next →** [4 · Magic DRC Labs](04_magic_drc_labs.md)

Before plugging a cell of our own into the flow, this chapter covers how standard cells are designed and characterized. It then extracts a CMOS inverter from its Magic layout, simulates it with ngspice, and measures its timing.

---

## 3.1 Library characterization: the theory

Every standard cell in a library goes through the same flow. Its inputs are the PDK, design rules and specs. The design steps are circuit design, layout and characterization. The outputs are a CDL netlist, GDSII, LEF and a `.lib` file with timing, noise and power data.

<p align="center"><img src="../images/03_cell_characterization/library_characterization.png" width="80%"><br><em>Library characterization and modelling</em></p>

<p align="center"><img src="../images/03_cell_characterization/cell_design_flow.png" width="80%"><br><em>Cell design flow</em></p>

The characterization flow (fed to a tool such as GUNA):

1. Read the device model files
2. Read the extracted SPICE netlist
3. Define the cell's behaviour
4. Read the subcircuit
5. Attach the power supplies
6. Apply the stimulus
7. Set the output load capacitance
8. Give the simulation commands (`.tran`, `.dc`)

<p align="center"><img src="../images/03_cell_characterization/characterization_1.png" width="45%"> <img src="../images/03_cell_characterization/characterization_2.png" width="45%"><br><em>Timing, noise and power characterization output</em></p>

### Timing threshold definitions

<p align="center"><img src="../images/03_cell_characterization/timing_thresholds.png" width="70%"><br><em>Slew and delay thresholds</em></p>

| Quantity | Definition |
|---|---|
| **Propagation delay** | time(out crosses 50%) − time(in crosses 50%) |
| **Transition time** | time to go from 20% to 80% of VDD (rise), or from 80% to 20% (fall) |

<p align="center"><img src="../images/03_cell_characterization/propagation_delay.png" width="45%"> <img src="../images/03_cell_characterization/transition_time.png" width="45%"><br><em>Propagation delay (left) and transition time (right)</em></p>

> A negative delay means the threshold points were chosen badly, or the input slew is far too large for the load.

## 3.2 SPICE deck and device sizing

The SPICE deck defines the connectivity, the device sizes (W/L), the supplies, the stimulus and the load. Changing the PMOS-to-NMOS width ratio moves the switching threshold of the inverter.

<p align="center"><img src="https://github.com/user-attachments/assets/243fac1a-5403-43f9-95ef-16a17d11129e" width="45%"> <img src="https://github.com/user-attachments/assets/ad6b9c8f-195e-4665-aa66-c8ae5d315d97" width="45%"><br><em>SPICE deck (left) and the effect of PMOS/NMOS sizing (right)</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/6f505ddb-5433-4648-9a4f-c6382db3da30" width="80%"><br><em>Sky130 SPICE model file</em></p>

## 3.3 CMOS fabrication in 16 masks (overview)

1. Select the substrate
2. Form the active regions (mask 1)
3. Form the N-well and P-well
4. Form the gate
5. Lightly doped drain (LDD) formation
6. Source and drain formation
7. Contacts and local interconnect
8. Higher metal layers

<p align="center"><img src="https://github.com/user-attachments/assets/2a753413-cf36-4e8e-8363-aefb4638a3f5" width="80%"><br><em>Cross-section of the fabricated CMOS inverter</em></p>

## 3.4 Get the inverter layout

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
git clone https://github.com/nickson-jose/vsdstdcelldesign.git
cd vsdstdcelldesign
cp ~/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech .
magic -T sky130A.tech sky130_inv.mag &
```

<p align="center"><img src="https://github.com/user-attachments/assets/3bca3c4c-e1dc-4e34-80c2-5f866c5dd621" width="80%"><br><em>Inverter layout in Magic with the DRC check</em></p>

## 3.5 Extract the SPICE netlist

In Magic's tkcon window:

```tcl
extract all
ext2spice cthresh 0 rthresh 0
ext2spice
```

<p align="center"><img src="https://github.com/user-attachments/assets/c70c7b72-76e3-4278-9e38-0c5562ced0ec" width="80%"><br><em>Extracting the inverter</em></p>

This produces `sky130_inv.spice`. Edit it so that it can be simulated: set the scale to the layout grid, include the model files, and add the supplies, a pulse input and a transient analysis. The finished deck is in [`cells/sky130_inv.spice`](../cells/sky130_inv.spice):

```spice
.option scale=0.01u
.include ./libs/pshort.lib
.include ./libs/nshort.lib

M1000 Y A VGND VGND nshort_model.0 w=35 l=23 ...
M1001 Y A VPWR VPWR pshort_model.0 w=37 l=23 ...

VDD VPWR 0 3.3V
VSS VGND 0 0V
Va A GND PULSE(0V 3.3V 0 0.1ns 0.1ns 2ns 4ns)

.tran 1n 20n
.control
run
.endc
.end
```

## 3.6 Simulate with ngspice

```bash
ngspice sky130_inv.spice
```

```
plot y vs time a
```

<p align="center"><img src="https://github.com/user-attachments/assets/91802287-fe01-403e-9c6d-6cf58da88a6b" width="80%"><br><em>Transient response</em></p>

> **Spikes in the output?** Increase the load capacitance between `Y` and ground in the SPICE file (for example from 0.02 fF to 0.2 fF) and run the simulation again.

<p align="center"><img src="https://github.com/user-attachments/assets/60b1d784-ff8a-4170-80fd-fc083be46c3f" width="80%"><br><em>Cleaner response after the load change</em></p>

## 3.7 Measure the timing

Click on the waveform to read off (x, y) points. VDD = 3.3 V, so 20% = 0.66 V, 50% = 1.65 V and 80% = 2.64 V.

**Fall transition** (80% → 20%)

<p align="center"><img src="https://github.com/user-attachments/assets/b0b68f66-c476-4ba3-9d0a-db1c30310582" width="45%"> <img src="https://github.com/user-attachments/assets/a5b7786f-b75a-4126-9b1a-fd3c4fdd85f0" width="45%"><br><em>Output at 20% and 80% while falling</em></p>

```
x0 = 2.121e-09, y0 = 2.640   (80%)
x0 = 2.180e-09, y0 = 0.660   (20%)
fall transition = 0.059 ns
```

**Rise transition** (20% → 80%)

<p align="center"><img src="https://github.com/user-attachments/assets/c79888c8-c83f-4a17-aea1-75d71f62cfb1" width="45%"> <img src="https://github.com/user-attachments/assets/9d0a55fb-cf27-420a-8b71-4e68b42fa935" width="45%"><br><em>Output at 20% and 80% while rising</em></p>

```
x0 = 4.02002e-09, y0 = 0.6599   (20%)
x0 = 4.08115e-09, y0 = 2.6413   (80%)
rise transition = 0.0611 ns
```

**Fall delay** (input rising 50% → output falling 50%)

<p align="center"><img src="https://github.com/user-attachments/assets/9c386c8a-ba70-4fc4-a1a0-eda141cf540b" width="80%"><br><em>Fall delay</em></p>

```
input  50%: x = 2.15007e-09
output 50%: x = 2.18664e-09
fall delay = 0.0366 ns
```

**Rise delay** (input falling 50% → output rising 50%)

<p align="center"><img src="https://github.com/user-attachments/assets/009ec3ec-423d-43db-a3db-be985ddb457f" width="80%"><br><em>Rise delay</em></p>

```
input  50%: x = 4.05002e-09
output 50%: x = 4.05322e-09
rise delay = 0.0032 ns
```

### Results

| Parameter | Value |
|---|---|
| Rise transition | 0.0611 ns |
| Fall transition | 0.0590 ns |
| Rise delay | 0.0032 ns |
| Fall delay | 0.0366 ns |

With the inverter characterized, the next steps are to check its DRC ([Chapter 4](04_magic_drc_labs.md)) and to turn it into a LEF for OpenLane ([Chapter 5](05_custom_cell_in_openlane.md)).

---

**← Prev** [2 · Floorplan and Placement](02_floorplan_and_placement.md) · **Next →** [4 · Magic DRC Labs](04_magic_drc_labs.md)
