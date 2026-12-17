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
|Capacitor 100nF 50V X7R 0805 (CC0805KRX7R9BB104)                  |40      |0.00            |0.00             |https://www.lcsc.com/product-detail/C49678.html   |LCSC C49678 (Free manufacturer sample)                          |
|8-Channel I2C Multiplexer TSSOP-24 (TCA9548APWR)                  |2       |0.00            |0.00             |https://www.lcsc.com/product-detail/C130026.html  |LCSC C130026 (Free manufacturer sample)                         |
|Single-Cell Li-Ion Battery Charger IC SOT-23-5 (MCP73831T-2ACI/OT)|2       |0.00            |0.00             |https://www.lcsc.com/product-detail/C424093.html  |LCSC C424093 (Free manufacturer sample)                         |
|3.3V 1A LDO Voltage Regulator SOT-223 (AMS1117-3.3)               |5       |0.2032          |1.02             |https://www.lcsc.com/product-detail/C6186.html    |LCSC C6186 (MOQ 5)                                              |
|16-Bit I2C I/O Expander SOIC-28 (MCP23017-E/SO)                   |6       |1.7445          |10.47            |https://www.lcsc.com/product-detail/C47023.html   |LCSC C47023 (x2 board qty)                                      |
|6-Axis IMU Accelerometer + Gyroscope LGA-14 (LSM6DS3TR)           |12      |1.7800          |21.36            |https://www.lcsc.com/product-detail/C95230.html   |LCSC C95230 (x2 board qty)                                      |
|SPDT SMD Slide Switch (PCM12SMTR)                                 |2       |1.2754          |2.55             |https://www.lcsc.com/product-detail/C221841.html  |LCSC C221841 (x2 board qty)                                     |
|Tactile Push Switch 6x6x5mm Through-Hole (TS665CJ)                |50      |0.0187          |0.94             |https://www.lcsc.com/product-detail/C393938.html  |LCSC C393938 (MOQ 50)                                           |
|Resistor 100k Ohm 1% 0805 (RC0805FR-07100KL)                      |100     |0.0034          |0.34             |https://www.lcsc.com/product-detail/C96346.html   |LCSC C96346 (MOQ 100)                                           |
|Resistor 1k Ohm 1% 0805 (RC0805FR-071KL)                          |100     |0.0028          |0.28             |https://www.lcsc.com/product-detail/C95781.html   |LCSC C95781 (MOQ 100)                                           |
|Resistor 3.3k Ohm 1% 0805 (FRC0805F3301TS)                        |100     |0.0024          |0.24             |https://www.lcsc.com/product-detail/C2907249.html |LCSC C2907249 (MOQ 100)                                         |
|Resistor 4.7k Ohm 1% 0805 (0805W8F4701T5E)                        |100     |0.0024          |0.24             |https://www.lcsc.com/product-detail/C17673.html   |LCSC C17673 (MOQ 100)                                           |
|Resistor 10k Ohm 1% 0805 (0805W8F1002T5E)                         |100     |0.0032          |0.32             |https://www.lcsc.com/product-detail/C17414.html   |LCSC C17414 (MOQ 100)                                           |
|Resistor 22 Ohm 1% 0805 (FRC0805F22R0TS)                          |100     |0.0024          |0.24             |https://www.lcsc.com/product-detail/C2907244.html |LCSC C2907244 (MOQ 100)                                         |
|Resistor 330 Ohm 1% 0805 (0805W8F3300T5E)                         |100     |0.0031          |0.31             |https://www.lcsc.com/product-detail/C17630.html   |LCSC C17630 (MOQ 100)                                           |
|Resistor 5.1k Ohm 1% 0805 (0805W8F5101T5E)                        |100     |0.0027          |0.27             |https://www.lcsc.com/product-detail/C27834.html   |LCSC C27834 (MOQ 100)                                           |
|N-Channel MOSFET 30V SOT-23 (AO3400A)                             |5       |0.0789          |0.39             |https://www.lcsc.com/product-detail/C20917.html   |LCSC C20917 (MOQ 5)                                             |
|0.96 inch 80x160 ST7735 SPI TFT LCD (HS096T01H13)                 |2       |1.6518          |3.30             |https://www.lcsc.com/product-detail/C18198246.html|LCSC C18198246 (x2 board qty)                                   |
|USB Type-C 16P Receptacle (TYPE-C-31-M-12)                        |5       |0.1737          |0.87             |https://www.lcsc.com/product-detail/C165948.html  |LCSC C165948 (MOQ 5)                                            |
|Emerald Green LED 0805 (KT-0805G)                                 |50      |0.0166          |0.83             |https://www.lcsc.com/product-detail/C2297.html    |LCSC C2297 (MOQ 50)                                             |
|Addressable RGB LED WS2812B-V6 (SMD5050-4P)                       |15      |0.0866          |1.30             |https://www.lcsc.com/product-detail/C52917433.html|LCSC C52917433 (x2 board qty)                                   |
|Capacitor 1uF 50V X7R 0805 (CL21B105KBFNNNE)                      |20      |0.0234          |0.47             |https://www.lcsc.com/product-detail/C28323.html   |LCSC C28323 (x2 board qty)                                      |
|Capacitor 4.7uF 25V X5R 0805 (CL21A475KAQNNNE)                    |40      |0.0206          |0.82             |https://www.lcsc.com/product-detail/C1779.html    |LCSC C1779 (x2 board qty)                                       |
|Wi-Fi + BLE Module U.FL Connector (ESP32-S3-WROOM-1U-N8R8)        |2       |5.1176          |10.24            |https://www.lcsc.com/product-detail/C2980300.html |LCSC C2980300 (x2 board qty)                                    |
|Blomiky 5 Pack 3.7V 800mAh 25C Rechargeable Li-Po JST Batteries + Charger|1       |23.99           |23.99            |https://www.amazon.com/dp/B0DXVN6XD6              |Amazon                                                          |
|BNTECHGO 30 AWG Silicone Wire Black 100ft Stranded Tinned Copper  |1       |10.48           |10.48            |https://www.amazon.com/dp/B01N010XA1              |Amazon                                                          |
|Glue                                                              |1       |12.49           |12.49            |https://www.amazon.com/cart/add-to-cart/ref=dp_start-bbf_1_glance|Amazon                                                          |
|Oubaka 6 Pack Double-Sided Conductive Copper Foil Tape (1/4in x 21.8yd)|1       |13.98           |13.98            |https://www.amazon.com/dp/B07FLX2594              |Amazon                                                          |
|Custom PCB Fabrication Order (JLCPCB)                             |1       |27.52           |27.52            |https://jlcpcb.com/                               |JLCPCB PCB order (includes shipping)                            |
|LCSC Shipping & Handling                                          |1       |11.84           |11.84            |https://www.lcsc.com/                             |LCSC checkout shipping/fees ($68.64 total LCSC order)           |
|Total including shipping                                          |        |                |157.10           |                                                  |Grand total across LCSC ($68.64), Amazon ($60.94), and JLCPCB ($27.52)|

