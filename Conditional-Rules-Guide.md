SpeakThat features an advanced condition-based system for announcing notifications. This allows finer control over when notifications are announced based on various states your device may be in.

> ⚠ Remember that rules are evaluated every time a notification is received; they do not continuously monitor or remember state changes. When a notification is received, SpeakThat will check with each active rule to determine whether or not the notification should be read.

## Getting Started
With Conditional Rules enabled under the Conditional Rules section, the + button in the corner creates a new rule. You also have the option to choose one of the pre-made rules commonly used by users.

### Choose a Template 
Choose a pre-configured rule template and adjust the parameters. This is the easiest way to get SpeakThat behaving as you would like it as quickly as possible.

#### Bluetooth Headphones
Select your headphones from the list of paired Bluetooth devices and SpeakThat will only read notifications while they are connected.

> ⚠ This rule may require permission to access your precise location and to find nearby devices. [[Source](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions#declare)]

#### Only when Screen Off
SpeakThat will never read notifications while your screen is on. Great for users who want SpeakThat to remain silent while they are using their device.

#### Only on Home WiFi
SpeakThat will only read notifications if you are connected to the selected WiFi network.

> ⚠ This rule may require permission to access your precise location and to find nearby devices. [[Source](https://developer.android.com/develop/connectivity/wifi/wifi-scan#wifi-scan-permissions)]

#### Quiet Hours
SpeakThat will only read notifications between certain times. You will be prompted to select two times between which no notifications will be read. You will also be prompted to select the days of the week this rule should apply to.

---

## Create Custom Rule
Create a new rule entirely from scratch. Use this option if none of the pre-existing templates suit your needs.

Each rule is made up of Conditions, Actions, and optionally Exceptions.

### Rule Name
Enter a name for the rule. This is used to identify the rule in the list.

### Conditions
Conditions are checked when a notification is received. If the conditions are met, the rule is applied. At least one condition is required.

#### Logic
If you add more than one condition, you must choose how they are evaluated. This determines which combination of conditions must be met for the rule to be applied.

* **AND**
  * All conditions must be met for the rule to be applied.
* **OR**
  * At least one condition must be met for the rule to be applied.
* **XOR**
  * Only one condition must be met for the rule to apply. If more than one condition is met, the rule will not applied.

### Actions 
Actions define what happens when the rule is applied. Most commonly, this is used to skip the incoming notifications. But multiple actions can be added depending on your needs.

### Exceptions
If an exception is met, the rule will not be applied. 
Use exceptions to explicitly exclude situations where you don’t want the rule to be applied.

#### Logic
Just like with the Conditions, if you add more than one exception, you must choose how they are evaluated. This determines which combination of exceptions must be true for the rule to activate.

* **AND**
  * All exceptions must be met to cancel the rule.
* **OR**
  * At least one exception must be met to cancel the rule.
* **XOR**
  * Only one exception must be met to stop the rule being applied. If more than one exception is met, the rule will be applied as normal.

---

## Conditions

### Battery Percentage
This condition checks the current battery remaining on your device.

* **Mode**
  * Determines what value the condition is checking for.
  * **Above**: The condition will be met whenever your current battery percentage is over the selected value.
  * **Below**: The condition will be met whenever your current battery percentage is under the selected value.
* **Selected value**
  * Specifies the percentage your battery level must be above or below for the condition to be met. 

### Charging Status
This condition checks the whether or not your device is currently being charged.

* **Status**
  * Specifies whether your device needs to be charging or discharging for the condition to be met.
  * **Charging**: The condition will be met whenever your device is on charge.
  * **Discharging**: The condition will be met whenever your device is not on charge.

### Notification Contains
This condition checks to see if the contents of the incoming notification contains specific text.

* **Invert Condition**
  * This condition is met when the contents of the notification contains the specified text. When inverted, the condition is met when the notification does NOT contain the entered text.
* **Enter word or phrase**
  * Enter the text this condition should try to find in the notification contents.
* **Case-sensitive**
  * When checked, the text entered in the above text box will be matched exactly, including capital letters.

### Notification From
This condition checks to see if the incoming notification came from a specific app.

* **Manage Apps**
  * Opens the app-picker screen allowing you to decide which apps this condition should apply to.
* **Invert Condition**
  * This condition is met when the notification comes from one of the apps you have selected. When inverted, the condition is met when the notification comes from anything except those apps.

### Foreground App
> ⚠ Foreground App requires the Accessibility Permission. You can enable this in General Settings.

This condition checks to see if you have a specific app currently open.

* **Manage Apps**
  * Opens the app-picker screen allowing you to decide which apps this condition should apply to.
* **Invert Condition**
  * This condition is met when you are actively using one of the apps you have selected. When inverted, the condition is met when you are using anything except those apps.

### Device Unlocked
This condition checks whether your device is locked or unlocked. Your device is considered unlocked after you are past your lock screen.

* **Mode**
  * Determines what state the condition is checking for.
  * **Unlocked**: The condition will be met when your device is unlocked.
  * **Locked**: The condition will be met when your device is locked.

### Screen Orientation
This condition checks whether your screen is in portrait or landscape mode.

* **Mode**
  * Determines what screen state the condition is checking for.
  * **Portrait**: The condition will be met when your device is in portrait mode.
  * **Landscape**: The condition will be met when your device is in landscape mode.

### Bluetooth Device Connected
> ⓘ This condition may require special permissions.

This condition checks if a Bluetooth device is connected or disconnected.

* **Invert Condition**
  * This condition is met when a Bluetooth device is connected. Enabling Invert Condition will reverse this, so that the condition will be considered met when the Bluetooth device is not connected. 
* **Any Bluetooth Device**
  * Rather than checking a specific device, the condition will be considered met when any Bluetooth device is connected.
* **Specific Devices**
  * Enter your specific Bluetooth devices that will satisfy the condition when connected. You may add multiple.

> ⓘ This selection will be overridden if Any Bluetooth Device is enabled.

### Screen State (On/Off)
This condition checks if your screen is on or off.

* **Screen State**
  * **Screen is ON**: The condition will be met whenever your screen is on.
  * **Screen is OFF**: The condition will be met whenever your screen is off.

### Time Schedule
This condition checks if the current time is between the times you have configured.

* **Invert Condition**
  * This condition is met when the time is between the start time and end time. Enabling Invert Condition will reverse this, so the condition will be considered met when the time is not between the start time and end time. 
* **Start Time**
  * Set the time after which the rule will be applied.
* **End Time**
  * Set the time after which the rule will not be applied.
* **Days of Week**
  * Specify the time schedule to only apply to certain days of the week. Selecting all of them will cause the rule to apply every day.

### WiFi Network Connected
> ⓘ This condition may require special permissions.

This condition checks what wireless network your device is currently connected to.

* **Invert Condition**
  * This condition is considered met when your device is connected to a wireless network. Enabling Invert Condition will reverse this, so that the condition is considered met when your device is not connected to a wireless network. 
* **Any WiFi Network**
  * Rather than checking for a specific wireless network, the condition will be considered met when your device is connected to any wireless network.
* **Specific Networks**
  * Enter your specific wireless network that will satisfy the condition when connected. You may add multiple.

> ⓘ This selection will be overridden if Any WiFi Network is enabled.

---

## Actions

### Apply Custom Speech Format
If the rule conditions are met, this notification will be read using a custom speech format. This overrides your global setting and is only applied for this notification.

#### Preset
Use a standard preset built into SpeakThat.

* **Default**
  * The default option that will work for all scenarios.
  * *“{app} notified you: {content}”*
* **Minimal**
  * Only reads the app name and content. Quick and simple, but gives less context.
  * *“{app}: {content}”*
* **Formal**
  * Slightly longer than Default, with more emphasis on the app name.
  * *“Notification from {app}: {content}”*
* **Casual**
  * Healthy balance between Default and Minimal. May be too casual for some scenarios.
  * *“{app} says: {content}”*
* **Time aware**
  * Declares the time at which the notification arrived as well as its app name and content.
  * *“{app} at {time}: {content}”*
* **Content only**
  * Only reads the notification content and nothing else.
  * *“{content}”*
* **App only**
  * Only reads the name of the app that sent the notification.
  * *“{app}”*
* **Varied**
  * Similar to Default, but with more variety. Each notification will have a slightly different way of reading the notification. Selecting this option will remove the text box usually displayed in the Speech Format section.
* **Custom**
  * Entirely custom. Type your own structure in the text box, using the following placeholders:
  * `{app}`
    * The name of the app sending the notification.
    * For example, WhatsApp
  * `{package}`
    * The package name of the app sending the notification.
    * For example, com.whatsapp
  * `{content}`
    * The title and contents of the notification.
    * For example, Mitchi: I heard you’re using SpeakThat! How’s it going?
  * `{title}`
    * The title of the notification.
    * For example, Mitchi
  * `{text}`
    * The general content of the notification.
    * For example, I heard you’re using SpeakThat! How’s it going?
  * `{bigtext}`
    * The expanded notification contents.
    * For example, I heard you’re using SpeakThat! How’s it going? I’m always right here if you need any help getting set up or if you’re confused by my incredibly wordy expositions nobody asked for! Wow, these bigtext elements can be quite lengthy, can’t they? Are you bored yet? I certainly am!
  * `{subtext}`
    * The text displayed near the app name. This is usually empty.
    * For example, donkeyswag2
  * `{summary}`
    * The overview that may change when several messages group together.
    * For example, 2 new messages
  * `{info}`
    * The info text and additional details associated with the notification.
    * For example, Message from WhatsApp
  * `{time}`
    * The current time in the HH:mm format.
    * For example, 14:40
  * `{date}`
    * The current date in the MMM dd format.
    * For example, Jun 28
  * `{timestamp}`
    * The full timestamp, typically `{time}` and `{date}` put together.
    * For example, 14:40 Jun 28
  * `{priority}`
    * The assigned priority level of the notification.
    * For example, High priority
  * `{category}`
    * The category of the notification. (Call, message, media, etc)
    * For example, Message
  * `{channel}`
    * The notification channel ID.
    * For example, messages
  * `{ticker}`
    * The legacy “ticker” text that scrolled across the top of the screen in older versions of Android.
    * For example, New message received

> ⓘ Not all notifications provide every field. If a placeholder isn’t available for a given notification, SpeakThat will simply skip it.

> ⓘ Ticker text is depreciated and is only included for the sake of backwards compatibility.

#### Speech Format
Enter your custom speech format in the text box, and press the buttons below it to add placeholders.

### Override TTS Voice
> ⓘ This only affects the current notification. It does not change your global settings.
If the rule conditions are met, use a different text-to-speech voice instead of using the global setting. This can be helpful if you need readouts in another language for certain notifications.

#### Language
Specify a language preset built into SpeakThat.

#### Show specific voice
Allows the selection of a exact voice rather than having SpeakThat choose the best one. Useful if you want a voice with a distinct accent or tone.

#### Specific Voice (Advanced)
Shows the voices officially supported and recognised by your text-to-speech engine.

### Force Private
If the rule conditions are met, this notification will be read in Private mode. This means the app name will be read, but its notification content won’t.

### Override Private
If the rule conditions are met, this notification will be read out in full. Even if your other filters would typically place this notification in Private mode, this action will override it.

### Keep Emojis
If the rule conditions are met, this notification will retain its emojis even if "Remove Emojis" is enabled in the Filter Settings.

### Override Content Cap
If the rule conditions are met, this notification will use a different Content Cap setting than the global one you have set.

#### Disabled
Read the full notification and don’t trim its readout at all.

#### Word count limit
Restrict the readout to a set number of words. After this amount has been read, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Word count limit.

**Word count**
Set the number of words SpeakThat should read. Choose from 1 word to 200 words.

#### Sentence count limit
Restrict the readout to a set number of words. After this amount has been read, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Sentence count limit.

**Sentence count**
Set the number of sentences SpeakThat should read. Choose from 1 sentence to 50 sentences.

#### Time limit
Restrict the readout to a set number of seconds after the readout starts. After the readout has lasted this amount of time, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Time limit.

**Time limit (seconds)**
Set the number of seconds SpeakThat will read for. Choose from 3 seconds to 300 seconds.

### Skip this notification
If the rule conditions are met, don’t read the notification. SpeakThat will remain silent.

---

## Exceptions
Exceptions are configured just like conditions, but they behave differently.
While conditions determine when a rule applies, exceptions determine when a rule does not apply.
If an exception is met, the rule will not be applied. Even if all conditions are met. This allows you to exclude specific situations.

> ⓘ Exceptions are optional and aren’t required for most situations.