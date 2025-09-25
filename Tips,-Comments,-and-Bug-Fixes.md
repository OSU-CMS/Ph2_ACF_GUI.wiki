# Udev Rules
Give a permanent name to devices plugged into the computer so you don't have to change the port path (e.g. /dev/ttyUSB#) on reboot or replug. This tutorial uses Almalinux 9.5.
1. Access or create a rules file in /etc/udev/rules.d/. Udev rules are loaded in alphanumeric order based off of the file name. To ensure that your udev rules are loaded last and therefore not overwritten name your file starting with a letter (ie. tfpx.rules). 
2. Find the port path for your device (e.g. /dev/ttyUSB#). portFinder.sh in this repository gives a list of all port paths and device names connected to the computer
3. Run `udevadm info -a -n #your port path here#` to get device match keys
4. Find match key(s) unique to the device, ideally one that has real-life meaning like a brand/model name so it's recognizeable and won't change on reboot/replug/etc. Other good match keys are ATTRS{id/product} and ATTRS{id/vendor}. For our device, we used the match key DRIVERS.
5. In your .rules file, add a line that looks like `MATCHKEY=="value", SYMLINK+="my_device_name"`. To differentiate devices, you can add more keys e.g. `SUBSYSTEM` and `KERNEL`

   - NOTE: Singular match keys (e.g. KERNEL) is different from plural (e.g. KERNELS) in that singular refers to only the device, but plural refers to the device and any of its parents.
7. In Gui/jsonFiles/#your json file#.json, you can change device "resource" to "ASRL/dev/#your device name#::INSTR

Our rules file looks like
```
# AdcBoard
SUBSYSTEM=="tty", KERNELS=="1-10:1.0", DRIVERS=="ftdi_sio", SYMLINK+="ttyUSBadc"

# Keithley 2410 via PL2303 USB-to-serial
SUBSYSTEM=="tty", KERNEL=="ttyUSB[0-9]*", DRIVERS=="pl2303", SYMLINK+="ttyUSBkeith"

# KeysightE3633A
SUBSYSTEM=="tty", KERNEL=="ttyUSB[0-9]*", DRIVERS=="keyspan_1", SYMLINK+="ttyUSBkey"
```
For devices with identical match keys, you can make udev rules specific to the port location that looks like #-# which *doesn't* change on reboot/replug. When you do step 3, you should see a line that looks like `looking at device '/devices/pci0000:00/0000:00:14.0/usb1/1-10/1-10:1.0/#...#`. In this case, the port location is 1-10, so `KERNELS=="1-10:1.0"` ensures that the name ttyUSBadc only works when the ADC device is plugged into the 1-10 port.

# Cold Box Device References
When setting up the coldbox alarm, the sound card tends to change indices on reboot. 
i.e.
```
cat /proc/asound/cards
``` 
Will produce an output similar to this:
```
0 [vc4hdmi0     ]:vc4-hdmi- vc4-hdmi-0 
                  vc4-hdmi-0
1 [vc4hdmi1     ]:vc4-hdmi- vc4-hdmi-1 
                  vc4-hdmi-1 
2 [Headphones   ]:bcm2835_headpho- bcm2835 Headphones 
                  bcm2835 Headphones 
3 [UACDemoV10  ]: USB-Audio- UACDemoV1.0 
                  Jieli Technology UACDemoV1.0 at usb-0000:01:00.0-1.3, full speed
```
But after reboot might look something like this:
```
0 [vc4hdmi0     ]:vc4-hdmi- vc4-hdmi-0 
                  vc4-hdmi-0
1 [vc4hdmi1     ]:vc4-hdmi- vc4-hdmi-1 
                  vc4-hdmi-1 
2 [UACDemoV10   ]:USB-Audio- UACDemoV1.0 
                  Jieli Technology UACDemoV1.0 at usb-0000:01:00.0-1.3, full speed
3 [Headphones   ]:bcm2835_headpho- bcm2835 Headphones 
                  bcm2835 Headphones 
```
This may cause issues when connecting the speaker. You can set the index of the speaker in the following file:
```
sudoedit /lib/modprobe.d/aliases.conf
```
Adding the following line:
```
options snd-usb-audio index=3
```

# Automatic Module Channel Configuration
Text here

# Bug Fixes
### Docker
If you can't launch the docker with error: Invalid MIT-MAGIC-COOKIE-1 keyqt.qpa.xcb: could not connect to display :0
run the command
```
xhost +local:Docker
```
### Controlhub
If you see this error (usually after restart)

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/DEV/Gui/icons/controlhub.png" height=600 />

Run this command `/opt/cactus/bin/controlhub_start`


### SSH on Windows 
Sometimes the GUI does not launch correctly over windows and gives this instead: ` ImportError: Cannot load backend 'Qt5Agg' which requires the 'qt' interactive framework, as 'headless' is currently running `

This occurs when a display environment cannot be detected. To fix this, run vcXsrv with multiple windows, start no client, and selected Clipboard, Primary selection, and Native opengl. Then, open a terminal and run the command: 
``` 
$env:DISPLAY="localhost:0.0"
``` 
You can then SSH into the host, run the command: 
``` 
echo $DISPLAY
``` 
Which should return `"localhost:12.0"` or something similar. The GUI should then be able to be opened.


### Qt Plugin
If the GUI doesn't launch and an error stating a QT plugin could not be used even though it was found, reboot your computer. This seems to be an issue with the QT framework that the GUI is written with and we have yet to determine a fix.

# Notes on Contributing
If you would like to contribute, and you are not at Ohio State there are a few things to keep in mind: 
1. This software uses Python 3.9 and is designed to work in an Alma Linux 9 environment.  If using the docker image in dev mode, this should be satisfied.  We are happy to give more detailed instructions for anyone interested.
2. Please ensure that you have tested your code with a module installed or if you do not have a module, that you ensure the GUI launches before making a pull request.