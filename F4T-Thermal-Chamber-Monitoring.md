## Monitoring F4T with DHT
Alternative to the TFTP process below, the F4T temperature and humiditiy can be monitored by a DHT sensor connected to an Arduino using the [F4T Monitoring](./F4T_Monitoring/) folder. The arduino code and overall premise is based on UIC's code: https://github.com/KalibMcEuen/UICThermalChamber.

NOTE: To run the Arduino code, your model will
likely need >2KB of SRAM, which the UNO R3 (most common model) does
not provide. Most other boards fit this RAM requirement.

### Ohio State Hardware
- Arduino MEGA 2560 R3
- DFROBOT DHT22 Temperature & Humidity Sensor v2
- DFROBOT Ethernet Shield V3.0

(This brand of ethernet shield or DHT required me to remove or replace a file locally for the arduino code to execute, but I forget what)

### Instructions
1. Connect DHT sensor to Arduino. [OSU_DHTtoArduino.jpeg](./F4T_Monitoring/OSU_DHTtoArduino.jpeg) depicts OSU's connection scheme.
2. Upload [ModbusCommands.ino](./F4T_Monitoring/ModbusCommands/ModbusCommands.ino) to Arduino and turn it on. Check that is able to connect to F4T. Note IP address configured by DHCP from serial output.
3. To communicate with computer via ethernet, our Arduino needed a separate ethernet shield.
4. Run [F4TMonitor.py](./F4T_Monitoring/F4TMonitor.py) on a computer. Check Arduino IP address is correct and that connection is established.
5. Connect to website outputed in python terminal to view data. Computer logs data in a .csv file.
6. If temperature or humidity becomes too extreme, Arduino will shut off F4T and python code will email an alert to the code's alert_recipients.

## Transferring F4T Data Logs with TFTP
This process was harder to implement than the above. The F4T Temperature Controller can transfer its data logs via USB, Samba, or Trivial File Transfer Protocol (TFTP). Here are steps to set up a TFTP server on your Linux machine and have the F4T automatically send data logs to the server. Note this tutorial does not use the commonly used xinetd daemon.
### Creating the Server
1. On your hosting machine, install the `tftp-server` and `tftp` packages

`dnf install tftp-server`

`dnf install tftp`

3. You may have to make the TFTP service file or it may already exist `mkdir /etc/systemd/system/tftp.service`
4. Edit the TFTP service file `nano /etc/systemd/system/tftp.service`
5. Add the following lines
```
[Unit]
        Description = Tftp Server
        Requires = tftp.socket
        Documentation=man:in.tftpd

[Service]
        ExecStart=/usr/sbin/in.tftpd -c /path/to/data/logs/destination
        StandardInput=socket

[Install]
        Also=tftp.socket
```
5. You may have to make the TFTP socket file or it may already exist `mkdir /etc/systemd/system/tftp.socket`
6. Edit the TFTP socket file `nano /etc/systemd/system/tftp.socket`
7. Add the following lines
```
[Unit]
        Description=TFTP Server Activation Socket

[Socket]
        ListenDatagram=69
        SocketMode=0666
        BindIPv6Only=both

[Install]
        WantedBy=sockets.target
```
8. To employ your changes, run `systemctl daemon-reload`
9. Now start your tftp server `systemctl start tftp`
10. You can check the status of your tftp server by running `systemctl status tftp`
### Sending the Data Logs
**Note: The default TFTP username is "admin" and the default TFTP password is "1234"**
1. On the F4T (GUI version 04:07:0012), navigate to Main Menu > Data Logging > Data Log File Transfer
2. Enter the following credentials:

   Auto Transfer Type: TFTP

   Samba User Name: admin

   Samba Password: 1234

   Samba Path: /path/to/data/logs/destination

   Remote Host Name: TFTP Server host's IPv4

   Remote IP Address: TFTP Server host's IPv4 (same as Remote Host Name)

4. You can test your setup with "Transfer Files Now By" section and selecting "TFTP"
