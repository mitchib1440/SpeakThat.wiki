SpeakThat can be controlled by external automation applications such as MacroDroid or Tasker. This is useful if you already use one of these automation tools and want SpeakThat to respond to automations you already have. This serves as a direct replacement to the standard Conditional Rules system, and only one can be selected at a time.

External automation allows an unprecedented level of control over when SpeakThat is active, but can be overwhelming for casual users.

> ⚠ External automation requires an additional app. If you don’t already have an automation app, you’ll need to download one or stick with Conditional Rules.

## How it works
SpeakThat is able to receive short messages from other apps. These messages can contain instructions for SpeakThat to follow, such as to enable or disable notification reading. On Android, these messages are called broadcast intents.

Android automation apps are able to send broadcast intents when specific user-defined conditions are met, such as when:

* a Bluetooth device is connected
* a wireless network is in range
* your device is within a specific geolocation
* you are using a certain app

## Setting Up 
This section will guide setting up an action for automation apps. I used MacroDroid during testing, but broadcast intents are universal across Android and will work with all powerful automation apps. I will assume you are already set up with a macro and ready to add its action. If a setting isn’t mentioned in this guide, leave it as blank or as its default value.

### Configure an Action
The type of action you need to select is normally called Send Intent.

* On MacroDroid, Send Intent is under the Device Actions category.
* On Tasker, Send Intent is under the System category.

### Target
Set Target to Broadcast. This means your automation app will send a broadcast intent rather than opening SpeakThat.

* Broadcast is the term used in most apps, but can be labelled as Broadcast Receiver

### Action
Action determines what SpeakThat should do when it receives the broadcast. SpeakThat has two valid options:

* To enable SpeakThat, enter `com.micoyc.speakthat.intent.ACTION_ENABLE_SPEAKTHAT`
* To disable SpeakThat, enter `com.micoyc.speakthat.intent.ACTION_DISABLE_SPEAKTHAT`

> ⓘ SpeakThat’s user interface features tap-to-copy buttons that copy these values to your clipboard, ready to paste directly into your automation app. Doing it this way greatly reduces the risk of typographical errors.

### Package
Package specifies which app the broadcast should be sent to. Apps are specified by their package name, which are unique to every app on your device.

* SpeakThat’s package name is `com.micoyc.speakthat`

### Class
Class tells your automation app the exact part of SpeakThat that listens for automation commands.

* SpeakThat’s receiver class is `com.micoyc.speakthat.automation.AutomationBroadcastReceiver`

### Flags
If your automation app supports this, you should select the following flags to ensure reliability.

* The flag `FLAG_INCLUDE_STOPPED_PACKAGES` instructs your automation app to send the broadcast even if SpeakThat hasn’t been opened recently.
* The flag `FLAG_RECEIVER_FOREGROUND` gives the broadcast a higher priority, making it less likely to be stopped or delayed by battery saving systems.

### Extra (Optional)
You can use one of your Extra slots to add some metadata to your broadcast. This won’t affect its functionality, but will give it a unique label that will show up in SpeakThat’s debug logs. If you submit a bug report or support request, I will ask that you have one of these set up.

* **Parameter name**
  * Enter `source` as the parameter name. This tells SpeakThat where the broadcast came from.
* **Value**
  * Enter a name of your choice that marks what this automation does in practical terms.
  * For clarity in debug logs, short labels without spaces are recommended.
  * Examples: `car-bluetooth`, `turn-on-at-home`, or `bedtime-silence`