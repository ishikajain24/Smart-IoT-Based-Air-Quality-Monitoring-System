# Smart IoT-Based Air Quality Monitoring System

## Overview
An ESP32-based environmental monitoring prototype using an MQ135 gas sensor, a DHT11 temperature/humidity sensor and an SSD1306 OLED. The OLED provides local readings. In this upgraded reference implementation, the ESP32 also connects over Wi-Fi to **Blynk Cloud** and publishes sensor readings to a mobile/web dashboard.

**Source-code status:** The original project source code was lost. The code in `code/air_quality_blynk.ino` is a newly prepared reference implementation based on the hardware and functions confirmed for the project. It is not represented as the original code.

## Confirmed project hardware and functions
- ESP32 microcontroller
- MQ135 used through its analog output
- DHT11 temperature and humidity sensor
- SSD1306 OLED display for local readings

## Cloud extension in this repository
The Blynk integration is a new implementation/extension, not a claim about the original build. It requires Wi-Fi access and a Blynk account.

| Blynk datastream | Data | Meaning |
|---|---|---|
| V0 | MQ135 raw ADC | Raw ESP32 ADC reading (nominal 0-4095) |
| V1 | Temperature | DHT11 temperature in °C |
| V2 | Humidity | DHT11 relative humidity in % |

The firmware sends updates every 2 seconds using a Blynk timer.

## Default wiring assumptions
These pins are based on the previously discussed ESP32 setup and must be checked against the actual prototype.

| Module | Signal | ESP32 pin |
|---|---|---|
| MQ135 | Analog output | GPIO34 |
| DHT11 | Data | GPIO4 |
| SSD1306 | SDA | GPIO21 |
| SSD1306 | SCL | GPIO22 |
| SSD1306 | I2C address | 0x3C |

## Required software
Install these libraries in Arduino IDE:
- Blynk
- DHT sensor library (Adafruit)
- Adafruit Unified Sensor
- Adafruit GFX Library
- Adafruit SSD1306

Select the correct ESP32 board and port in Arduino IDE.

## Blynk setup
1. Create/log in to a Blynk account at https://blynk.cloud/.
2. In Developer Zone, create a device template. Select ESP32 and Wi-Fi.
3. Create three **Virtual Pin** datastreams:
   - V0: Integer, minimum 0, maximum 4095; name it `MQ135 Raw ADC`.
   - V1: Double, suitable range for your expected temperature; name it `Temperature`.
   - V2: Double, range 0-100; name it `Humidity`.
4. Add value/label widgets and charts to the web and/or mobile dashboard, linking them to the corresponding datastreams.
5. Create a device from the template and copy its Template ID and Auth Token.
6. In the sketch, replace `YOUR_TEMPLATE_ID`, `YOUR_DEVICE_AUTH_TOKEN`, `YOUR_WIFI_NAME`, and `YOUR_WIFI_PASSWORD`.
7. Upload the sketch and check the Serial Monitor at 115200 baud and the Blynk dashboard.

Blynk documentation:
- https://docs.blynk.io/en/getting-started/supported-boards
- https://docs.blynk.io/en/getting-started/how-to-display-any-sensor-data-in-blynk-app
- https://docs.blynk.io/en/concepts/device-template

## Important measurement and electrical notes
- The MQ135 raw ADC reading is **not** a calibrated AQI value or gas concentration in ppm. Do not label it as AQI/ppm unless you add a validated calibration and conversion method.
- MQ135 modules are commonly powered from 5V. Check the module's analog-output voltage before connecting it to the ESP32. ESP32 GPIOs are not 5V tolerant; ensure GPIO34 never receives more than 3.3V. Use suitable level conditioning/voltage division if required.
- Confirm the DHT11 module's supply and pinout.
- Confirm the OLED I2C address; 0x3C is the assumed address.
- Sensor warm-up, calibration, environment, and module variation affect MQ135 readings.

## System operation
1. MQ135 produces an analog signal; ESP32 samples it using its ADC.
2. DHT11 provides temperature and relative humidity readings.
3. ESP32 displays available readings on the SSD1306 OLED.
4. Over Wi-Fi, ESP32 publishes the values to Blynk Cloud using virtual datastreams V0, V1 and V2.
5. Blynk widgets display the received values and can chart them.


## Future improvements
- Calibrate the MQ135 with an appropriate method and report validated gas estimates only.
- Add offline buffering/reconnection handling if needed.
- Add threshold-based notifications after defining and validating thresholds.
- Explore edge anomaly detection after collecting representative sensor data.
