## **5 Board Operation**

### **5.1 Hardware Setup**

With power off, connect the host to J1 through a compatible four-pin Qwiic cable or wire `GND`, `VCC`, `SDA`, and `SCL` using Section 4. Use a host with supported Arduino I2C pins and verify the supply and logic levels before applying power. Keep JP1 closed for I2C button reads.

![UE0168 Push Button Module connected to a DevLab host through the four-pin Qwiic cable at J1.](../assets/connect.png){width=6.5in}

### **5.2 Arduino Library Installation**

In Arduino IDE's Library Manager, search for `DevLab_Button` and install it with `DevLabDDP` and `DevLab_Interface`. Select the host board and serial port. The [library repository](https://github.com/UNIT-Electronics-MX/unit_devlab_button_library) provides the source and examples.

![DevLab_Button in Arduino Library Manager.](../assets/button_duino.png){width=2.8in}

### **5.3 Host I2C Settings** {.page-break}

The sketch uses the settings below. Match the pins to your board and wiring. For other ESP32 boards, check the variant before using GPIO 6 and 7. On AVR, use the board's fixed hardware I2C pins and keep the example at 100 kHz.

| Host | I2C instance | SDA / SCL | Example clock |
|---|---|---|---|
| Pulsar RP2350A | `Wire1` if the installed variant assigns it to GPIO 24/25, otherwise `Wire` | GPIO 24 / 25 | 400 kHz |
| Generic RP2040/RP2350 with Arduino-Pico's standard bus mapping | `Wire` (I2C0) | GPIO 12 / 13 | 400 kHz |
| Pulsar ESP32-C6 | `Wire` | GPIO 6 / 7 | 400 kHz |
| STM32duino | `Wire` | Selected board's `SDA` / `SCL` | 400 kHz |
| AVR | `Wire` | Uno/Nano A4/A5, Mega 20/21, Leonardo 2/3 | 100 kHz |

### **5.4 Single-Button Arduino Example** {.page-break}

`beginRecovered()` initializes the bus with recovery and verifies the module. The sketch prints the module information after initialization. A failed read leaves the previously reported state intact.

```{.cpp .compact-code}
#include <Arduino.h>
#include <Wire.h>
#include <DevLab_Button.h>

#if defined(ARDUINO_ARCH_RP2040) || defined(ARDUINO_ARCH_RP2350)
  #if defined(PIN_WIRE1_SDA) && defined(PIN_WIRE1_SCL) && \
      PIN_WIRE1_SDA == 24U && PIN_WIRE1_SCL == 25U
    #define I2C_BUS Wire1
    constexpr uint8_t SDA_PIN = 24;
    constexpr uint8_t SCL_PIN = 25;
  #elif defined(ARDUINO_UNIT_PULSAR_RP2350A) || \
        (defined(PIN_WIRE0_SDA) && defined(PIN_WIRE0_SCL) && \
         PIN_WIRE0_SDA == 24U && PIN_WIRE0_SCL == 25U)
    #define I2C_BUS Wire
    constexpr uint8_t SDA_PIN = 24;
    constexpr uint8_t SCL_PIN = 25;
  #else
    #define I2C_BUS Wire
    constexpr uint8_t SDA_PIN = 12;
    constexpr uint8_t SCL_PIN = 13;
  #endif
#elif defined(ARDUINO_ARCH_ESP32)
  #define I2C_BUS Wire
  constexpr uint8_t SDA_PIN = 6;
  constexpr uint8_t SCL_PIN = 7;
#elif defined(ARDUINO_ARCH_STM32) || defined(ARDUINO_ARCH_AVR)
  #define I2C_BUS Wire
  constexpr uint8_t SDA_PIN = SDA;
  constexpr uint8_t SCL_PIN = SCL;
#else
  #error "Use an ESP32, RP2040, RP2350, STM32, or AVR host"
#endif

#if defined(ARDUINO_ARCH_AVR)
constexpr uint32_t I2C_FREQ = 100000UL;
#else
constexpr uint32_t I2C_FREQ = 400000UL;
#endif

DevLab_Button button(I2C_BUS, DevLab_Button::DEFAULT_ADDRESS, I2C_FREQ);
bool lastPressed = false;
bool firstSample = true;

void setup() {
  Serial.begin(115200);
  delay(500);
  if (!button.beginRecovered(SDA_PIN, SCL_PIN)) {
    Serial.println("Button module not found; check wiring, power and firmware");
    return;
  }
  button.printInfo(Serial);
}

void loop() {
  if (!button.isConnected()) return;

  bool pressed = false;
  if (!button.readPressed(pressed)) {
    Serial.println("ERROR: button read failed");
    delay(500);
    return;
  }

  if (firstSample || pressed != lastPressed) {
    Serial.println(pressed ? "Pressed" : "Released");
    lastPressed = pressed;
    firstSample = false;
  }
  delay(25);
}
```

### **5.5 Upload and Serial Output** {.section-page}

Open the serial monitor at 115200 baud and reset the host if needed. With the switch released at startup, the first successful sample prints `Released`. Press and release S2 to see `Pressed` followed by `Released`. The sketch waits 25 ms after a successful read and prints again only when it observes a state change.

### **5.6 Troubleshooting** {.section-page}

| Symptom | Check |
|---|---|
| No response at `0x30` | Check power, common ground, connector orientation, and host I2C pins. Use the repository's Arduino or MicroPython scanner to find the current address. |
| The scanner finds an address but initialization fails | Check for another device at that address and verify that the module firmware reports DDP device ID `0x0110`. Pass the current address to the library constructor if it differs from the factory address. |
| Initialization succeeds but the switch state stays fixed | Check JP1 continuity and compare I2C readings with the voltage at J2 `SIG` while pressing and releasing S2. |

### **5.7 Direct GPIO Bring-Up** {.page-break}

This procedure exercises the hardware signal path at J2. It is also useful when the host can see the module over I2C but reports a constant button state.

1. With power off, connect the module and the host with the J2 connections in Section 4.4.
2. Configure the host GPIO as an input. The UE0168 provides the signal pull-up.
3. Apply power and read `SIG` with S2 released. Confirm the input reads HIGH.
4. Hold S2 down and confirm the input reads LOW. Release S2 and check that the level returns high.
5. When connecting this signal to application logic, debounce it before counting presses. A multimeter is sufficient to check steady levels. Use an oscilloscope to inspect transitions.

The following code assumes `signalPin` is assigned to an available GPIO on the selected host.

```cpp
pinMode(signalPin, INPUT);
const bool pressed = digitalRead(signalPin) == LOW;
```

### **5.8 Bench Verification Checklist** {.page-break}

| Check | Expected result | Where to look if it fails |
|---|---|---|
| Supply and ground | `PWR1` illuminates and the expected supply is present across VCC/GND | Cable orientation, continuity, and supply setting |
| I2C bus idle | SDA and SCL sit high between transactions | Pull-ups, shorts, and levels on both sides of a level shifter |
| Module discovery | A scanner reports the configured address, normally `0x30` | Host pin assignment, bus instance, and address conflicts |
| Module identification | The Arduino sketch prints the module information after initialization | Device ID, firmware compatibility, and bus errors |
| Switch operation | Holding and releasing S2 produces one reported state change per action | JP1 continuity, direct signal level, and polling interval |

If `SIG` switches normally but DDP does not track it, inspect JP1 and verify the configured address and module identity. If both paths report a fixed state, measure `SIG` relative to GND at J2 before checking firmware or changing the polling rate.
