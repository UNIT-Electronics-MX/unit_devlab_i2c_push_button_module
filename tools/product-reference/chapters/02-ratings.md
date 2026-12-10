## **2 Ratings**

The electrical characteristics below come from the module schematic, the PY32F003L24D6TR component datasheet, and the reviewed firmware profile. See Chapter 8 for the source references.

### **2.1 Board Supply and Signal Levels**

| Board parameter | Schematic implementation |
|---|---|
| Supply rail | `VCC` feeds the MCU, indicators, and pull-ups. J1, J2, J3, and J4 share `VCC` and GND. |
| SDA and SCL | R2 and R3, 10 kΩ each to `VCC` |
| Switch bias and filter | R9, 10 kΩ to `VCC`, and C4, 100 nF to GND |
| Direct output | J2 `SIG` is active low. S2 pulls it toward GND when pressed. |

The R9/C4 network has a nominal 1 ms release-side time constant. The observed transition also depends on the input threshold and the signal load. Use a common ground and verify that the host accepts the actual voltage at `SIG`, SDA, and SCL.

### **2.2 PY32F003 Controller Characteristics**

| Parameter | PY32F003L24D6TR |
|---|---|
| Core and memory | Arm Cortex-M0+, 16 KB Flash and 2 KB SRAM |
| Controller operating supply | 1.7 to 5.5 V for the x6 device |
| Controller ambient operating temperature | −40 to +85 °C for the x6 device |
| I2C peripheral | Standard-mode 100 kHz and Fast-mode 400 kHz, 7-bit addressing |
| Application path | With JP1 closed, PA2 reads the active-low S2 switch as a GPIO input. |

The supply and temperature limits above apply to the controller. The schematic, sensor or load limits, and board qualification determine the conditions for the assembled module.

### **2.3 Digital Interface and Firmware Characteristics**

| Parameter | Base firmware profile |
|---|---|
| Factory I2C address | `0x30` (7-bit) |
| Device protocol and ID | DDP 1.0, `0x0110` |
| Firmware / reported hardware version | 1.1 / 1.0 |
| I2C clock | 400 kHz in the reviewed build. The source also permits a 100 kHz build. |
| Switch sampling | 5 ms nominal interval |
| Debounce | Four matching samples after detecting a change |
| Read S2 | `0x80`, one byte. Bit 0 is 1 while pressed. |

The DDP payload encodes a press as 1. The direct voltage at `SIG` goes low when pressed. Total reporting latency depends on the electrical edge, firmware sampling, and host polling.

### **2.4 Arduino Host Interface and Module Limits**

The common DevLab Arduino stack uses `DevLabDDP` for device identity, capabilities, and command encoding, and `DevLab_Interface` for the host transport over Arduino `Wire`. Use the module library when one is provided. Standalone sketches can also issue the same DDP commands through `Wire`. A host clock setting or an address acknowledgment does not qualify the board or identify the firmware. See Chapter 8 for the host libraries and the firmware revision used for the profile.

The released drawing does not qualify the assembled module supply range, maximum I/O voltage, current consumption, or ambient range. Calculate the parallel pull-ups for shared-bus use and check SDA/SCL rise time with the final wiring.
