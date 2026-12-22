# Pin configuration

Transcribed from the project report. Verify the actual prototype wiring and firmware before reproducing the setup.

| Signal / module | ESP32 pin or connection |
|---|---|
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| OLED VCC / GND | 3.3 V / common GND |
| INA219 I2C | Shared GPIO 21 / GPIO 22 bus |
| Source-low float | GPIO 25 |
| Destination-low float | GPIO 26 |
| Destination-high float | GPIO 33 |
| YF-S201 pulse signal | GPIO 27 (3.3 V pull-up described) |
| MOSFET driver control | GPIO 18 |
| Buzzer | GPIO 19 |
| Status LEDs | GPIO 4 and GPIO 5, via resistors |

The report describes the INA219 in series with the fused +12 V pump supply and a low-side MOSFET pump driver. The OLED and INA219 share the I2C bus.

**Safety:** This is documentation, not a wiring approval. Keep the prototype within its specified low-voltage design. Do not work on mains-powered circuits without qualified supervision.
