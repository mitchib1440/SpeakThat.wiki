These settings control SpeakThat's optional **Summary** feature. This feature will compile all active notifications and read them out to you one by one at a specific time. It optionally uses a full-screen overlay to do this which will require permission to draw over other apps. Summaries can also be used in an audio-only mode.

> ⓘ This feature was heavily inspired by the implementation by DYNA Logix's notification reader, "Touchless Notifications Pro".

## Enable Summaries
The global switch for enabling or disabling Summary readouts.

---

## Overlay Permission
Summaries can use a full-screen UI to display your notifications. This is especially helpful if you dock your phone at night and wish to wake up to a curated summary of your notifications with a visual of each one.

### Visual Mode
The visual experience for summaries can be enabled or disabled here. This won't be available unless you have granted the permission for SpeakThat to display over other apps if you have not already granted it. This permission is required for visual mode to function.

---

## Notification Order
Decide the order in which notifications will be read.

### Oldest first
SpeakThat will start with your oldest notification and work its way forward. (Chronological order)

### Newest first
SpeakThat will start with your newest notification and work its way backward. (Reverse-chronological order)

---

## Daily Scheduler
Start a summary readout every day at a time of your choosing. If your screen is off at the time, you will need to unlock your device to cancel the summary.

### Enable Daily Scheduler
Activates the feature. When your specified time is reached, SpeakThat will begin its summary readout.

### Run Time
The time at which SpeakThat will begin its summary readout.

---

## Greeting Name
The name SpeakThat will begin the summary with. This will follow the time of day readout and will preceed the time readout. (For example, "Good morning, Mitchi! It is 9:30 AM!") Enter your name in the text box to have SpeakThat personally greet you at the start of each summary.

---

## Speech Pacing
Set the time gap between notifications. Higher values will give you more time to process each notification before the next one is read.

---

## Automation Intent Shortcuts
Start a summary from an external application like Tasker or MacroDroid using broadcast intents.

> ➜ See “[[External Automation Guide|External-Automation-Guide]]” for more information on controlling SpeakThat from external applications.

### Action
Action determines what SpeakThat should do when it receives the broadcast. SpeakThat has two valid options:

* To start a summary, enter `com.micoyc.speakthat.ACTION_TRIGGER_SUMMARY`

> ⓘ SpeakThat’s user interface features tap-to-copy buttons that copy these values to your clipboard, ready to paste directly into your automation app. Doing it this way greatly reduces the risk of typographical errors.

### Package
Package specifies which app the broadcast should be sent to. Apps are specified by their package name, which are unique to every app on your device.

* SpeakThat’s package name is `com.micoyc.speakthat`