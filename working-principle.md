# Working Principle

1. The MQ135 module produces an analog output that changes with its sensing environment.
2. ESP32 GPIO34 samples that output using its ADC. The firmware reports the raw ADC count, not AQI or ppm.
3. The DHT11 supplies temperature and relative-humidity measurements to the ESP32.
4. The ESP32 refreshes the SSD1306 OLED with the available measurements.
5. When connected to Wi-Fi and Blynk Cloud, the ESP32 publishes MQ135 raw ADC, temperature and humidity to virtual datastreams V0, V1 and V2.
6. The Blynk dashboard displays the incoming values.

The Blynk/cloud portion is a newly added reference implementation because the original source code was lost; it should be described as an upgrade until it has been physically tested.

# Components

| Component | Role | Notes |
|---|---|---|
| ESP32 | Main microcontroller and Wi-Fi connectivity | Reads sensors, updates OLED and sends data to Blynk |
| MQ135 | Gas/air-composition sensing module | Used through analog output; raw ADC only in this firmware |
| DHT11 | Temperature and relative-humidity sensing | Digital one-wire style data interface |
| SSD1306 OLED | Local display | I2C display, assumed address 0x3C |
| Power supply and wiring | Powers and interconnects modules | Verify voltage/current requirements and common ground |

## Electrical caution
Do not connect a 5V analog output directly to an ESP32 ADC pin. Verify the MQ135 module's AO voltage under operating conditions and condition it to stay within the ESP32 input limit (3.3V maximum).
