## **Description**

The DevLab I2C Push Button Module (MPN **UE0168**) provides one momentary input. Pressing S2 pulls SIG low. The onboard controller debounces this signal and reports a press as a set bit over I2C.

### **Applications**

- Menu selection
- Manual event markers
- Panel controls and acknowledgments

### **DevLab Format Compatibility**

The four-pin Qwiic connector and two optional positions share a single bus. The three direct contacts at J2 provide power, ground and the active-low switch signal.

### **Hardware Features**

- Momentary SPST switch
- PY32F003 controller
- R9 and C4 with a nominal 1 ms release time constant
- Red power and orange user indicators
- 27 × 10 mm PCB with a 3.1 mm mounting hole

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x30` and Device ID `0x0110`.
