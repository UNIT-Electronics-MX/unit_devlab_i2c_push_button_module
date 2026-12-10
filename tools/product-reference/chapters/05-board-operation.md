## **5 Board Operation**

### **5.1 Hardware Setup**

With power off, connect the host to J1 through a compatible four-pin Qwiic cable or wire `GND`, `VCC`, `SDA`, and `SCL` using Section 4. Use a host with supported Arduino I2C pins and verify the supply and logic levels before applying power. Keep JP1 closed for I2C button reads.

### **5.2 Arduino Library Installation**

Install [DevLab_Button](https://github.com/UNIT-Electronics-MX/unit_devlab_button_library) and its dependencies, `DevLabDDP` and `DevLab_Interface`. Use the library repository for the installation files and examples. Select the host board and serial port in the Arduino IDE.

### **5.3 Single-Button Arduino Example** {.page-break}

This example uses the host board's default `Wire` pins. For alternate pins on a supported host, pass the SDA and SCL GPIO numbers to `button.begin(sda, scl)`. Open the serial monitor at 115200 baud, then press and release S2.

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <DevLab_Button.h>

DevLab_Button button;
bool ready = false;

void setup() {
  Serial.begin(115200);
  ready = button.begin();
  Serial.println(ready ? "UE0168 ready" : "UE0168 initialization failed");
}

void loop() {
  if (!ready) {
    delay(100);
    return;
  }

  if (button.update()) {
    if (button.wasPressed()) Serial.println("Pressed");
    if (button.wasReleased()) Serial.println("Released");
  } else {
    Serial.println("Button read failed");
    delay(100);
  }
  delay(10);
}
```

### **5.4 Troubleshooting** {.section-page}

| Symptom | Check |
|---|---|
| No response at `0x30` | Check power, common ground, connector orientation, and host I2C pins. Use the repository's Arduino or MicroPython scanner to find the current address. |
| The scanner finds an address but initialization fails | Check for another device at that address and verify that the module firmware reports DDP device ID `0x0110`. Pass the current address to the library constructor if it differs from the factory address. |
| Initialization succeeds but the switch state stays fixed | Check JP1 continuity and compare I2C readings with the voltage at J2 `SIG` while pressing and releasing S2. |
