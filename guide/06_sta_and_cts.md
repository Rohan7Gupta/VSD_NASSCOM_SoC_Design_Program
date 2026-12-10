# 6 · Static Timing Analysis and Clock Tree Synthesis

[🏠 Home](../README.md) · **← Prev** [5 · Custom Cell in OpenLane](05_custom_cell_in_openlane.md) · **Next →** [7 · PDN, Routing and Post-Route STA](07_pdn_routing_and_post_route_sta.md)

This chapter fixes setup timing with an ideal clock in OpenSTA, builds the clock tree, and then re-checks setup and hold with the real, propagated clock in OpenROAD.

---

## 6.1 Delay tables

A cell's delay depends on its **input transition** and its **output load**, both of which vary across the design. The `.lib` therefore stores delay as a 2-D lookup table indexed by those two values. The tool interpolates between the entries.

<details>
<summary><b>Lecture slides: delay tables and clock-tree power</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/73b8f7b7-d1a4-429b-927a-839468e0970a" width="80%"><br><em>Delay table</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/cae9122c-f962-47b6-9a53-b73a31e17a24" width="45%"> <img src="https://github.com/user-attachments/assets/c47e7bdc-554e-4fe6-b782-c67f427b8fdc" width="45%"><br><em>Buffer delay at each level of a tree</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/50ad3ca9-352f-48d6-a752-84791a98b135" width="80%"><br><em>Clock gating: no need to clock inactive branches</em></p>

</details>

Two consequences for clock trees:

- Buffers at the same level should be **identical** and drive **identical loads**. Otherwise the arrival times differ and skew appears. For example, delays of *x9′ + y15* on one branch and *x9′ + y17* on the other give a skew of *y17 − y15*.
- Clock gating saves power: the clock doesn't need to reach blocks that are idle.

## 6.2 Pre-CTS STA with an ideal clock (OpenSTA)

Setup condition, with θ the combinational delay, T the clock period and S the setup time:

$$\theta < T - S$$

<details>
<summary><b>Lecture slides: setup timing with an ideal clock</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/f168834e-fed4-485e-a6d2-994c6a41fe15" width="80%"><br><em>θ: combinational delay, T: clock period, S: setup time</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/21578bbb-1ea8-423e-a97f-965be22e9161" width="45%"> <img src="https://github.com/user-attachments/assets/d1686714-dbb0-40b0-a1cc-9584762658f8" width="45%"><br><em>Setup analysis</em></p>

</details>

### Write the SDC

Save the following as `designs/picorv32a/src/my_base.sdc`:

```tcl
set ::env(CLOCK_PORT) clk
set ::env(CLOCK_PERIOD) 12.000
set ::env(SYNTH_DRIVING_CELL) sky130_fd_sc_hd__inv_8
set ::env(SYNTH_DRIVING_CELL_PIN) Y
set ::env(SYNTH_CAP_LOAD) 22.85
create_clock [get_ports $::env(CLOCK_PORT)] -name $::env(CLOCK_PORT) -period $::env(CLOCK_PERIOD)

set IO_PCT 0.2
set input_delay_value  [expr $::env(CLOCK_PERIOD) * $IO_PCT]
set output_delay_value [expr $::env(CLOCK_PERIOD) * $IO_PCT]
puts "\[INFO\]: Setting output delay to: $output_delay_value"
puts "\[INFO\]: Setting input delay to: $input_delay_value"

set clk_indx [lsearch [all_inputs] [get_port $::env(CLOCK_PORT)]]
set all_inputs_wo_clk [lreplace [all_inputs] $clk_indx $clk_indx]

set_input_delay  $input_delay_value  -clock [get_clocks $::env(CLOCK_PORT)] $all_inputs_wo_clk
set_output_delay $output_delay_value -clock [get_clocks $::env(CLOCK_PORT)] [all_outputs]

set_driving_cell -lib_cell $::env(SYNTH_DRIVING_CELL) -pin $::env(SYNTH_DRIVING_CELL_PIN) [all_inputs]
set cap_load [expr $::env(SYNTH_CAP_LOAD) / 1000.0]
puts "\[INFO\]: Setting load to: $cap_load"
set_load $cap_load [all_outputs]
```

<p align="center"><img src="https://github.com/user-attachments/assets/541fa5b2-a3d5-413d-8860-3c22381dc261" width="80%"><br><em>my_base.sdc</em></p>

### Write the STA configuration and run it

Save the following as `pre_sta.conf` in the OpenLane root:

```tcl
set_cmd_units -time ns -capacitance pF -current mA -voltage V -resistance kOhm -distance um
read_liberty -max designs/picorv32a/src/sky130_fd_sc_hd__slow.lib
read_liberty -min designs/picorv32a/src/sky130_fd_sc_hd__typical.lib
read_verilog designs/picorv32a/runs/<RUN_TAG>/results/synthesis/picorv32a.synthesis.v
link_design picorv32a
read_sdc designs/picorv32a/src/my_base.sdc
report_checks -path_delay min_max -fields {slew trans net cap input_pin}
report_tns
report_wns
```

