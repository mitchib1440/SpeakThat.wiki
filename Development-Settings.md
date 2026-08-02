Options and tools added to aid with development of SpeakThat. These controls are generally not recommended for the end-user to interact with but are useful for establishing where problems may be coming from. If you submit a bug report or a support request, you may be asked to change some of these settings to narrow down the causes.

## Debug Tools
Information and testing functions useful for debugging.

### Show Notification History
Opens a new screen showing your 5 most recent notifications.

#### Filter Similar
Use the selected notification as a template and create a rule that will match similar notifications in the future. Choose how SpeakThat decides what “similar” means:

> ⓘ If you’re unsure which option to choose, start with Smart pattern — it works well for most notifications and adapts automatically to small changes. 

* **Smart pattern**
  * Creates a flexible pattern based on the original notification text. SpeakThat replaces parts of the message that commonly change - such as times, dates, numbers, percentages, file sizes, URLs, and email addresses - with placeholders. Extra whitespace is also removed. This processed version is saved as the rule. When a new notification arrives, SpeakThat converts those placeholders back into matching patterns and checks whether the incoming text fits (case-insensitive). Best for notifications where the wording stays mostly the same, but values like dates, times, or numbers change (for example, delivery updates, reminders, or status messages).
* **Keywords only**
  * Creates a rule based only on the most important words in the notification. SpeakThat removes numbers, dates, URLs, percentages, and other variable content, then strips out common filler words. Up to the first four remaining “meaningful” words (longer than two characters) are used to create the rule. Best for short or loosely structured notifications where you just want to match the general topic rather than exact wording.
* **Exact text match**
  * Matches the notification title and text exactly as they appear. Only notifications with the same wording will be filtered. Best for notifications that are always identical and should be filtered with absolute precision.
* **All notifications from this app**
  * Ignores the notification text entirely and filters all notifications from the selected app. This adds the app to the App Blacklist. Best for apps whose notifications you never want SpeakThat to read at all.
  * **Block completely**
    * Matching notifications will be ignored by SpeakThat and nothing will be read.
  * **Make private**
    * Matching notifications will be read in Private mode. This will announce the app name, but keep the notification content hidden.

### Battery Optimization Report
Display information about SpeakThat’s battery usage and any problems it may be having. This can identify problems if you find that SpeakThat is consuming more power than it should be on your device.

#### Export Report
The report can be exported for sharing with me.

### Repair Word Blacklist
SpeakThat’s Word Blacklist feature received a change in how it formats entered words in version 0.5.0 in response to a bug that caused SpeakThat to behave erratically if blacklisted words contained certain characters. The Repair Word Blacklist option attempts to correct these words by reformatting blacklisted words entered in older versions to the newer format. This remains as a legacy option and may be removed in an upcoming update.

### Background Process Monitor
Displays the status of SpeakThat’s background services. This includes its main notification reader service (responsible for processing and reading notifications), as well as its sensor listening service (responsible for detecting whether you are waving your hand over your devices proximity sensor or shaking your device, for Wave to Stop and Shake to Stop functionality respectively). The former especially is prone to being killed by the system.

### Installation Source Debug
Detects whether the app was installed from the Google Play Store, a Play Store alternative, or a direct installation. This detection is used for debugging as the installation source often changes SpeakThat’s behaviour. The installation source is attached to your debug logs when you submit a bug report.

#### Re-detect
Run the detection logic again to re-evaluate where SpeakThat was installed from.

#### Reset Cache
Remove the cached result stored from previous detections.

### Test Rule System
Detect whether or not notifications should be read at the current moment according to SpeakThat’s built-in Conditional Rules system. If you find notifications are not being read, this test will determine if the Conditional Rules system is responsible for blocking notifications.

### Test Settings
Display the current settings configuration. This is an easy way for me to visualise whether a problem is caused by conflicting settings. 

#### Test TTS
Play a small pre-written section of speech to test your current text-to-speech settings. Currently this only supports English.

#### Refresh
Re-run the evaluation logic and evaluate all settings again.

#### Export
Share the text result of the test through any method of your choosing.

