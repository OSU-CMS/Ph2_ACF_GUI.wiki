# Device settings
The Icicle package controls testing devices. For proper communication, your devices must have these settings.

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

(This brand of ethernet shield or DHT required me to remove or replace a file locally for the arduino code to execute, but I forget what)

NOTE: To run the Arduino code, your model will
likely need >2KB of SRAM, which the UNO R3 (most common model) does
not provide. Most other boards fit this RAM requirement.

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/F4T_Monitoring/OSU_DHTtoArduino.jpeg" alt="DHT, Arduino, and ethernet shield connection" /img>