```bash
sta pre_sta.conf
```

<p align="center"><img src="https://github.com/user-attachments/assets/29b0146f-72bd-4514-9b30-81ac4177ba38" width="80%"><br><em>Pre-STA configuration</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/52827eed-7253-4192-b5da-26299e31d008" width="45%"> <img src="https://github.com/user-attachments/assets/6079435b-6dc2-4d3f-9a4e-12bf93addf39" width="45%"><br><em>Initial slack</em></p>

### Fix the violations

1. **Reduce the fanout** of high-fanout nets, then re-synthesize:
   ```tcl
   set ::env(SYNTH_MAX_FANOUT) <n>
   run_synthesis
   ```
   <p align="center"><img src="https://github.com/user-attachments/assets/f034444b-977f-4b6e-808b-fffdb3d326e4" width="80%"><br><em>Reducing the maximum fanout</em></p>

2. **Upsize the slow cells** on the critical path, directly in OpenSTA:
   ```tcl
   report_net -connections <net>            # find what a slow net drives
   replace_cell <instance> <bigger_cell>    # for example, an *_4 variant of the same gate
   report_checks -fields {net cap slew input_pins} -digits 4
   ```
   <p align="center"><img src="https://github.com/user-attachments/assets/fbb6ee45-8db2-4658-82f1-ad3dc94774bc" width="45%"> <img src="https://github.com/user-attachments/assets/6fa325bd-9468-4433-a4ab-6a2032433add" width="45%"><br><em>Replacing cells on the critical path</em></p>

   <p align="center"><img src="https://github.com/user-attachments/assets/e092622d-4f39-4f47-a975-d0b28f6dcd20" width="80%"><br><em>Slack after the first replacements</em></p>

   <p align="center"><img src="https://github.com/user-attachments/assets/a06a0bd3-93d4-486a-b894-62bb051434c5" width="80%"><br><em>More replacements</em></p>

   Slack improved to **−2.68 ns**. It's still a violation, but it's close enough to pass on to CTS, which replaces the ideal clock with a real one.

   <p align="center"><img src="https://github.com/user-attachments/assets/d8c835c3-bf1e-43f0-84c1-5f7493874ee9" width="80%"><br><em>Slack: −2.68 ns</em></p>

3. **Save the improved netlist** so that the flow continues from it:
   ```tcl
   write_verilog designs/picorv32a/runs/<RUN_TAG>/results/synthesis/picorv32a.synthesis.v
   ```
   Then re-run `init_floorplan`, `place_io`, `tap_decap_or` and `run_placement` in OpenLane.

## 6.3 Clock tree synthesis

The clock must reach every flip-flop at (nearly) the same time.

<details>
<summary><b>Lecture slides: clock trees, repeaters and shielding</b></summary>

<p align="center"><img src="https://github.com/user-attachments/assets/5056ef55-f4d8-4708-9e68-3d9a3c208823" width="80%"><br><em>The clock must be propagated to every flop</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/e9aedea5-f928-4c1c-88c9-0577efda03f0" width="80%"><br><em>An example clock tree</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5f8328a3-1fa7-478a-b865-0cee0f2225c8" width="80%"><br><em>A poor tree gives large skew</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/28273809-1c93-4494-ac34-ffb296ad0d94" width="80%"><br><em>H-tree</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/b93233db-10fe-447e-a578-3aaf620fb512" width="80%"><br><em>Clock repeaters</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/53ff0488-47fb-4c29-b758-6bde776b07ef" width="45%"> <img src="https://github.com/user-attachments/assets/f3366aa7-4b43-40a5-acd4-90f60a37a4eb" width="45%"><br><em>Crosstalk: glitches and delta delay</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/f4a99d09-5b86-4615-81a4-12fdf6d80556" width="80%"><br><em>Shielding</em></p>

</details>

- An **H-tree** gives almost zero skew by making all the paths symmetric.
- Long clock wires have large capacitance, so **clock repeaters** are inserted to keep the slew under control.
- **Crosstalk** from neighbouring nets causes glitches and *delta delay*, which brings skew back. Critical and clock nets are **shielded** with wires tied to VDD or GND, which never switch. Not every net can be shielded, because routing resources are limited.

```tcl
run_cts
```

<p align="center"><img src="https://github.com/user-attachments/assets/3327fcf1-537b-4164-85db-519ea07d4bad" width="80%"><br><em>Running CTS</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/37742f1a-7f2f-48b7-b6c9-6999ba86b5fb" width="80%"><br><em>CTS done, slack met</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/69f824be-fe76-495c-9e75-adb2d9bfff3c" width="80%"><br><em>Post-CTS layout</em></p>

