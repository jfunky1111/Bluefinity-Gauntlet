# Bluefinity Gauntlet (Right Hand)
Standalone wireless Bluetooth LE VR data glove built on a 0.6 mm thick rigid FR-4 back-of-hand hub glued to a vinyl glove, using self-adhesive copper foil tape touch pads and 28 AWG silicone wire.


<img width="689" height="568" alt="image" src="https://github.com/user-attachments/assets/e4a4b130-3ae0-40a2-8766-1ba3122c6a4d" />



## Hardware Architecture
- MCU & Wireless: ESP32-S3-WROOM-1U (native USB-C, standalone BLE HID Keyboard + Mouse + Gamepad) + external 2.4 GHz U.FL FPC antenna.
- IMUs (6x LSM6DS3): 5 fingertip IMUs + 1 back-of-hand reference IMU isolated via a TCA9548APWR I2C multiplexer (0x70).
- Touch Input Matrix (29 Sense Pads): 3x MCP23017-E/SO I2C expanders (0x20, 0x21, 0x22) reading copper foil touch pads shorted to fingertip GND pads (internal 100 kOhm pull-ups enabled; GPA7/GPB7 left unused).
- Pointer, Middle, Ring, Pinky: 5 copper sense pads + 1 fingertip GND pad each.
- Thumb: 3 copper sense pads + 1 fingertip GND pad.
- Palm: 6 copper sense pads.
- Display & Feedback: Folded 0.96" 80x160 color SPI LCD (HS096T01H13, ST7735S) with PWM backlight control (IO21) + 7x WS2812B-2020-V6 RGB LEDs (2 on wrist hub, 5 on fingertips).
- Power: 3.7 V LiPo pouch cell (800 mAh), MCP73831 USB-C charger, SPDT power selector switch, and 3.3 V LDO regulator.
