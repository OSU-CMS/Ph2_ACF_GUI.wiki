# Login Screen
When you launch the GUI, this screen will appear. You can log in with your Panthera credentials to upload results to Panthera. To bypass Panthera log in, you can enter the username

`local` for non-expert mode

`localexpert` for expert mode

with no password.

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/Login%20Screen.png" alt="Simplified GUI screenshot" height="500">



# Non-Expert Mode
After logging in you will see status indicators for the database, HV, LV, FC7, Temp/Humidity.  If you are running locally, then the database indicator will be red.  If anything else is red you can click the "Refresh" button to attempt to reconnect all the devices.  If you are ready to test a module you should:
1. Either manually (on a keyboard) enter an module id into the "Serial Number" box and press "enter" on the keyboard or scan a QR code with your scanner (if you have one).
2. (Optional) Choose "Quick Test" if you don't want to run the full suite of tests.
3. Click the green "Go" button to start the tests.

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/simpleGUIforwiki.png" alt="Simplified GUI screenshot">

# Expert Mode
After logging in, you will need to specify some hardware configurations.  
1. Choose FC7 by click the "Use" button next to the appropriate FC7.
2. If you are using the Peltier control you should click "Start Peltier", enter you temperature setting, click "Set Temperature", click "Turn on Peltier".
3. If you would like to use arduino monitoring, make sure the check box "Use Arduino Monitoring" is selected, and then click "Use" next to the appropriate arduino.
4. Device configurations are set in `Gui/siteConfig.py`, you can click "Connect all devices" to connect HV and LV devices as well as your other devices if you have that set up. 

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/what's-up-documentation/Gui/icons/expert%20home.png" alt="expert mode GUI screenshot">

5. Clicking "New" will open a window for running a new test.  You will choose which test(s) you would like to run and which type of module you are testing.  You will also need to enter the Module serial number, FMC number (L12 or L8), and FMC port number (0-3) in the provided fields.  Once you've done that, you can choose the power mode (direct or SLDO) and click "Next".  If you are manually controlling your HV and LV, a window will open asking if you want to continue.  Click "Yes" to open a new window for running test. 
6. When the next window opens, click "Run" to begin the test(s).

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/empty%20run%20window.png" alt=" entering module information in expert mode GUI">

Shown below are two examples of how the module data should look after the serial number, FMC number, and FMC port number are provided. The test selected for these examples is TFPX_Assembly_QC. These examples are shown with modules SH0012, and RH0104. As can be seen, the rest of the information, including the Type and HDI Version, is auto-filled once the serial, FMC, and FMC port numbers are provided. 

SH0012:

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/SH0012%20example.png" alt="example information in the run window for module SH0012">

RH0104:

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/RH0104%20example.png" alt="example information in the run window for module RH0104">
