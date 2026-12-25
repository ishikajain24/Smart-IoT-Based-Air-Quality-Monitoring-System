# Wiring reference (assumed pins)

| Module pin | ESP32 connection |
|---|---|
| MQ135 AO | GPIO34 (through voltage conditioning if required) |
| DHT11 DATA | GPIO4 |
| SSD1306 SDA | GPIO21 |
| SSD1306 SCL | GPIO22 |
| OLED address | 0x3C (verify with I2C scanner) |
| GND | Common ground |
| VCC | Use module-specific rated supply |

**Safety:** MQ135 breakout boards are often powered from 5V and their AO output may exceed 3.3V. Measure/verify the output and use a suitable divider or level-conditioning circuit before GPIO34. Never apply 5V directly to an ESP32 GPIO.

<img width="943" height="627" alt="image" src="https://github.com/user-attachments/assets/bffad29a-3c20-420d-bbf3-fa22206f2454" />
