## **3 Functional Overview**

### **3.1 Signal Path**

S2 pulls `SIG` to ground when pressed. R9 pulls it toward `VCC` when released, and C4 filters the signal. J2 exposes this active-low node to a host GPIO. With JP1 closed, the same node feeds PA2 on IC1. The controller debounces the switch and reports its state over I2C.

| Readout | Released | Pressed |
|---|---|---|
| J2 `SIG` | High | Low |
| DDP command `0x80`, response bit 0 | 0 | 1 |

### **3.2 I2C Communication Model**

The factory address is `0x30`. The Arduino library verifies DDP device ID `0x0110` during initialization. Command `0x80` returns one payload byte with the debounced state in bit 0 and reserved bits 7–1 set to zero. The library reports a read failure if the transaction or frame is invalid.

Use `readPressed()` for the current state. Use `update()` and then `wasPressed()` or `wasReleased()` to detect changes between successful polls. A press and release that both occur between polls can be missed.

### **3.3 Indicators**

`PWR1` is wired to the supply. The controller drives `USR_LED` through PB5. See the firmware for behavior associated with a particular release.
