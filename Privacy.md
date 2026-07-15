# Privacy Policy
SpeakThat respects ALL user privacy and works entirely on your device, even without internet access. The app does not feature any tracking or analytics features, and absolutely no advertisements whatsoever.

It does, however, feature an in-app event logging system. This is strictly used for development and debugging and is not used to track users. If you submit a bug report from within the app, your last 500 log entries will be shared with me. Log enties can contain things such as your navigation through the app’s UI, your language preferences, filters and rules you have configured, as well as the content of incoming notifications. You will have the option to redact anything from the logs before you submit the bug report, and you will have the opportunity to read the email you send to me before you actually send it. Read more about that on the [In-App Event Logger page](In‐App-Event-Logger).   While internet access is not required, SpeakThat may need it to download new text-to-speech voice data as well as to check for updates (if you are using the GitHub variant). The permission is not used for anything else.

Note: Downloading the app on Google Play subjects you to tracking and analytics sent to Google. SpeakThat has no control over this.

SpeakThat is open source and you can view its source code on the [GitHub page](https://github.com/mitchib1440/SpeakThat).

# Location Permissions
SpeakThat accesses your device's location information (including background location) to enable the automation of notification reading based on your environment. This is optional and enables specific features within the app.
Specifically, this data is used for:

* WiFi Network Detection: To allow users to create rules that enable or disable notification reading when connected to a specific WiFi network (SSID).

* Bluetooth Device Detection: To allow users to create rules that enable or disable notification reading when connected to specific Bluetooth accessories (e.g., a car head unit or headphones).

Technical Necessity: Under the Android operating system architecture, access to WiFi SSIDs and Bluetooth hardware identifiers is classified as Location Data. This is because information about nearby WiFi and Bluetooth devices can theoretically be used to triangulate your location. Therefore, SpeakThat requires location permissions to "sense" these nearby devices and networks to trigger your custom rules. If you do not enable these rules, SpeakThat will not request these permissions. Read more about what permissions SpeakThat requests or requires on the [Permissions](https://github.com/mitchib1440/SpeakThat/wiki/Permissions) page.

All environment detection is performed locally on the device.

* No Tracking: SpeakThat does not track, record, or store your GPS coordinates or physical location history.

* No Transmission: Your location data, WiFi network names, and Bluetooth device IDs are never transmitted to our servers or shared with any third parties.