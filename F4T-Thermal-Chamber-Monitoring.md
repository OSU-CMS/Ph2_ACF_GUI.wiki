# Monitoring F4T with DHT
Alternative to the TFTP process below, the F4T temperature and humidity can be monitored by a DHT sensor connected to an Arduino using the [F4T Monitoring](./F4T_Monitoring/) folder. The arduino code and overall premise is based on [UIC's repo](https://github.com/KalibMcEuen/UICThermalChamber).

### Instructions
1. Connect DHT sensor to Arduino. [OSU_DHTtoArduino.jpeg](https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/DEV/F4T_Monitoring/OSU_DHTtoArduino.jpeg) depicts OSU's connection scheme.
2. Upload [ModbusCommands.ino](./F4T_Monitoring/ModbusCommands/ModbusCommands.ino) to Arduino and turn it on. Check that is able to connect to F4T. Note IP address configured by DHCP from serial output.
3. To communicate with computer via ethernet, our Arduino needed a separate ethernet shield.
4. Run [F4TMonitor.py](./F4T_Monitoring/F4TMonitor.py) on a computer. Check Arduino IP address is correct and that connection is established.
5. Connect to website outputed in python terminal to view data. Computer logs data in a .csv file.
6. If temperature or humidity becomes too extreme, Arduino will shut off F4T and python code will email an alert to the code's alert_recipients.

### Notes
- Since the Arduino uses DHCP protocol, the IP address can change. To ensure that the Ethernet Shield and the script is communicating, you need the `self.arduinoIP` address of F4TMonitoring to be the same as localIP in the modbuscommands script. You can get the required IP address from the Ethernet shield by connecting the shield to Arduino IDE, and the Serial Monitor tool will print out the IP address required.
- To change the high and low temperature and humidity, you need to make sure that values agree in both the F4TMonitoring.py and ModbusCommands.ino .
- You can change the update cycle of the plots (it is currently set to 15 seconds)  in the line `len(self.datalogs) > ##`.
- Sensor Data will only be logged into the SD card when in danger zone.
- Additional Recipients for the danger zone alert system can be added in the `self.alertRecipients` list.

# Transferring F4T Data Logs with TFTP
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

* If the GUI doesn't launch and an error stating a QT plugin could not be used even though it was found, reboot your computer. This seems to be an issue with the QT framework that the GUI is written with and we have yet to determine a fix. 