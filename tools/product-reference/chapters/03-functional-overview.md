## **3 Functional Overview**

### **3.1 Functional Block Diagram**

The UE0168 has three functional blocks: the S2 switch circuit, the PY32F003 controller (IC1), and the shared I2C connections. Pressing S2 closes the switch to ground. Releasing S2 lets the 10 kΩ pull-up R9 return the `SIGNAL` net toward `VCC`. The 100 nF capacitor C4 filters the node before the signal reaches either readout path.

```text
S2 + R9/C4 ── SIGNAL ──┬── J2 SIG ────────────── Host GPIO
                       │
                       └── JP1 ── IC1 PA2 ── DDP over I2C
                                   (debounce)   J1/J3/J4 ↔ Host
```

| Block | Board reference | Function |
|---|---|---|
| Switch and input filter | S2, R9, C4 | Produces a filtered, active-low `SIGNAL` node |
| Direct digital access | J2 `SIG` | Routes the switch level to a host GPIO |
| Signal link | JP1 | Connects the switch node to PA2 when closed |
| Digital input and debounce | IC1, PY32F003 | Reads PA2 as GPIO and encodes the debounced button state in the DDP response |
| Shared I2C bus | J1, optional J3 and J4 | Connects the host to the module through SDA, SCL, VCC, and GND |

### **3.2 Operating Modes**

| Mode | Connections | Host observes |
|---|---|---|
| Direct digital | J2 `VCC`, `GND`, and `SIG` | Active-low switch level after the board's hardware filter. Apply debounce in the host if the application needs stable transitions. |
| I2C | `VCC`, `GND`, `SDA`, and `SCL`, with JP1 closed | Debounced logical state returned by the controller. |

Both modes read the same switch. Opening JP1 disconnects the switch node from PA2 while leaving the direct signal available at J2. See Section 4 for connector orientation and jumper location.

### **3.3 Button State and Debounce**

Firmware samples PA2 as a digital input and debounces the state. The physical signal is active-low. The protocol encodes a press as a set bit so the host can use the returned state as a Boolean.

| Readout | Released | Pressed |
|---|---|---|
| J2 `SIG` and IC1 PA2 with JP1 closed | High | Low |
| DDP response byte | `0x00` | `0x01` |
| Arduino `pressed` value after a successful read | `false` | `true` |

### **3.4 I2C Communication Model** {.page-break}

The host selects the module using its 7-bit I2C address. The DDP device ID identifies the product, and the DDP command selects the operation.

| Parameter | UE0168 value |
|---|---|
| Factory I2C address | `0x30` |
| DDP device ID | `0x0110` |
| Read button command | `0x80` |
| Read button response | One byte. Bit 0 is the debounced state. Bits 7–1 are reserved and read as zero. |

An I2C scan checks for an address acknowledgment. The library's initialization also verifies the device ID before the host reads the button.

### **3.5 Host Reads and State Changes**

`readPressed(pressed)` returns whether the transaction and frame were valid. Read the `pressed` value only after a successful call. The example in Section 5 reports the initial state, then compares each successful sample with the last valid sample.

The library also offers `update()`, `wasPressed()`, and `wasReleased()` for detecting transitions between successful polls. A press followed by a release between polls can be missed. Choose a polling interval appropriate for the shortest press the application needs to detect.

### **3.6 DDP Read Sequence**

| Step | Host action | Expected result |
|---|---|---|
| 1 | Initialize the bus and address the module | The module acknowledges its configured 7-bit address |
| 2 | Read and validate the device identity | The library accepts device ID `0x0110` |
| 3 | Request button state using `0x80` | The controller supplies the debounced one-byte state |
| 4 | Validate the read and interpret bit 0 | A healthy released switch returns `0x00`. A healthy pressed switch returns `0x01` |

The Arduino library handles the bus transaction. A false return from `readPressed()` means the host has no valid new state. Application code can retain the last valid sample and report the failure separately.

### **3.7 Indicators**

The red `PWR1` LED is connected to the supply. The orange `USR_LED` is driven by IC1 through PB5. Its behavior depends on the installed firmware.