### Reset Statistics
Remove all statistics and reset them to 0. You can view the full list of statistics at the bottom of the About page. 

> ⚠ This action cannot be reversed.

### Notification Listener Health
Information about the status of SpeakThat’s background services. The notification listener service which feeds your notification information to SpeakThat is prone to being shut down by Android for security and battery saving reasons. This section displays the status and last activity of SpeakThat’s core logic for troubleshooting and debugging.

#### Try Again
Refresh the notification listener health and attempt to rebind the listener if it has been disconnected.

#### Permission Settings
Open the Android permission settings for notification access. This is the permission you should have already granted during the onboarding flow. 

#### Battery Optimization Exemption
Open the General Settings screen where you can enable the Battery Optimization Exemption, which reduces the chance of your device killing SpeakThat to save battery.

---

## Logging Configuration
Control which events are logged in SpeakThat’s built-in event logging system. These are the logs that get sent to me if you submit a bug report.

### Verbose Logging
Save detailed debugging information about SpeakThat’s performance, service status, and actions in the debug logs.

### Filter Logging
Save information about SpeakThat’s filtering process, such as blacklisted words, app filtering, and word swaps, in the debug logs.

### User Action Logging
Save your interactions with SpeakThat’s user interface in the debug logs. This helps me trace your usage and eliminate the possibility of user error when supporting you.

### System Event Logging
Save internal events, such as the notification listener service being disconnected or SpeakThat being killed by the system, to the debug logs.

### Notification Logging
Save information about your notifications to the debug logs. This will include all notification text content, titles, and app names. You can disable this if you wish, but I may not be able to help you if you encounter problems with the app.

---

## Broadcast to Stop
An advanced feature for power-users who want to abort readouts from an external automation app such as Tasker or Macrodroid. This is an advanced feature and is not recommended for casual users. This uses a secret key randomly generated by SpeakThat to ensure other apps can't hijack SpeakThat and cancel readouts constantly.

### Enable Broadcast to Stop
Activates the broadcast receiver and allows SpeakThat to listen for stop commands from across the system.

#### Action
`com.micoyc.speakthat.action.ABORT_READING`
This is the command your automation app sends to SpeakThat.

#### Package name
`com.micoyc.speakthat`
This is the unique identifier for SpeakThat.

#### Secret extra name
`secret`
This is the parameter name for one of the `extra` slots in your automation app.

#### Secret value
This is a randomly generated token you must paste into the extra slot you titled "secret". SpeakThat needs to receive the same key with no typos or the request to abort a readout will be ignored.

#### Regenerate secret
Generates a new secret token should you ever need to. The old one will no longer work.

---

## Depreciated Features
Features that once existed in SpeakThat under other settings categories but are no longer supported or developed.

### Dark mode
Sets the app’s UI to a darker theme. This significantly reduces eye strain.

> ⓘ Since version 1.7.1, dark mode was removed from General Settings so development time can be better spent on fixing bugs and other features. Dark mode is the default option and is no longer developed. This switch exists for compatibility.

---

## Live Log Display
A display of SpeakThat’s internal event logger.

> ⓘ As of version 1.1.0, the log display no longer updates in real time due to substantially increased battery drain.

### Refresh (First icon in the top right corner)
Refreshes the log display to show all current log entries.

### Delete (Second icon in the top right corner)
Clears all existing debug logs. This is very helpful for debugging as a clean debug log is easier to read.

### Export (Third icon in the top right corner)
Saves all current log entries to a plain text file, and brings up the standard Android sharing options.

---

## Debug Crash Logs
SpeakThat saves crash logs when it encounters an unexpected issue. The Debug Crash Logs button displays crash-related information. If there are crash reports saved on your device, they will show up here.

### Force Test Crash
Intentionally crashes the app for debugging SpeakThat’s ability to handle crash modes.

### Test Lower Audio
Runs a quick compatibility check for the Lower Audio (audio ducking) feature. This tests your device’s response to audio focus requests, which are required for audio ducking.

### Test Crash
Intentionally crashes the app for debugging SpeakThat’s ability to handle crash modes. After confirming with the dialog, SpeakThat will begin a two-second countdown before crashing itself.