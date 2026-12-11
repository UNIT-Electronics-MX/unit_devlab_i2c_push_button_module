## **3 Functional Overview**

### **3.1 Functional Block Diagram**

Pressing S2 pulls `SIGNAL` to ground. Releasing it lets R9 pull the node toward `VCC`. C4 filters the signal shared by J2 and the controller.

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

Opening JP1 isolates PA2 while J2 still exposes the switch signal. Section 4 shows the link location and connector orientation.

### **3.3 Button State and Debounce**

The firmware debounces the PA2 input. DDP and the Arduino library report a pressed state when the debounced bit is set.

| Readout | Released | Pressed |
|---|---|---|
| J2 `SIG` and IC1 PA2 with JP1 closed | High | Low |
| DDP response byte | `0x00` | `0x01` |

### **3.4 I2C Communication Model**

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

The documented firmware profile also accepts `0x40` for the same one-byte snapshot as `0x80`. It samples the input every 5 ms and requires four consecutive equal samples to register a stable change. In a command status response, bit 4 can carry the button state and the low nibble carries the result code. Use `response & 0x0F` for the result code and bit 0 of the separate snapshot for the debounced state.

### **3.7 Indicators**

The red `PWR1` LED is connected to the supply. The orange `USR_LED` is driven by IC1 through PB5. Its behavior depends on the installed firmware.

### **3.8 Button Signal Integration**

The same switch appears as an active-low signal at J2 and as an active-high pressed bit in the DDP payload. Confirm the polarity at both boundaries with the switch held long enough to settle.

| Observation point | Released | Pressed | Setup |
| --- | --- | --- | --- |
| S2 signal node | High | Low | Reference the measurement to board GND. |
| J2 SIG | High | Low | Use a host input or a high-impedance probe. |
| PA2 | High | Low | Close JP1 for the controller to observe S2. |
| DDP bit 0 | 0 | 1 | Read command 0x80 after verifying the module identity. |

If the application inverts the DDP value, a correct switch can look reversed. Compare the raw electrical level and the returned byte before adding application logic.

#### **3.8.1 JP1 and the Two Readout Paths**

JP1 connects the switch node to PA2. Opening it affects only the controller input path. J2 remains connected to S2 and the I2C connector still carries SDA and SCL.

| Configuration | Direct SIG | I2C implication |
| --- | --- | --- |
| JP1 closed | Available | The firmware can read the switch at PA2. |
| JP1 open | Available | A scan may succeed even though PA2 is isolated from the switch. |
| Using both readouts | Common ground and compatible host input | Compare held states before comparing transient timing. |

If S2 changes J2 SIG but DDP always reports the same state, measure continuity across JP1 with power removed before troubleshooting firmware.

#### **3.8.2 Contact Bounce and Timing**

The R9/C4 filter shapes the electrical transition. The controller then debounces its digital input. A host receives the resulting state only when it polls successfully.

| Stage | Observation | What to measure |
| --- | --- | --- |
| Mechanical contact | S2 opens or closes | Use a repeatable press or release. |
| J2 after the RC network | An active-low transition with a filtered edge | Capture SIG relative to module GND. |
| Controller debounce | The firmware decides when the state is stable | Compare a held switch with the module state. |
| Host polling | The next valid read reports the available state | Measure the interval between successful reads. |

Observe the press and release separately. Hardware filtering, firmware qualification, and polling all contribute to response time, so the nominal RC time constant does not predict host latency by itself.

### **3.9 Host Event Handling**

#### **3.9.1 Snapshot, Edges, and Long Presses**

Use the snapshot for a held state and the edge helpers for changes between successful samples. A long-press action needs an application timer started on the press edge.

| Sample sequence | Snapshot | Edge or application action |
| --- | --- | --- |
| Released → pressed | Pressed | Press edge. Start an optional timer. |
| Pressed → pressed | Pressed | No new edge. Keep timing the hold. |
| Pressed → released | Released | Release edge. Clear the timer. |
| Released → released between short taps | Released | A tap between polls may not be observed. |

Set the polling rate and long-press threshold from application requirements. Test a short tap, a held press, and several repeated presses under the expected bus load.

#### **3.9.2 Handling Invalid Reads**

The boolean return from readPressed() reports whether a new result was obtained. Use the output state only on success. A failed read should not create a false release or repeat action.

| Event | Application handling |
| --- | --- |
| Valid initial sample | Set the baseline, then decide whether to report it as an event. |
| Valid changed sample | Compare to the last accepted state. |
| Invalid sample | Report the communication problem and retain the last known state for diagnosis. |
| Read stream recovers | Choose whether to resume edge detection or establish a fresh baseline. |
| Repeated failures | Use a bounded retry or defined idle policy. |

Log the error separately from the button state. Otherwise a serial message may appear to show a physical release even though the switch is held.

### **3.10 Bench Verification**

#### **3.10.1 Direct and DDP Acceptance Check**

Compare the paths in a controlled sequence with JP1 closed. A scope can reveal short transitions, while held states are easier to verify with a multimeter and a serial monitor.

| Step | Stimulus | Expected result |
| --- | --- | --- |
| 1 | Power the verified setup with S2 released. | J2 high and DDP 0x00. |
| 2 | Hold S2 pressed. | J2 low and DDP 0x01. |
| 3 | Release S2. | Both readings return to their released states. |
| 4 | Repeat a short tap and a long hold. | Record observed differences due to qualification and polling. |
| 5 | Isolate JP1 only if the application requires direct-only access. | J2 still follows S2; presence on the bus may persist. |

If a check fails, make one change at a time. Confirm wiring, electrical polarity, JP1, device identity, and application interpretation independently.

#### **3.10.2 Support Capture and Handoff**

Report the physical condition and the actual I2C result for the same press. Include timing information when the issue concerns missed short presses, long-press detection, or delays.

| Record | What to include |
| --- | --- |
| Module and host | UE0168 revision, host board, bus pins and speed. |
| Electrical path | Supply level, common ground, JP1 position and SIG measurement. |
| DDP path | Configured address, observed identity, returned byte and success status. |
| Input sequence | Short tap, held press, release, or repeated presses with timestamps. |
| Host policy | Polling interval, edge handling, retry behavior and long-press threshold. |

Compare against Section 5 before changing the board or driver. Shared bus wiring, identity, and switch behavior can be verified independently.

### **3.11 End-to-End Press and Release Timing**

Measure the direct contact, the timing of successful DDP reads, and the resulting host events in the same run. The delay observed by the application can include contact settling, module processing, the wait for a host poll, and any host-side confirmation interval.

| Test | What to Compare | Expected Host Behavior |
| --- | --- | --- |
| Single press and release | Contact transitions, first changed DDP state, and emitted events | One press and one release for a gesture within the supported duration range. |
| Brief press near the intended minimum duration | Whether the DDP snapshot reports the press at different poll phases | The gesture is reliably captured at the chosen poll interval. |
| Button held during startup | First valid state and subsequent release | The application follows its explicit policy for a button already held at startup. |
| Failed read during a hold | Last valid pressed state and first valid state after recovery | A failed read does not generate a release or an additional press. |

If a press appears late, measure the interval between the contact change and the first changed DDP read, then measure the interval from that read to the host event. This separates acquisition and polling effects from host processing.
