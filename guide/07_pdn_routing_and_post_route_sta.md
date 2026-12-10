# 7 · Power Distribution, Routing and Post-Route STA

[🏠 Home](../README.md) · **← Prev** [6 · STA and Clock Tree Synthesis](06_sta_and_cts.md)

In this final stage you build the power distribution network, route every net with TritonRoute, extract the parasitics, and confirm the timing on the routed design.

---

## 7.1 Routing theory

### Maze routing (Lee's algorithm)

1. Build a routing grid, and mark the source **S** and target **T**.
2. Label the cells next to S (horizontally and vertically) **1**, their unlabelled neighbours **2**, and so on, until the wave reaches T. Cells under a blockage are never labelled.
3. Trace back from T along decreasing labels. Among equal-length paths, **prefer the route with the fewest bends**.

<details>
<summary><b>Lecture slides: Lee's algorithm</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/0834f2d6-d2c6-49fc-b21c-eb0d05c7388d" width="80%"><br><em>Labelling the grid from the source</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/a4a0882e-da09-4961-a5a0-b5be81f828d1" width="45%"> <img src="https://github.com/user-attachments/assets/04825d0e-0aa7-44b7-bf62-8cc03045ceb5" width="45%"><br><em>Choosing the route with the fewest bends</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/870fc100-c5dd-4442-8d6a-2e0dfea2de9f" width="80%"><br><em>Choosing the route with the fewest bends</em></p>

</details>

### Design rule checks after routing

Wire width, wire pitch, wire spacing, via width and spacing, and signal shorts (fixed by moving one net to another metal layer).

<details>
<summary><b>Lecture slides: routing DRC rules</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/99ba8a19-1cf0-4d98-88d3-719d95aa30b0" width="45%"> <img src="https://github.com/user-attachments/assets/89cdfda1-fd59-4fbb-ac88-db7eaeca52e2" width="45%"><br><em>Routing DRC rules</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/59f0d61b-cf62-4c36-89d0-91b52b691579" width="45%"> <img src="https://github.com/user-attachments/assets/c1524264-3eb9-4427-aa95-217382344472" width="45%"><br><em>Routing DRC rules</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/a4d95f8e-b6d7-4e05-a1fc-cb448da8c30a" width="45%"> <img src="https://github.com/user-attachments/assets/cf2d1094-086b-48a5-a06f-cc963eb650bc" width="45%"><br><em>Routing DRC rules</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/49511a0c-dc9e-4d44-9e8c-dfec5e42a19f" width="45%"> <img src="https://github.com/user-attachments/assets/5a47a0cc-4b2d-42ea-ac70-e58995ef288c" width="45%"><br><em>Routing DRC rules</em></p>

</details>

### Parasitic extraction

Once the wires exist, their **resistance and capacitance** are extracted into a SPEF file for accurate post-route timing.

<p align="center"><img src="https://github.com/user-attachments/assets/1564edb2-b6df-4a75-b4c5-e76efc79cb38" width="80%"><br><em>Parasitic extraction</em></p>

## 7.2 Build the power distribution network

Check that the flow is picking up from CTS:

```tcl
prep -design picorv32a -tag <RUN_TAG>
echo $::env(CURRENT_DEF)
# /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/cts/picorv32a.cts.def
```

Generate the PDN:

```tcl
gen_pdn
```

<p align="center"><img src="https://github.com/user-attachments/assets/eb8b68e6-86ef-4dbc-91f5-e76c8534fa7c" width="45%"> <img src="https://github.com/user-attachments/assets/89548ba3-7163-4610-96bb-2f8e3f46804a" width="45%"><br><em>Running gen_pdn</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/cc62b533-1b19-44b7-a70c-d0da1e080cf0" width="80%"><br><em>PDN results</em></p>

The standard-cell rails sit on a fixed pitch, which is why **cell heights are multiples of 2.72 µm**: every cell then lines up with VDD and GND.

<p align="center"><img src="https://github.com/user-attachments/assets/79135bda-d80b-4053-a936-146459301114" width="80%"><br><em>Power rails, straps and standard-cell rows</em></p>

## 7.3 TritonRoute

TritonRoute routes in two stages. **Global routing** produces route guides. **Detailed routing** then routes inside those guides.

- It routes **layer by layer**, in sequence: M1→M2 must finish before M2→M3 starts. Within a layer, the panels are routed in parallel (all even-index panels, then all odd-index panels).
- The route guides must overlap on adjacent layers, so that the vias can connect them.
- It uses an MST-based approach to connect each net's access points, and it finishes with no DRC violations.

