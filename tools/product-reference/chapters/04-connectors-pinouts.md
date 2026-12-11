## **4 Connectors and Pinouts**

### **4.1 Released Pinout**

![UE0168 V1.0 English pinout showing both sides of the board.](../assets/board-pinout.png){width=5.4in}

### **4.2 I2C Connector Positions** {.page-break}

J1 is the primary Qwiic connector. J3 and J4 are optional four-pin, 1 mm JST positions on the same bus. The schematic gives the following numbering for all three positions. Use the drawing to orient the cable.

| Pin | Signal | Function |
|---|---|---|
| 1 | GND | Ground reference |
| 2 | VCC | Module supply and bus pull-up rail |
| 3 | SDA | I2C data |
| 4 | SCL | I2C clock |

### **4.3 Direct Signal and Service Pads**

| Group | Signals | Use |
|---|---|---|
| J2 | `VCC`, `GND`, `SIG` | Supply, ground, and active-low switch signal |
| JP1 (marked I2C) | `SIG` to PA2 | Opening JP1 isolates the switch signal from the I2C controller while J2 still exposes `SIG` |
| TP1–TP9 | `RST`, `SDA`, `SCL`, `TX`, `RX`, `VCC`, `GND` | Service and test access. See the schematic and topology for individual locations |

Configure the host pin connected to `SIG` as an input and match its voltage tolerance to the board pull-up rail.

### **4.4 Direct GPIO Connection** {.page-break}

| J2 contact | Connect to | What to verify |
|---|---|---|
| `VCC` | Compatible module supply, if J2 is the chosen power input | J2 and the I2C connectors share the same supply rail |
| `GND` | Host ground and supply return | The host and module use the same voltage reference |
| `SIG` | A host GPIO configured as an input | A released switch reads high and a pressed switch reads low |

With power removed, orient J2 using the board labels. When using direct GPIO and I2C together, keep JP1 closed and power the shared rail from a single compatible source. Use the raw GPIO level and the DDP state as two observations of the same switch. They can differ briefly around a transition as the firmware debounces the input.

### **4.5 I2C Bus Extension**

J3 and J4 are optional solder positions electrically connected to the same bus as J1. Extending the bus through these positions preserves the module's I2C address. When wiring several UE0168 modules to one bus, verify unique addresses before connecting them together.

### **4.6 Service Pads**

Use the topology for pad locations and the schematic to confirm the signal before probing. TP1 is the reset test point. TP2 and TP3 provide SDA and SCL access. TP8 and TP9 expose VCC and GND. The schematic also identifies the TX and RX test pads.
