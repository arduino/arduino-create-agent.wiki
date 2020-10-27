1. Start by installing the production version of the arduino-create-agent by going to https://create.arduino.cc/getting-started/plugin/welcome
(it's possible that you already have it: if you can see the arduino icon :infinity: in the tray bar).
2. Click on the icon in the tray bar and click **quit plugin**.
Now you have to replace the binary called `Arduino_Create_Bridge` with the one downloaded from the release page [here](https://github.com/arduino/arduino-create-agent/releases/tag/1.2.0-beta).

## Linux beta testing
The binary `Arduino_Create_Bridge` is located in `~/ArduinoCreateAgent-1.1/`, so just remove the old version using: 
```
rm ~/ArduinoCreateAgent-1.1/Arduino_Create_Bridge
```
At this point, you can download the beta version from [here](https://github.com/arduino/arduino-create-agent/releases/tag/1.2.0-beta): pay attention to download the correct version.
Once downloaded rename `arduino-create-agent` to `Arduino_Create_Bridge` and move it to the correct location with:
```
mv ~/Downloads/arduino-create-agent ~/ArduinoCreateAgent-1.1/Arduino_Create_Bridge
```
Now you can reboot the system. The agent should start automatically just like before. The only difference should be a different tray icon: the arduino logo with a white backgound.

## MacOS testing
The binary `Arduino_Create_Agent` is located in `~/Applications/ArduinoCreateAgent-1.1/ArduinoCreateAgent.app/Contents/MacOS/Arduino_Create_Bridge`, so just remove the old version with:
```
rm ~/Applications/ArduinoCreateAgent-1.1/ArduinoCreateAgent.app/Contents/MacOS/Arduino_Create_Bridge
```
At this point, you can download the beta version from [here](https://github.com/arduino/arduino-create-agent/releases/tag/1.2.0-beta): pay attention to download the correct version.
Once downloaded rename `arduino-create-agent` to `Arduino_Create_Bridge` and move it to the correct location with:
```
mv ~/Downloads/arduino-create-agent ~/Applications/ArduinoCreateAgent-1.1/ArduinoCreateAgent.app/Contents/MacOS/Arduino_Create_Bridge
```
Now you can reboot the system. The agent should start automatically just like before. The only difference should be a different tray icon: the arduino logo with a white backgound.

## Windows testing
TODO