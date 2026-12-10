## **2 Ratings**

### **2.1 Power and Signal Connections**

The Rev 1.0 schematic connects the board supply and I2C pull-ups directly to `VCC`. Use a common ground and confirm that the module supply and host logic levels are compatible before applying power. Review the combined pull-up resistance when several modules share the bus.

| Item | Value or implementation |
|---|---|
| SDA and SCL pull-ups | 10 kΩ each to VCC (R2 and R3) |
| Switch bias and filtering | 10 kΩ to VCC (R9) and 100 nF to GND (C4) |
| Factory I2C address | `0x30` (7-bit) |
| DDP device ID | `0x0110` |
| Default bus clock requested by the Arduino library | 400 kHz |

### **2.2 Module-Level Limits**

The released board files do not specify a module supply range, maximum I/O voltage, current draw, or validated I2C timing limits. The library clock in the table is a software setting. Confirm the electrical limits for the board revision and host before integration.
