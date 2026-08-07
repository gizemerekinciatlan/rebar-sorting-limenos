# Research Driven Project – Limenos SortXpert

## Overview
An automated rebar bending and sorting system developed as a Research Driven Project in Construction Robotics at RWTH Aachen University. The prototype uses a NodeMCU (ESP8266) board to control a stepper motor via Wi-Fi/MQTT commands, with an OLED display for visual feedback and LED status indicators.

Developed together with **Görkem Can Ertemli** and **Georgi Tsakov**.

## Demo Video
*(add link here)*

## Libraries / Dependencies
Install the following libraries via the Arduino IDE before running the code:
- **AccelStepper** — precise control of the bipolar stepper motor
- **ArduinoJson** — parsing JSON data for Wi-Fi/MQTT communication
- **EspMQTTClient** — Wi-Fi connection and MQTT communication for the NodeMCU
- **SPI** — SPI communication with the OLED display
- **Wire** — I2C communication with the OLED display
- **Adafruit_GFX** — graphics functions for the OLED display
- **Adafruit_SSD1306** — driver for SSD1306-based OLED displays

The project uses the **NodeMCU / ESP8266** board, which must be manually added to the Arduino IDE. *(add tutorial link here)*

## Configuration
Before uploading the code, update these variables to match your setup:

| Variable | Description |
|---|---|
| `WIFI_NAME` | Your Wi-Fi SSID |
| `WIFI_PASSWORD` | Your Wi-Fi password |
| `MQTT_BROKER` | IP address/hostname of your MQTT broker |
| `CLIENT_NAME` | Unique device name on the MQTT network |
| `MQTT_PORT` | (Optional) MQTT port — default `1883` |

## Pin Definitions
| Pin | Function |
|---|---|
| `DIR_PIN` | Stepper motor direction |
| `STEP_PIN` | Stepper motor step signal |
| `SWITCH_PIN` | Limit switch (homing) |
| `YLED_PIN` | Yellow LED |
| `GLED_PIN` | Green LED |
| `RLED_PIN` | Red LED |
| `SCREEN_WIDTH` / `SCREEN_HEIGHT` | OLED display size (pixels) |
| `OLED_RESET` | OLED reset pin (`-1` if sharing Arduino reset) |
| `SCREEN_ADDRESS` | OLED I2C address (`0x3C` for 128×32, `0x3D` for 128×64) |

## Code Structure
- `setup()` — initializes settings and configurations on startup
- `loop()` — main program loop, handles real-time operation
- `moveStepperMotor(int steps, bool direction)` — controls stepper motor movement
- `checkLimitSwitch()` — handles homing when the limit switch is triggered
- `displayLogoAnimation()` — renders the logo animation on the OLED display
- `sendDataToMQTTBroker(String topic, String data)` — publishes data to the MQTT broker
- `receiveDataFromMQTTBroker(String topic, String data)` — handles incoming MQTT data

## Hardware Assembly

**ESP8266 (NodeMCU) ↔ A4988 Driver**
- `D6` → `DIR`
- `D5` → `STEP`
- Driver `GND` → NodeMCU `GND`
- Driver `5V` → NodeMCU `Vin`
- A 9V supply connects to the driver's `COM` pin, with its GND tied to the NodeMCU `GND`. ⚠️ Disconnect power before wiring, and avoid abruptly removing the power supply — this can damage the driver.

**Stepper Motor**
- Connect to the A4988 driver using the motor's supplied cable.

**Limit Switch** (homing / consistent 0-position on startup)
- `NO` terminal → `D7`
- `GND` → NodeMCU `GND`

**LEDs**
- Yellow → `D0`
- Green → `D3`
- Red → `D4`

**OLED Display** (I2C)
- `Vin` → `5V`
- `GND` → `GND`
- `SDA` → `D2`
- `SCK` → `D1`

**Power Supply**
- Power via a capacitor or directly from a computer.
- If using a capacitor: disconnect carefully to avoid damaging the driver.
- If using a computer: disconnect the external power supply before disconnecting from the computer.

## Usage
Once the code is uploaded and the device is connected to Wi-Fi with a configured MQTT topic, the system accepts JSON-formatted MQTT commands with four rotation configurations (`L`, `Z`, `U`, `I`) to control the automated rebar bending and sorting process. Test via a Node-RED UI or any MQTT client.

## References
- [A4988 Stepper Motor Driver Tutorial](https://lastminuteengineers.com/a4988-stepper-motor-driver-arduino-tutorial/)
- [OLED Display Guide (Random Nerd Tutorials)](https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/)
