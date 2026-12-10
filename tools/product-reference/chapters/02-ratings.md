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

### **2.3 Supply and Bus Integration** {.page-break}

| Path | Implementation | Integration check |
|---|---|---|
| Power | J1, J2, J3, and J4 connect to the common `VCC` and `GND` nets | Use one compatible supply or verify that the supplies can be tied together before using multiple connectors |
| I2C idle levels | R2 and R3 pull SDA and SCL toward module `VCC` | Check the host I/O tolerance and any pull-ups already fitted on the host, shifter, or other modules |
| Direct output | R9 pulls `SIG` toward module `VCC` and S2 pulls it to GND | Use a high-impedance GPIO input with compatible logic thresholds |
| Input filtering | R9 and C4 give a nominal release-side RC time constant of 1 ms | Allow for threshold crossing and firmware debounce when measuring the time from a switch transition to a reported state |

Two 10 kΩ pull-ups connected to the same compatible supply rail present 5 kΩ in parallel on that line. Account for all installed pull-ups when evaluating the bus. Verify actual SCL and SDA rise times at the intended bus speed if the cable or connected modules change.

The RC time constant describes the circuit's nominal rise after release. The total delay observed by the host also depends on input thresholds, firmware debounce, and polling.
