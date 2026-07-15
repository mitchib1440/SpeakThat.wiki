## Seasonal
> ⓘ This section will only appear during the month of December.
### Festive Mode
When enabled, Bugdroid wears a Santa hat on SpeakThat's main screen. Happy holidays!

## Style
### Logo Style
Changes the colour of SpeakThat’s logo on the main screen. The option is revealed after one donation is made, and more options may appear in the list after further donations. This change is strictly cosmetic and does not affect SpeakThat’s behaviour in any way. It just supports development and keeps the app free of adverts for everyone.

## App Behaviour & Performance

### Battery optimisation exemption
As some devices aggressively kill applications running in the background to save battery, it isn’t uncommon for SpeakThat’s service to be stopped by your system. This option will prompt you to allow SpeakThat to continue running so that it can reliably read your notifications.

> ⓘ On some devices, you may need to do this yourself. You can find more specific details about how to keep SpeakThat running on dontkillmyapp.com.

### Auto-start on boot
Enabling this switch means SpeakThat will start its service when the device boots. This prevents you having to manually open SpeakThat to re-enable it every time you reboot your device.

### Accessibility permission
> ⚠ Since v1.8.5, the Google Play edition no longer has the accessibility permission due to a conflict with Google. So this feature is now only relevant to the GitHub and Store editions. 
Granting the accessibility permission to SpeakThat grants it a higher priority and is less likely to be subject to reliability issues. It also enables the “Press-to-Stop” feature. If you experience problems with SpeakThat failing to read notifications it should be reading, it is recommended to try enabling this permission.

### Service restart policy
SpeakThat’s service may encounter issues in some situations. This option attempts to restart the service under specific circumstances to enhance app reliability.

* **Never restart automatically**
  * If the service stops for whatever reason, don’t automatically restart it.
* **Restart only on crash**
  * Only restart the service after it crashes. This is the recommended option.
* **Restart periodically (every 6 hours)**
  * Restart the service every 6 hours even if it’s already running.

---

## Notification Settings
SpeakThat can create its own notifications to keep you updated on SpeakThat’s status.

### Persistent notification
Display a status in your notification shade. This lets you know that SpeakThat is active and the service is running. This notification features two action buttons.

> ⓘ On some devices, this will be a permanent notification that cannot be dismissed. Due to changes on Android, this may not be the case for your device. Avoid dismissing the notification for optimal results.

#### Pause
Pressing this button opens a small overlay titled "Pause SpeakThat" and contains three options.

* **Until you turn it back on**
  * Disables SpeakThat's master switch and will not automatically turn it back on.
* **For [time]**
  * Disables SpeakThat's master switch and will re-enable it after a set amount of time has passed.
  * You can adjust the time using the **+** and **-** controls underneath the three radio buttons. Default is `1h 0m`.
* **Until [next hour]**
  * Disables SpeakThat's master switch and will re-enable it at the top of the next hour.

#### Pause Rules
Pressing this button opens a small overlay titled "Pause Rules" and contains a list of your Conditional Rules and three options.

You will see a list of your currently active Conditional Rules. Any number of these can be selected, and you will then be able to disable your selection either permanently or temporarily.

* **Until you turn it back on**
  * Disables your selected rules and will not automatically turn them back on.
* **For [time]**
  * Disables your selected rules and will re-enable them after a set amount of time has passed.
  * You can adjust the time using the **+** and **-** controls underneath the three radio buttons. Default is `1h 0m`.
* **Until [next hour]**
  * Disables your selected rules and will re-enable them at the top of the next hour.

### Notification while reading
Only display a notification while actively reading. The notification will contain the text being read, and will dismiss on its own once speech has stopped. This notification features two action buttons.

#### Shut Up!
Pressing this cancels the readout immediately.

#### Open SpeakThat!
Pressing this opens the main SpeakThat UI.

---

## Notification History
These settings affect the display of your previous notifications on SpeakThat's main screen.

### Main screen history
Toggle on or off the the history on SpeakThat's main screen. I recommend disabling this if you are planning to take screenshots of SpeakThat to share online.

### Log system blocks in history
When enabled, SpeakThat will record background events (such as when a notification is blocked due to group summaries or duplication) and include them in the notification history. This is very helpful for troubleshooting why a notification wasn't read, but can easily flood your history.

---

## Enable Toast Notifications
Toast Notifications are the small bars of text that typically appear at the bottom of your device screen. They are temporary and typically fade away on their own after a few seconds.

SpeakThat features several toast notifications that tell you when and how SpeakThat gets enabled or disabled.

### Main app toggle
Shows a toast notification when you enable or disable SpeakThat manually from its master switch within the app.

### Quick Settings tile
Shows a toast notification when you enable or disable SpeakThat manually from the optional Quick Settings tile that can be displayed in your notification shade, the same way you would enable and disable other device functions such as WiFi and Bluetooth.

### Automation intents
Shows a toast notification when SpeakThat gets enabled or disabled from an external automation app such as Tasker or MacroDroid. See the Conditional Rules page for more information.

### Notification action
Shows a toast notification when SpeakThat gets enabled or disabled from its persistent notification's action buttons.

---

## Auto-Update Settings
> ⓘ This section will only appear if you are using the GitHub edition of SpeakThat.

### Check for Updates
Enabling this switch means SpeakThat will occasionally compare its current version with the latest available on GitHub. If a newer version is available, SpeakThat will display a banner on its main screen indicating that you are running on an older version, and it will also post its own notification if it has permission to do so. Interacting with either the banner or the notification will open the Update screen, allowing you to update SpeakThat from the app directly.

### Check Frequency
The interval that SpeakThat will check if a newer version is available. Only applicable if Check for Updates is enabled.

* **Daily**
  * SpeakThat will check for a new version every day.
* **Weekly**
  * SpeakThat will check for a new version every 7 days.
* **Monthly**
  * SpeakThat will check for a new version every 30 days.

---

## Data Management

### Export configuration
Saves all of your current settings (including filters, voice preferences, and behaviour settings) to a file that can be re-imported later to restore SpeakThat’s current configuration. You will also have the choice to export your Conditional Rules as well.

* By default, the file is saved using the following format: `SpeakThat_Config_yyyy-mm-dd_hh-mm-ss.json`
  * For example: `SpeakThat_Config_2025-12-09_01-37-41.json`
* The destination is chosen by you at the time of export, but the default will be in your phone’s Downloads folder.
* Upon importing, SpeakThat will set any invalid or unsupported values to their safe defaults. But it’s best not to modify the file outside of SpeakThat as it may cause problems when importing your settings. (Unless of course you crave chaos!)

### Import configuration
Reads from an exported settings file to restores SpeakThat’s to a previous configuration. This is the file you should have exported using the Export configuration feature.
As with the export feature, Importing will also ask you if you wish to import your Conditional Rules.

### Clear All Data
Remove all user data from SpeakThat and reset all settings to their default values.