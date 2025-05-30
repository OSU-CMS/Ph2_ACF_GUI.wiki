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
3. Click the green "Go" button to start tests and open [Test Window](Using-the-GUI#Test-Window).

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/more-documentation/Gui/icons/simpleGUIforwiki.png" alt="Simplified GUI screenshot">

# Expert Mode

## Home
1. Select fc7's
2. Click "Connect all devices"
3. Ensure Arduino information is correct
4. Click "New" to start a new test

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/what's-up-documentation/Gui/icons/expert%20home.png" alt="expert mode GUI screenshot">

## Test Selection Window
After clicking "New" on the expert home screen, the test selection window will appear. Here is a hardware labeling [diagram](Hardware#Nanochamber).

1. Select a test or test sequence
2. Enter module names and specifications
2. Click "Next"

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/what's-up-documentation/Gui/icons/start%20window.png" alt="start window">

# Test Window
1. Click "Run" to run tests
2. Click "Upload Results" to upload test results to Panthera

<img src="https://github.com/OSU-CMS/Ph2_ACF_GUI/blob/what's-up-documentation/Gui/icons/run%20window.png" alt="start window">


