# Working Principle

1. The MQ135 module produces an analog output that changes with its sensing environment.
2. ESP32 GPIO34 samples that output using its ADC. The firmware reports the raw ADC count, not AQI or ppm.
3. The DHT11 supplies temperature and relative-humidity measurements to the ESP32.
4. The ESP32 refreshes the SSD1306 OLED with the available measurements.
5. When connected to Wi-Fi and Blynk Cloud, the ESP32 publishes MQ135 raw ADC, temperature and humidity to virtual datastreams V0, V1 and V2.
6. The Blynk dashboard displays the incoming values.

The Blynk/cloud portion is a newly added reference implementation because the original source code was lost; it should be described as an upgrade until it has been physically tested.
