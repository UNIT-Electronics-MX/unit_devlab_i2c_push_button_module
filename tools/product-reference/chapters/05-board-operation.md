## **5 Board Operation**

### **5.1 Button State**

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x30` and Device ID `0x0110`. The controller samples the input every 5 ms. The host requests the debounced state with selector `0x80`. Bit 0 of the one-byte reply represents the logical button state.

| Condition or data | Interpretation |
| --- | --- |
| Released | J2 is high and the reply is 0x00. |
| Pressed | J2 falls low and the qualified reply becomes 0x01. |
| Held | The bit remains set until the controller accepts a release. |

### **5.2 Application Behavior**

The host compares consecutive valid replies to detect a press or release. A failed transaction leaves the last valid state unchanged. The polling interval determines the shortest press that the application can reliably observe.
