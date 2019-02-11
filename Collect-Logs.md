**Note** The communication log between ONPC application and Onkyo device may contain information (like Onkyo device ID) that shall not be published in Internet. Do not post or save this log on any public Internet resources!

The communication log can be extracted as follows:
- You can use both: a real Android device (phone or tablet) or Android Emulator. The steps below describe how to collect log using a real device.
- Activate "Developer Options" for your Android device as described in [this post](https://www.androidguys.com/tips-tools/how-to-enable-developer-options-on-your-android/) 
- Ensure that you have ADB (Android Debug Bridge) on your PC. If not, install it as described [here](https://developer.android.com/studio/command-line/adb)
- Switch off Onkyo device
- Close the app on Android device
- Attach Android device to PC where ADB is installed
- Ensure that you Android device is detected by ABD. Open console and enter following command:

`adb devices`

*Desired output*

`> adb devices
List of devices attached
NB1GAS3xxxxxxxxx	device
`

*Bad output*: no devices found
- Clear logging buffer using command:

`adb logcat -c`

*Note*: this command has no output

- Start the logging recording into a file with name onpc.log using:

`adb logcat -s "onpc" > onpc.log`

- Start the app on Android device, switch on the receiver and perform necessary test scenario.
- Switch off the receiver and close the app 
- Abort the log dumping: press Ctrl+C in the console where adb logcat is running
- Compress the obtained log file onpc.log and send it per Email to developer