## 6.4 Post-CTS STA with a real clock (OpenROAD)

With a propagated clock, setup and hold both depend on the clock **skew** (Δ) and **uncertainty** (jitter, *US* / *UH*):

$$\text{Setup:}\quad \theta + \Delta_1 < (T + \Delta_2) - S - US$$
$$\text{Hold:}\quad \theta + \Delta_1 > \Delta_2 + H + UH$$

<details>
<summary><b>Lecture slides: setup and hold with a real clock</b></summary>

**Setup**

<p align="center"><img src="https://github.com/user-attachments/assets/7e7e9ea4-e932-407c-992a-1b765adc1920" width="45%"> <img src="https://github.com/user-attachments/assets/1eb6c4fa-0513-4ad4-aa79-782644fc0810" width="45%"><br><em>Setup analysis with a real clock</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/430e92e5-e0ba-4ed4-bc00-f12120556a86" width="80%"><br><em>Setup slack</em></p>

**Hold**

<p align="center"><img src="https://github.com/user-attachments/assets/e941fdee-c7e8-475a-99ef-8cefc55464ac" width="45%"> <img src="https://github.com/user-attachments/assets/20dcdc24-8d3d-4c67-a100-e243db872e75" width="45%"><br><em>Hold analysis with a real clock</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/0363b477-ad41-4867-b0f2-961fd5f0d4d5" width="45%"> <img src="https://github.com/user-attachments/assets/92e720e8-ec3e-4da3-ba0b-72aa03c41973" width="45%"><br><em>Hold slack</em></p>

**Timing analysis**

<p align="center"><img src="https://github.com/user-attachments/assets/b0fc252e-e46a-4e34-b8c8-3700b63af41a" width="45%"> <img src="https://github.com/user-attachments/assets/490c39e4-1736-4750-a9ba-7855c1f3244c" width="45%"><br><em>Timing analysis</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/d4512597-f076-45c4-b4e5-99f833431403" width="80%"><br><em>Timing analysis</em></p>

</details>

Run OpenROAD from the OpenLane shell:

```tcl
openroad
read_lef     /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/tmp/merged.lef
read_def     /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/cts/picorv32a.cts.def
write_db     pico_cts.db
read_db      pico_cts.db
read_verilog /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/synthesis/picorv32a.synthesis_cts.v
read_liberty $::env(LIB_SYNTH_COMPLETE)
link_design  picorv32a
read_sdc     /openLANE_flow/designs/picorv32a/src/my_base.sdc
set_propagated_clock [all_clocks]
report_checks -path_delay min_max -fields {slew trans net cap input_pins} -format full_clock_expanded -digits 4
exit
```

<p align="center"><img src="https://github.com/user-attachments/assets/5307ce8d-6603-463e-8377-d2a60c28aeec" width="80%"><br><em>Loading the post-CTS design in OpenROAD</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/db7e51e4-eb0a-4355-95d3-db212db0cbc4" width="80%"><br><em>Timing report</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/9da93d80-2416-4bbf-85ff-4154dde9c5bd" width="45%"> <img src="https://github.com/user-attachments/assets/65d8a9e0-f1ee-4ac9-9250-f8d8908245fe" width="45%"><br><em>Commands</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5c3c50c8-d575-4bc6-9c49-7e60335f79d6" width="45%"> <img src="https://github.com/user-attachments/assets/ae63cbff-7dfb-444d-9179-e7423eba594c" width="45%"><br><em>Hold slack (left) and setup slack (right)</em></p>

### Fix the hold violation

The first result failed hold. Removing the smallest buffer (the first entry) from the CTS buffer list fixed it. Drop the buffer, point the flow back at the placement DEF, and rebuild the tree:

```tcl
echo $::env(CTS_CLK_BUFFER_LIST)
set ::env(CTS_CLK_BUFFER_LIST) [lreplace $::env(CTS_CLK_BUFFER_LIST) 0 0]
set ::env(CURRENT_DEF) /openLANE_flow/designs/picorv32a/runs/<RUN_TAG>/results/placement/picorv32a.placement.def
run_cts
```

| | Hold slack | Setup slack |
|---|---|---|
| Before | −0.1354 ns ❌ | 5.2541 ns ✅ |
| After removing the smallest clock buffer | **0.1407 ns** ✅ | **5.2886 ns** ✅ |

```
% report_clock_skew -hold
Clock clk
Latency      CRPR       Skew
_38295_/CLK ^
   1.31
_37393_/CLK ^
   0.82      0.00       0.48
```

Both setup and hold are met, so the design can move on to routing.

---

**← Prev** [5 · Custom Cell in OpenLane](05_custom_cell_in_openlane.md) · **Next →** [7 · PDN, Routing and Post-Route STA](07_pdn_routing_and_post_route_sta.md)
