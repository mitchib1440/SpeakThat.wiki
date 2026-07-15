 SpeakThat requires some permissions to work. Here is a list of permissions SpeakThat may request or make use of, depending on your usage.


🔴 = Required <br>
🟡 = Optional <br>
🟢 = Automatic <br>

---

🔴 **Notification Access** <br>
Requested on first boot. This gives SpeakThat the ability to read your notifications. Without this permission, SpeakThat cannot function. <br>


🟡 **Bluetooth Scanning** <br>
This may be requested as part of SpeakThat’s Conditional Rules system. SpeakThat can search for Bluetooth devices and act differently based on which ones are connected. <br>


🟡 **Location** <br>
Location permissions are required for WiFi and Bluetooth scanning on some versions of Android. SpeakThat never tracks your location! Background location is required if you have a WiFi automation setup in your Conditional Rules so SpeakThat can read your SSID. [[Source 1](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions#declare-android11-or-lower)] [[Source 2](https://developer.android.com/develop/connectivity/bluetooth/ble/background)] [[Source 3](https://developer.android.com/about/versions/13/behavior-changes-13#nearby-wifi-devices-permission)] <br>


🟡 **WiFi Devices** <br>
This may be requested as part of SpeakThat’s Conditional Rules system. Users may wish to enable SpeakThat only when connected to their home WiFi. This permission allows SpeakThat to enable or disable itself on certain WiFi networks. <br>


🟡 **Accessibility Service** <br>
This is a completely optional feature that enables advanced user controls. If enabled in Android's Accessibility settings, it allows you to use your hardware volume buttons to pause or stop notification readouts, provides enhanced gesture recognition, improves global media control, and allows use of the "Foreground app" Condition in the Conditional Rules. SpeakThat processes all of this entirely on-device without collecting any data. <br>


🟡 **Phone State** <br>
Requested if you enable the "Honour Phone Calls" feature. This allows SpeakThat to detect when your phone is ringing or you are in an active call so it knows to stay quiet and not read your notifications over your conversation. <br>


🟡 **Battery Optimization Exemption** <br>
Modern Android versions are very aggressive about putting apps to sleep to save battery. SpeakThat may request to be exempt from these optimizations so it isn't killed in the background, ensuring your notifications are always read reliably. <br>


🟡 **Run at Startup** <br>
Allows SpeakThat to automatically start its service in the background when you turn your phone on or reboot it. <br>


🟡 **Send Notifications** <br>
SpeakThat can optionally send notifications of its own to indicate when the service is active, and/or when the app is speaking. These are both completely optional and disabled by default. <br>


🟡 **Storage** <br>
SpeakThat features options to export your configuration. This means if you are switching to another device, you don’t need to reconfigure SpeakThat. Simply import the configuration file and your settings, including all of your filters, will be restored. <br>


🟡 **Alarms & Reminders** <br>
Both the **Summaries** and **Clock** features use this permission to schedule certain events at certain times. The Summaries feature uses this permission to accurately schedule when a summary can begin, and the Clock feature uses this permission to accurately sound a verbal announcement at your chosen time period. <br>


🟡 **Draw Over Other Apps** <br>
This will be requested if you enable SpeakThat's **Summaries** feature in Visual Mode. This will compile all active notifications and read them out to you, giving you a full-screen notification experience. This permission is not required if you do not use Visual Mode. <br>

🟡 **Install Apps** <br>
If you downloaded the app directly from its GitHub page, it will include a self-updater. This allows the app to install its own updates. You can still do this yourself if you’d prefer. Note that the self-updater uses the internet permission to check for latest versions, which of course is not the case for the variant downloaded from stores. <br>


🟢 **Quick Settings** <br>
Allows SpeakThat to add a convenient toggle switch to your Android Quick Settings drop-down menu so you can quickly pause or resume the reader. <br>


🟢 **Audio Settings** <br>
A silent system permission that SpeakThat uses to properly manage the Text-To-Speech audio, ensuring the volume is correct and the sound goes to the right place (like your phone speaker vs. Bluetooth headphones). <br>


🟢 **Internet** <br>
Currently only used for downloading network voices if you have the “Specific Voice” option in “Voice Settings” set to anything but Default. Note that this permission is not included or used in the Store edition of SpeakThat.<br>

---

<details>
<summary>Nerds click here</summary>
Below is the technical ledger of every `uses-permission` requested in the app's `AndroidManifest.xml` and exactly why it is required. Because SpeakThat supports Android 7 through Android 16, you will see several legacy permissions included for backwards compatibility.

| Android Permission | Technical Explanation |
| :--- | :--- |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Core requirement. Allows the `NotificationReaderService` to intercept and read incoming notifications. |
| `BIND_ACCESSIBILITY_SERVICE` | Optional. Powers `SpeakThatAccessibilityService` for hardware volume button overrides, gestures, and foreground app detection. |
| `BIND_QUICK_SETTINGS_TILE` | Powers `SpeakThatTileService` to provide a toggle in the Android Quick Settings shade. |
| `POST_NOTIFICATIONS` | Android 13+ requirement to display the persistent background service indicator and status updates. |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Android 14+ requirement. Explicitly declares the foreground service type to the OS, satisfying strict lifecycle rules so the TTS service can run properly. |
| `MODIFY_AUDIO_SETTINGS` | Allows the app to manage global audio settings, such as adjusting volume levels or reading the current ringer mode. |
| `RECEIVE_BOOT_COMPLETED` | Allows `BootReceiver` to restart the background service automatically after device startup. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Allows the app to request an exemption from Doze/background app killers to ensure reliable readouts. |
| `WRITE_EXTERNAL_STORAGE` | Legacy (`maxSdkVersion="28"`). Used on Android 9 and below to export configuration/backup files. |
| `INTERNET` | Used by the GitHub edition to check for and download updates, and the Play edition to utilise Google Play's billing service. This permission is not included with or used by the Store edition.|
| `READ_PHONE_STATE` | Required for the `TelephonyManager` to detect ringing/active calls for the "Honour Phone Calls" feature. |
| `ACCESS_COARSE_LOCATION`<br>`ACCESS_FINE_LOCATION`<br>`ACCESS_BACKGROUND_LOCATION` | Legacy requirement. Required by Android 12 and below to scan for Bluetooth (up to Android 11) and WiFi devices (up to Android 12) for Conditional Rules. Background location is needed to trigger rules while the screen is off. |
| `BLUETOOTH`<br>`BLUETOOTH_ADMIN` | Legacy requirement. Used on Android 11 and below to scan for and read the state of Bluetooth devices. |
| `BLUETOOTH_CONNECT`<br>`BLUETOOTH_SCAN` | Android 12+ requirement. Allows Bluetooth scanning for Conditional Rules without requiring Location access. |
| `ACCESS_WIFI_STATE`<br>`CHANGE_WIFI_STATE`<br>`ACCESS_NETWORK_STATE` | Required to read the current network state and SSID to trigger WiFi-based Conditional Rules. |
| `NEARBY_WIFI_DEVICES` | Android 13+ requirement. Allows reading the WiFi SSID without requiring Location access. |
| `SYSTEM_ALERT_WINDOW` | Required for the Summaries feature. Summaries are optional readouts covering all active notifications with a visual overlay. |
| `SCHEDULE_EXACT_ALARM` | Required for the Summaries, and Clock features. Both are options and need the ability to run at regular intervals. |
| `REQUEST_INSTALL_PACKAGES` | **GitHub Build Only.** Required for the built-in app updater to prompt the package installer for new versions. |
</details>