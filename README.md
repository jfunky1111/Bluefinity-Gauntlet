# Bluefinity Gauntlet (Right Hand)
Standalone wireless Bluetooth LE VR data glove built on a 0.6 mm thick rigid FR-4 back-of-hand hub glued to a vinyl glove, using self-adhesive copper foil tape touch pads and 28 AWG silicone wire.


<img width="689" height="568" alt="image" src="https://github.com/user-attachments/assets/e4a4b130-3ae0-40a2-8766-1ba3122c6a4d" />



## Hardware
- MCU & Wireless: ESP32-S3-WROOM-1U (native USB-C, standalone BLE HID Keyboard + Mouse + Gamepad) + external 2.4 GHz U.FL FPC antenna.
- IMUs (6x LSM6DS3): 5 fingertip IMUs + 1 back-of-hand reference IMU isolated via a TCA9548APWR I2C multiplexer (0x70).
- Touch Input Matrix (29 Sense Pads): 3x MCP23017-E/SO I2C expanders (0x20, 0x21, 0x22) reading copper foil touch pads shorted to fingertip GND pads (internal 100 kOhm pull-ups enabled; GPA7/GPB7 left unused).
- Pointer, Middle, Ring, Pinky: 5 copper sense pads + 1 fingertip GND pad each.
- Thumb: 3 copper sense pads + 1 fingertip GND pad.
- Palm: 6 copper sense pads.
- Display & Feedback: Folded 0.96" 80x160 color SPI LCD (HS096T01H13, ST7735S) with PWM backlight control (IO21) + 7x WS2812B-2020-V6 RGB LEDs (2 on wrist hub, 5 on fingertips).
- Power: 3.7 V LiPo pouch cell (800 mAh), MCP73831 USB-C charger, SPDT power selector switch, and 3.3 V LDO regulator.

## BOM


|Item                                                              |Quantity|Unit Price (USD)|Total Price (USD)|Link                                              |Notes                                                           |
|------------------------------------------------------------------|--------|----------------|-----------------|--------------------------------------------------|----------------------------------------------------------------|
|Capacitor 4.7uF 25V 0805 (CL21A475KAQNNNE)                        |20      |0.02            |0.40             |https://www.lcsc.com/product-detail/C1779.html    |LCSC C1779                                                      |
|Capacitor 100nF 50V 0805 (CC0805KRX7R9BB104)                      |20      |0.01            |0.20             |https://www.lcsc.com/product-detail/C49678.html   |LCSC C49678                                                     |
|Capacitor 1uF 50V 0805 (CL21B105KBFNNNE)                          |10      |0.01            |0.10             |https://www.lcsc.com/product-detail/C28323.html   |LCSC C28323                                                     |
|Addressable RGB LED WS2812B-V6 (SMD5050-4P)                       |7       |0.09            |0.63             |https://www.lcsc.com/product-detail/C52917433.html|LCSC C52917433                                                  |
|Green LED 0805 (KT-0805G)                                         |1       |0.02            |0.02             |https://www.lcsc.com/product-detail/C2297.html    |LCSC C2297                                                      |
|USB Type-C 16P Receptacle (TYPE-C-31-M-12)                        |1       |0.15            |0.15             |https://www.lcsc.com/product-detail/C165948.html  |LCSC C165948                                                    |
|N-Channel MOSFET 30V 5.7A SOT-23 (AO3400A)                        |1       |0.03            |0.03             |https://www.lcsc.com/product-detail/C20917.html   |LCSC C20917                                                     |
|Resistor 5.1k Ohm 1% 0805 (0805W8F5101T5E)                        |2       |0.01            |0.02             |https://www.lcsc.com/product-detail/C27834.html   |LCSC C27834                                                     |
|Resistor 330 Ohm 1% 0805 (0805W8F3300T5E)                         |7       |0.01            |0.07             |https://www.lcsc.com/product-detail/C17630.html   |LCSC C17630                                                     |
|Resistor 22 Ohm 1% 0805 (FRC0805F22R0TS)                          |1       |0.01            |0.01             |https://www.lcsc.com/product-detail/C2907244.html |LCSC C2907244                                                   |
|Resistor 10k Ohm 1% 0805 (0805W8F1002T5E)                         |2       |0.01            |0.02             |https://www.lcsc.com/product-detail/C17414.html   |LCSC C17414                                                     |
|Resistor 4.7k Ohm 1% 0805 (0805W8F4701T5E)                        |14      |0.01            |0.14             |https://www.lcsc.com/product-detail/C17673.html   |LCSC C17673                                                     |
|Resistor 3.3k Ohm 1% 0805 (FRC0805F3301TS)                        |1       |0.01            |0.01             |https://www.lcsc.com/product-detail/C2907249.html |LCSC C2907249                                                   |
|Resistor 1k Ohm 1% 0805 (RC0805FR-071KL)                          |1       |0.01            |0.01             |https://www.lcsc.com/product-detail/C95781.html   |LCSC C95781                                                     |
|Resistor 100k Ohm 1% 0805 (RC0805FR-07100KL)                      |2       |0.01            |0.02             |https://www.lcsc.com/product-detail/C96346.html   |LCSC C96346                                                     |
|Tactile Push Switch 6x6x5mm Through-Hole (TS665CJ)                |2       |0.02            |0.04             |https://www.lcsc.com/product-detail/C393938.html  |LCSC C393938                                                    |
|SPDT SMD Slide Switch (PCM12SMTR)                                 |1       |0.45            |0.45             |https://www.lcsc.com/product-detail/C221841.html  |LCSC C221841                                                    |
|Wi-Fi + BLE Module U.FL Connector (ESP32-S3-WROOM-1U-N8R8)        |1       |5.84            |5.84             |https://www.lcsc.com/product-detail/C2980300.html |LCSC C2980300 (swapped to U.FL variant)                         |
|6-Axis IMU Accelerometer + Gyroscope LGA-14 (LSM6DS3TR)           |6       |1.91            |11.46            |https://www.lcsc.com/product-detail/C95230.html   |LCSC C95230                                                     |
|16-Bit I2C I/O Expander SOIC-28 (MCP23017-E/SO)                   |3       |1.22            |3.66             |https://www.lcsc.com/product-detail/C47023.html   |LCSC C47023                                                     |
|3.3V 1A LDO Voltage Regulator SOT-223 (AMS1117-3.3)               |1       |0.20            |0.20             |https://www.lcsc.com/product-detail/C6186.html    |LCSC C6186                                                      |
|Single-Cell Li-Ion Battery Charger IC SOT-23-5 (MCP73831T-2ACI/OT)|1       |0.79            |0.79             |https://www.lcsc.com/product-detail/C424093.html  |LCSC C424093                                                    |
|8-Channel I2C Multiplexer Switch TSSOP-24 (TCA9548APWR)           |1       |0.86            |0.86             |https://www.lcsc.com/product-detail/C130026.html  |LCSC C130026                                                    |
|Estimated Shipping (LCSC)                                         |1       |0.00            |0.00             |                                                  |Update with actual LCSC checkout shipping before submitting     |
|Total including shipping                                          |        |                |25.13            |                                                  |Update total after adding exact shipping, PCB, and antenna costs|
