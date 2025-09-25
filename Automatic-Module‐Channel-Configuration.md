Automatic Module-Channel Configuration for Coldbox

This page documents the new feature added to the Coldbox system that allows automatic module-channel configuration.

Overview

The Coldbox can test up to 8 modules simultaneously. Previously, channels were configured manually through JSON files. With the new feature, the system can now automatically determine how many modules are present and assign channels accordingly.

Automatic assignment starts from the lowest available channel and respects the list of working channels defined in the configuration file.

Working Channels

The configuration file includes a list called WorkingChannels, which defines the channels available for use. By default, all 8 channels are active:

WorkingChannels = [
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8
]


If you remove a channel number from this list, the system will skip that channel during module assignment. This is useful if a channel is broken or needs to be disabled.

👉 [Insert screenshot of config file highlighting the WorkingChannels list]

Automatic vs. Manual Configuration
Automatic Configuration

Enabled when using a JSON file that contains the word auto in its filename.

Example:

jsonFiles/instruments_osu_auto.json


The system automatically counts the number of modules input into the GUI and turns on the corresponding number of channels.

Channels are assigned sequentially from the lowest working channel available.

👉 [Insert screenshot of JSON file location in repo structure]

Manual Configuration

If you prefer to manually configure channel assignments, use a JSON file without the word auto in the filename.

This method follows the old system, where channels are explicitly set within the JSON.

👉 [Optional screenshot of example manual JSON file]

Usage Notes

Inputting module count:

Modules are entered into the GUI.

The system then turns on the correct number of channels based on the WorkingChannels list.

👉 [Insert screenshot of GUI where module count is entered]

Broken channels:

Remove broken channel numbers from the WorkingChannels list in the config file.

The system will automatically skip these when assigning channels.

Switching between automatic and manual configuration:

Use a JSON file with auto → automatic configuration.

Use a JSON file without auto → manual configuration.

Example Workflow

Update WorkingChannels in the config file to reflect working channels.

Select the appropriate JSON file:

*_auto.json → automatic setup.

Any other JSON → manual setup.

Input the number of modules into the GUI.

Coldbox assigns channels automatically (if using auto).

Open Questions (Need Clarification)

GUI interaction: How exactly does the user input the number of modules into the GUI? Is it a dropdown, text input, or something else? (We should document this clearly, maybe with a screenshot).

Error handling: What happens if the user inputs more modules than available working channels? Does the system throw an error, ignore extras, or handle it gracefully?

Default behavior: If WorkingChannels is empty or missing, what happens?