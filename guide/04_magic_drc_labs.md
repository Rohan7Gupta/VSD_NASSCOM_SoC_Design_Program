# 4 · Magic and DRC Labs

[🏠 Home](../README.md) · **← Prev** [3 · Custom Inverter Cell](03_custom_inverter_cell.md) · **Next →** [5 · Custom Cell in OpenLane](05_custom_cell_in_openlane.md)

Magic's DRC engine is driven entirely by rules in the technology file. In these labs you look at how the tech file generates layers, find rules that are missing or wrong, and fix them.

---

## 4.1 Get the lab files

```bash
cd ~
wget http://opencircuitdesign.com/open_pdks/archive/drc_tests.tgz
tar xfz drc_tests.tgz
cd drc_tests
magic -d XR &
```

Useful tkcon commands:

| Command | Purpose |
|---|---|
| `drc check` | Re-run DRC on the layout |
| `drc why` | Explain the violations under the selected box |
| `tech load sky130A.tech` | Reload the tech file after you edit it |
| `cif see <layer>` | Show a generated (CIF/GDS) layer, such as `VIA2` |
| `feed clear` | Clear the `cif see` overlay |

## 4.2 Contact cuts are generated, not drawn

Draw a large metal-3 contact area, then show the cut layer:

```tcl
cif see VIA2
```

<p align="center"><img src="https://github.com/user-attachments/assets/29c6800e-9b3f-452e-978b-b0131f49feea" width="45%"> <img src="https://github.com/user-attachments/assets/12b8c405-af1f-4118-a8f1-e8ca9e051728" width="45%"><br><em>A large m3 contact (left) and the via cuts that Magic generates inside it (right)</em></p>

The tech file tells Magic how to fill a contact area with individual cuts that obey the spacing and enclosure rules. You draw one area, and the GDS gets the array of vias.

## 4.3 Lab: fix the `poly.9` rule

Open `poly.mag`. Rule **poly.9** says a poly resistor must be at least **0.48 µm** from poly (and from diff/tap). In the example the spacing is only **0.24 µm**, yet Magic reports no error: the rule is missing from the tech file.

<p align="center"><img src="https://github.com/user-attachments/assets/bc3e96c4-6754-4e77-8070-7931d8fbf14b" width="45%"> <img src="https://github.com/user-attachments/assets/f1a4bdff-4eea-418c-89d4-4882d2c36d3e" width="45%"><br><em>The poly resistor sits too close to poly, but no DRC error appears</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/12a6c036-dcde-4d4c-9a3a-72ff6a20aee7" width="80%"><br><em>poly.9 in the Sky130 design rules</em></p>

**Fix:** in `sky130A.tech`, add spacing rules between the poly resistor layers (`xhrpoly`, `uhrpoly`) and `poly`, `diff` and `tap`. Then reload:

```tcl
tech load sky130A.tech
drc check
drc why
```

<p align="center"><img src="https://github.com/user-attachments/assets/7fc4f7aa-af7d-46ec-b3b6-23da311b0328" width="80%"><br><em>poly.9 lab: DRC after reloading the edited tech file</em></p>

## 4.4 Lab: a rule that needs a non-local check (`nwell.4`)

**nwell.4** says that every N-well must contain a metal-contacted tap. This cannot be checked edge by edge, so the tech file implements it with a generated layer plus a `full` DRC style. That style is not active by default.

```tcl
tech load sky130A.tech
drc style drc(full)
drc check
drc why
```

<p align="center"><img src="https://github.com/user-attachments/assets/e1bdf96d-9fa2-41da-890e-131a5e28b6b6" width="45%"> <img src="https://github.com/user-attachments/assets/62fff7cd-2900-4053-93f6-926974a3d865" width="45%"><br><em>nwell.4 lab</em></p>

<p align="center"><img src="https://github.com/user-attachments/assets/1f2c30e6-982a-412a-9776-d5a27367fa23" width="80%"><br><em>nwell.4 lab: DRC with the full style</em></p>

---

**← Prev** [3 · Custom Inverter Cell](03_custom_inverter_cell.md) · **Next →** [5 · Custom Cell in OpenLane](05_custom_cell_in_openlane.md)
