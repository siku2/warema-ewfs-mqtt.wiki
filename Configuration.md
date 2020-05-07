The configuration is found in the [`src/config.hpp`](https://github.com/siku2/warema-ewfs-mqtt/blob/master/src/config.hpp) file.

The configuration is compiled to the micro-controller.
For changes to take effect you need to rebuild and upload the code.

Open this file with your favourite text editor like [VSCode](https://code.visualstudio.com/) to get started.

# Basics

Let's start with the basic settings like network connection and MQTT server settings.
These are located at the top of the file and should be self-explanatory.
Make sure to keep the quotes (`""`) around the text otherwise it will no longer compile.

If you are running multiple chips with the code be sure to adjust the `MQTT_CLIENT_ID` so that they're unique.

# Controllers

The config defines an array called `CONTROLLERS`. This array contains all remote controls which are attached to the board.
You can connect any number of remote controls to the board as long as you have enough pins.
The default config already contains two controllers. Feel free to removed them completely if you don't need them.
Each entry in the array follows the following format:
`{controller profile, up pin, stop pin, down pin, select previous pin, select next pin}`

The following section will go over the first item, the "controller profile".

The 5 pin values are the locations where you need to connect the transistor base of the corresponding button.
Make sure that they're digital pins (starting with "D" like "D12").
**DON'T use the same pin for multiple transistors.**

The order in which you put your controllers determines the indices of the shutters.
Shutters are numbered across all controllers so the first shutter on the second controller will have the index following the last one on the first controller.

## Profiles

Not all controllers work exactly the same. Especially in regards to their internal timings.
This data is encapsulated is a profile.

This is a list of the supported profiles:
- `PROFILE_TIMER_8K`
- `PROFILE_HANDHELD_TRANSMITTER`

The names correspond with the device.

If there's no profile for the remote control you're using you should first check whether any of the existing profiles work.

Profiles are stored in the [`src/config_profiles.hpp`](https://github.com/siku2/warema-ewfs-mqtt/blob/master/src/config_profiles.hpp) file.

If you need to define a new profile because the existing ones don't work take a look at that file or open a new issue. 