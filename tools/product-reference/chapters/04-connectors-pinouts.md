## **4 Connectors & Pinouts**

### **4.1 Released Pinout**

![UE0168 V1.0 English pinout showing both sides of the board.](../assets/board-pinout.png){width=5.6in}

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