<details>
<summary><b>Lecture slides: TritonRoute</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/e683e0f0-36d3-4a99-bcb7-3d94aa9fa2d3" width="45%"> <img src="https://github.com/user-attachments/assets/ee04fb85-74b1-438b-bb7e-83b366a4fe0f" width="45%"><br><em>TritonRoute overview</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/16ca940f-0845-4361-b2f2-b76255703607" width="45%"> <img src="https://github.com/user-attachments/assets/347920df-b0f3-450c-a0e5-22732e11f0e8" width="45%"><br><em>TritonRoute overview</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/f098320e-a308-48a0-acbd-46441c3c34a4" width="80%"><br><em>TritonRoute overview</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/9ee849bc-101c-4d09-a80a-b2a81b5dab0b" width="45%"> <img src="https://github.com/user-attachments/assets/cc4a3686-3494-4e00-ae17-da8d755f182a" width="45%"><br><em>Layer-by-layer routing</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/ae8308ee-004e-405a-b8c8-e560b390dc47" width="80%"><br><em>M1 to M2 completes before M2 to M3</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/ec1942f3-b7b4-4970-8b94-341da8e9fbca" width="80%"><br><em>Handling connectivity</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/14f90032-ccc8-4ed5-9f56-db2fb99f16fb" width="80%"><br><em>DRC-clean result</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/45483b04-4bcb-4dc2-b2db-dc2672df4bbe" width="80%"><br><em>Routing topology algorithm</em></p>

</details>

## 7.4 Run routing

```tcl
run_routing
```

<p align="center"><img src="https://github.com/user-attachments/assets/8121f455-e355-48f0-9564-9765fa5abe0e" width="80%"><br><em>Starting from the PDN DEF</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/2772646d-7634-40ef-8ad7-7fbfd4c4c479" width="45%"> <img src="https://github.com/user-attachments/assets/78e3e2b4-1f32-4fe3-aecc-cb40febf1c6f" width="45%"><br><em>Running run_routing</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/6ab4c6e7-a8a4-421f-b7e0-5c85cabb7a35" width="45%"> <img src="https://github.com/user-attachments/assets/edf19f22-4f70-4026-961d-d7b2eb26c4b9" width="45%"><br><em>Routing done</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/0177e67a-3cd8-4e55-bc4c-99612b73eeb8" width="45%"> <img src="https://github.com/user-attachments/assets/c78f7741-3fe2-415b-9d56-d3f5f4bd410d" width="45%"><br><em>Routing completed with <b>zero DRC violations</b> (a long run)</em></p>

The routed DEF is written to `results/routing/`. Extract the parasitics into `results/routing/picorv32a.spef` for the post-route STA.

## 7.5 Post-route STA (OpenROAD)

Re-run timing with the routed netlist, a propagated clock and the extracted parasitics:

```tcl
openroad
read_lef     /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/tmp/merged.lef
read_def     /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/routing/picorv32a.def
write_db     pico_route.db
read_db      pico_route.db
read_verilog /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/synthesis/picorv32a.synthesis_preroute.v
read_liberty $::env(LIB_SYNTH_COMPLETE)
link_design  picorv32a
read_sdc     /openLANE_flow/designs/picorv32a/src/my_base.sdc
set_propagated_clock [all_clocks]
read_spef    /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/routing/picorv32a.spef
report_checks -path_delay min_max -fields {slew trans net cap input_pins} -format full_clock_expanded -digits 4
exit
```

<p align="center"><img src="https://github.com/user-attachments/assets/f87ee58e-f596-40b8-84f1-74a69fb3a9f6" width="80%"><br><em>Exploring the result files</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/fcd9d6bc-39fa-46fb-a588-e5f40376e349" width="45%"> <img src="https://github.com/user-attachments/assets/883f95c7-4bc1-4290-ba13-4f6af8b9f886" width="45%"><br><em>Exploring the result files</em></p>

## 7.6 What's next

The design is now routed and timing-checked. The remaining sign-off steps are not covered in this run:

```tcl
run_magic          # stream out GDSII
run_magic_drc      # final DRC
run_lvs            # layout vs schematic
run_antenna_check
```

---

**← Prev** [6 · STA and Clock Tree Synthesis](06_sta_and_cts.md) · [🏠 Home](../README.md)
