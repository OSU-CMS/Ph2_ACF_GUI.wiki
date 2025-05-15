# Device settings
The Icicle package controls testing devices. Your devices must have these settings for proper communication

| Model | baud rate | termination|
| --- | ---| --- |
| Keithley 2410 | 9600 | LF |
| Keithley 2000 | 9600 | device default |
| HP34401A | 9600 | device default |
| Keysight E3633A | 9600 | device default |

# F4T Thermal Chamber Monitoring with Arduino and DHT Temperature & Humidity Sensor

- Arduino MEGA 2560 R3
- DFROBOT DHT22 Temperature & Humidity Sensor v2
- DFROBOT Ethernet Shield V3.0

NOTE: [This brand of ethernet shield](https://www.dfrobot.com/product-455.html) requires replacing a file on your computer to properly run Arduino code. 

NOTE: To run the Arduino code, your model will
likely need >2KB of SRAM, which the UNO R3 (most common model) does
not provide. Most other boards fit this RAM requirement.

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/DEV/F4T_Monitoring/OSU_DHTtoArduino.jpeg" alt="DHT, Arduino, and ethernet shield connections" height="1000">