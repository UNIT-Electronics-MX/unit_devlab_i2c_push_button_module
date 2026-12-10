## **1 The Board**

### **1.1 Board Identification**

| Item | Identification |
|---|---|
| Product | DevLab I2C Push Button Module |
| MPN | UE0168 |
| Schematic revision | 1.0 |
| I2C controller (IC1) | PY32F003L24D6TR |
| User input (S2) | Momentary SPST push button |
| Indicators | Red `PWR1` and orange `USR_LED` |

### **1.2 Accessories and Bench Equipment**

| Item | Use |
|---|---|
| Compatible I2C host and cable | Apply power and connect SDA/SCL through J1 for DDP operation |
| Host GPIO and three signal leads | Connect J2 for direct digital operation |
| Multimeter | Check supply polarity, common ground, and the two steady-state voltages at `SIG` |
| Logic analyzer or oscilloscope | Check bus activity and switch transitions when diagnosing an integration problem |

### **1.3 Board Layout and Reference Designators** {.page-break}

![UE0168 top and bottom topology with connector and test-point designators.](../assets/board-topology.png){width=6.2in}

### **1.4 Board Views and Handling** {.page-break}

![UE0168 top view showing the button and I2C connector.](../assets/board-top.png){width=4.25in}

![UE0168 bottom view showing the optional connector positions.](../assets/board-bottom.png){width=4.25in}

Use the top view to identify S2, the primary connector, and the solder link. Use the underside view before installing connectors or positioning the board against an enclosure. Disconnect power before soldering JP1 or fitting a connector. Support the PCB during cable insertion and switch operation.
