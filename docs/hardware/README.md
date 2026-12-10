# DevLab I2C Push Button Module Hardware

The **UE0168** is a standalone DevLab module with one momentary push button. A host can read the active-low switch signal directly at `SIG` or read the debounced button state over I2C.

## Key Technical Specifications

| Item | UE0168 |
|---|---|
| Switch | S2, momentary SPST |
| Controller | IC1, PY32F003L24D6TR |
| Direct output | Active-low `SIG` on J2 |
| Digital interface | I2C with DevLab Device Protocol (DDP) |
| Factory I2C address | `0x30` (7-bit) |
| DDP device ID | `0x0110` |
| Indicators | Red `PWR1` and orange controller-driven `USR_LED` |

## Hardware Architecture

S2 pulls the `SIGNAL` net to ground when pressed. R9 pulls the net toward `VCC` when released. R9 (10 kΩ) and C4 (100 nF) form the input filter.

| Readout | Signal path | Released | Pressed |
|---|---|---|---|
| Direct digital | S2 → J2 `SIG` → host GPIO input | High | Low |
| I2C | S2 → closed JP1 → IC1 PA2 digital input → firmware debounce → DDP command `0x80` | `0x00` | `0x01` |

Opening JP1 isolates the switch signal from PA2 while leaving `SIG` available at J2. The three I2C connector positions share the same bus.

### Power and Signal Levels

`VCC` feeds the controller and the red power LED. SDA and SCL each have a 10 kΩ pull-up to `VCC`. Use a common ground, check the combined pull-up resistance on a shared bus, and verify that the host inputs tolerate the module's pull-up rail. The released drawings do not specify a module-level supply range, current draw, or maximum I/O voltage.

[UE0168 Rev 1.0 schematic](unit_sch_v_1_0_0_ue0168_devlab_i2c_push_button_module.pdf)

## Pinout

| I2C pin (J1, J3, J4) | Signal | Function |
|---|---|---|
| 1 | `GND` | Ground |
| 2 | `VCC` | Module supply and pull-up rail |
| 3 | `SDA` | I2C data |
| 4 | `SCL` | I2C clock |

J1 is the primary Qwiic connector. J3 and J4 are optional 4-pin, 1 mm connector positions. J2 exposes `VCC`, `GND`, and `SIG` for direct digital use. Consult the drawing for cable orientation, the JP1 location, and the service pads.

[English pinout (PDF)](unit_pinout_v_1_0_ue0168_i2c_push_button_module_en.pdf) · [Spanish pinout (PDF)](unit_pinout_v_1_0_ue0168_i2c_push_button_module_es.pdf)

## Board Views and Topology

| Top | Bottom |
|---|---|
| ![UE0168 top view](resources/unit_top_v_1_0_ue0168_i2c_push_butom_module_3d.png) | ![UE0168 bottom view](resources/unit_btm_v_1_0_ue0168_i2c_push_butom_module_3d.png) |

[Topology with reference designators](resources/unit_topology_v_1_0_ue0168_i2c_push_button_module.png)

## Dimensions and CAD

| Feature | Nominal dimension |
|---|---|
| PCB outline | 27 × 10 mm |
| Mounting hole diameter | 3.1 mm |
| Mounting hole center | 5 mm from the side edge and 10.8 mm from the J1 end |
| J2 contact pitch | 2.54 mm |

[Dimension drawing](resources/unit_dimensions_v_1_0_ue0168_i2c_push_button_module.png) · [STEP](mechanics/unit_3d_v_1_0_ue0168_i2c_push_button_module.step) · [IGES](mechanics/unit_3d_v_1_0_ue0168_i2c_push_button_module.iges) · [Fusion 360](mechanics/unit_3d_v_1_0_ue0168_i2c_push_button_module.f3d)

## References

- [Product Reference source](../tools/product-reference/README.md)
- [Arduino setup and button example](../tools/product-reference/chapters/05-board-operation.md)
- [Arduino and MicroPython I2C diagnostics](../software/README.md)
