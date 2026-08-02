These settings relate to how SpeakThat reads your notifications, and how it acts while it is speaking.

## Notification Behaviour
Controls how SpeakThat processes notifications when one comes in while another is already being read.

### Interrupt
Stops reading the current notification and immediately starts reading the new one.

### Queue
Add the new notification to a queue, and read the queue in chronological order. Nothing will be skipped. The next notification in the queue will only be read once the current one has finished.

### Skip
Ignore the new notification while the current one is being read. Any notification received while SpeakThat is already reading will never be read.

### Smart
Notifications will behave exactly as they would in Queue mode, but Smart allows you to add Priority Apps that will always interrupt the current notification and skip all others in the queue as soon as they arrive.

> ⓘ The following option will ONLY appear if Smart is selected.

#### Priority Apps
This will only appear if your Notification Behaviour is set to Smart, and provides a text box in which you can add apps you wish to give priority to. As mentioned, these apps will always be read immediately and skip any other notifications in SpeakThat’s queue.

To add an app to the priority list, type its name into the text box, select it from the list, and press Add. These apps will appear in a vertical list directly below the text box. Apps can be removed from the list by pressing the bin icon.

---

## Media Behaviour
Controls what happens when SpeakThat tries to read a notification while you have audio already playing. (Such as videos or music)

### Ignore
Read the notification as if there was no media playing. This can make it difficult to hear either but is more reliable on most devices.

### Pause
Pause the media, begin reading the notification, then unpause the media once speech has finished.

> ⚠ Pause may not be supported on every device, and greatly depends on the audio app you are using. SpeakThat will send a “pause request” to your media app, though not all apps honour pause requests and your device’s manufacturer can cause issues as well depending on how heavily they have modified their version of Android.

### Lower audio
Request the app playing audio to lower its volume temporarily while SpeakThat reads the notification. This is the default option as it’s friendliest on the ears and avoids sharp changes.

> ⚠ Just like Pause, Lower audio (also known as “audio ducking”) is notoriously inconsistent. SpeakThat will send an “audio focus request” to your media app. And while many official Android/Google apps (like YouTube Music) follow recommended Android audio behaviour, others (like Poweramp) are known to ignore these requests. Thus, Lower Audio will not work consistently. Your mileage will vary depending on what device and apps you use. There is nothing SpeakThat can do to change this.

> ⓘ The following option will ONLY appear if Enable Legacy Duck/Pause Hacks is enabled in Compatibility Settings.

#### Ducking volume
Set the volume your audio will temporarily be lowered to during speech. The slider accepts values between 0% and 100%, this being a percentage of the original volume.

> ⚠ This only affects the Manual volume control fallback mode. The system handles its own ducking volumes natively if the focus request succeeds.

### Silence
Do not read notifications while audio is already playing.

---

## Honour System Modes
Decide which states your device being in will cause SpeakThat to fall silent and stop reading notifications.

### Honour Do Not Disturb mode
When enabled, SpeakThat will not read notifications when your phone is on Do Not Disturb mode.

### Honour phone calls
When enabled, SpeakThat will not read notifications during active phone calls.

### Honour Silent mode
When enabled, SpeakThat will not read notifications when your phone’s ringer is set to Silent.

> ⓘ Most devices will force SpeakThat to become silent while in Silent mode regardless, but this option exists for the few devices that don’t.

### Honour Vibrate mode
When enabled, SpeakThat will not read notifications when your phone’s ringer is set to Vibrate.

---

## Shake-to-Stop
Stop ongoing readouts by shaking your device. The sensitivity can be adjusted to make this easier or harder to activate, depending on your preference.

### Enable Shake-to-Stop
Activates the feature. When SpeakThat is reading a notification, it will begin listening to your device’s accelerometers. When the threshold is reached, the readout will be aborted.

> ⓘ The following options will ONLY be visible if Enable Shake-to-Stop is enabled.

### Shake intensity
Sets how aggressively you will need to shake your device to stop ongoing readouts. The slider allows you to select a value between 5 (a gentle tap) and 25 (nothing short of an earthquake)

### Required Shakes
Determine the amount of shakes required to activate the feature.

#### 1 Shake
Requires the device to be shaken once

#### 2 Shakes
Requires the device to be shaken twice

#### 3 Shakes
Requires the device to be shaken thrice

### Shake test
Allows you to test your shake intensity level. Press the “Start test” button and shake your device until you see the white bar reach the marked spot. This is the force required to activate Shake-to-Stop.

### Timeout settings
SpeakThat starts listening to your device’s accelerometers when text-to-speech begins, and stops listening when text-to-speech finishes. There are cases, however, where SpeakThat may not stop listening as expected. This can be due to software glitches or app conflicts on your device.
The timeout setting allows you to decide at what point SpeakThat will disable the accelerometers, whether it’s speaking or not. This option varies from 5 seconds to 5 minutes.

> ⚠ Setting this too low will cause your device’s accelerometers to be shut down before text-to-speech concludes. Setting this too high will result in excess battery drain if SpeakThat fails to shut off the accelerometers naturally.

### Disable timeout
Turn off the safety timeouts completely. Leave this switch off alone unless you’re in a very specific situation. Turning this on could be detrimental to your battery health.

> ⚠ If SpeakThat fails to disable the accelerometer once text-to-speech has finished, the sensors will remain on until the next readout, and your battery life will drop significantly. Only enable this option if you know what you’re doing.

---

## Wave to Stop
Stop ongoing readouts by covering the proximity sensor on your device. (Typically right next to the front-facing camera)

### Enable Wave to Stop
Activates the feature. When SpeakThat is reading a notification, it will begin listening to your device’s proximity sensor. When the threshold is reached, the readout will be aborted.

> ⓘ The following options will ONLY be visible if Enable Wave to Stop is enabled.

### Required Waves
Determine the amount of shakes required to activate the feature.

#### 1 Wave
Requires the sensor to detect one wave

#### 2 Waves
Requires the sensor to detect two waves

#### 3 Waves
Requires the sensor to detect three waves

> ⓘ The following option will ONLY be visible if **1 Wave** is selected.

### Wave hold time
How long the proximity sensor must stay covered before Wave to Stop triggers.

### Timeout settings
SpeakThat starts listening to your device’s proximity sensor when text-to-speech begins, and stops listening when text-to-speech finishes. There are cases, however, where SpeakThat may not stop listening as expected. This can be due to software glitches or app conflicts on your device.
The timeout setting allows you to decide at what point SpeakThat will disable the proximity sensor, whether it’s speaking or not. This option varies from 5 seconds to 5 minutes.

> ⚠ Setting this too low will cause your device’s proximity sensor to shut down before text-to-speech concludes. Setting this too high will result in excess battery drain if SpeakThat fails to shut off the sensor naturally.

### Disable timeout
Turn off the safety timeouts completely. Leave this switch off alone unless you’re in a very specific situation. Turning this on could be detrimental to your battery health.

> ⚠ If SpeakThat fails to disable the proximity sensor once text-to-speech has finished, the sensor will remain on until the next readout, and your battery life will drop significantly. Only enable this option if you know what you’re doing.

---

## Pocket mode
Normally, SpeakThat prevents readouts from starting if the proximity sensor is covered.
Pocket mode overrides this behaviour, allowing readouts to begin even when the phone is in your pocket. However, if the sensor is covered after a readout has started, the readout will still be stopped. 

### Allow readouts when sensor covered
Enables Pocket mode, allowing readouts if the sensor was covered before the readout started.

---

## Swipe to Stop
Stop ongoing readouts by dismissing the notification being read.

> ⓘ This works very well for smartwatches, allowing you to discreetly cancel readouts from your wrist.

### Enable Swipe to Stop
Activates the feature. When SpeakThat is reading a notification, dismissing it will also cancel the readout.

> ⓘ The following options will only be available if Enable Swipe to Stop is on.

### Keep reading if dismissed from a watch
Allows you to clear the notification from your smartwatch screen without interrupting the phone's audio readout.

### Stop if the app auto-cancels the notification
Silences SpeakThat if the app that sent the notification automatically removes it.

---

## Press to Stop
Stop ongoing readouts by pressing both volume buttons at the same time.

> ⚠ This feature requires the Accessibility permission, found in General Settings. As such, will not be available on the Google Play version of SpeakThat.

### Enable Press to Stop
Activates the feature. When SpeakThat is reading a notification, pressing both of your device’s volume buttons at the same time will stop the readout.

> ⓘ Press to Stop is typically only active when your device screen is on. Don’t be alarmed if Press-to-Stop seems to be non-functional if you aren’t actively using your phone.

---

## Android Auto
Change how SpeakThat behaves when connected to a vehicle via Android Auto.

> ⓘ Keep in mind that SpeakThat doesn't have much control over how your vehicle handles audio when connected this way.

### Disable SpeakThat for Android Auto
Don't read notifications when Android Auto is connected. Android Auto has its own notification reading ability, so enable this if you prefer to use the native feature.

### Disable Bluetooth SCO
Don't simulate a phone call when reading notifications when connected to Android Auto. This is enabled by default and shouldn't really be touched unless you have a specific use case. Phone call simulations can cause your vehicle to display SpeakThat on its screen, which will cause your existing apps such as navigation or music players to be hidden.

---

## Custom App Names
Change the name of apps for readouts. If an app’s name sounds unnatural during readouts, change it to a more speech-friendly name, or correct pronunciation your TTS engine never seems to get right.

> ⓘ Yes, this feature exists because of Elon Musk.

### App package name
This text box allows the input of an application’s package name. Tap the box and begin searching for an app installed on your device. You can also type an app’s package name directly if you happen to know it.

### Custom name
This is where you input the new name for the app. You can swap the name out for something entirely different (such as turning X back into Twitter) or you can correct pronunciation (such as turning SpeakThat! into speak that)

Once you have filled both text boxes, press the Add custom app name button to save it. SpeakThat will now replace the app’s default name with your custom one.

---

## Delay Before Readout
Adds a short pause between a notification arriving and SpeakThat beginning to read it. This can be useful for allowing your notification sound to finish, giving you extra time to manually silence the readout before it even starts (by using Shake-to-Stop, Wave-to-Stop, or Press-to-Stop) or simply for personal preference.

* **None**
  * Begins the readout as soon as SpeakThat has processed it.
* **1 second**
  * Waits 1 second before commencing readout.
* **2 seconds**
  * Waits 2 seconds before commencing readout.
* **3 seconds**
  * Waits 3 seconds before commencing readout.

---

## Earcon
Plays a short sound effect before a readout begins. This is enough to give you a soft heads-up that your device is about to start speaking, and gives you an early opportunity to stop if you need to. SpeakThat has 10 unique sounds to choose from, or you can select "None" to skip the earcon entirely.

> ⓘ If you have an earcon set, SpeakThat's speech will be delayed by approximately 1 second in addition to any existing delay you set in the above section.

---

## Notification Cooldown
Prevent certain apps from having their notifications read several times within a set time window. This is useful for notifications that you want to receive updates from, but that tend to notify you several times for similar things.

> ⓘ This feature is useful for WiFi-connected doorbell apps, as you are sometimes notified when a person is detected, then again when they detect the person’s face, and again when the person presses the doorbell.

### Search apps or enter package name
Input the name of the app you want to add a cooldown to. It will show up in a list matching your search, or you can add its package name manually if you know it. Press the Add button to add the app to the list directly underneath.

### Cooldown time
Under each app in the list is a button indicating its cooldown time. This can be tapped and a modal will appear allowing you to specify an exact cooldown duration. The maximum time allowed is 24 hours.

You can remove apps from the list by pressing the **bin** icon directly to the right.

---

## Content Cap
Restrict readouts to a specific length or time. Useful for very long notifications where you only need the first section.

### Disabled
Read the full notification and don’t trim its readout at all.

### Word count limit
Restrict the readout to a set number of words. After this amount has been read, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Word count limit.

#### Word count
Set the number of words SpeakThat should read. Choose from 1 word to 200 words.

### Sentence count limit
Restrict the readout to a set number of words. After this amount has been read, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Sentence count limit.

#### Sentence count
Set the number of sentences SpeakThat should read. Choose from 1 sentence to 50 sentences.

### Time limit
Restrict the readout to a set number of seconds after the readout starts. After the readout has lasted this amount of time, the readout will be ended.

> ⓘ The following option ONLY appears if Content Cap is set to Time limit.

#### Time limit (seconds)
Set the number of seconds SpeakThat will read for. Choose from 3 seconds to 300 seconds.

---

## Skip Repeated Prefix
Stops SpeakThat repeating the beginning of the notification (including its speech format) if the opening content hasn't changed. For example, if you receive two message from someone in quick succession, SpeakThat will skip saying that person's name for subsequent readouts.

### Skip repeated notification prefixes
Enables the feature.

> ⓘ The following option ONLY appears if **Skip repeated notification prefixes** is enabled.

### Prefix Memory Timeout
Set the amount of time required for SpeakThat to forget the prefix stored in its memory, and go back to reading subsequent notifications in full.

---

## Speech Format
Define how SpeakThat structures its sentences. Choose between set presets, a varied mode, or write your own using placeholders for the app name, content, time, etc.

### Format preset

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
    * For example, username72
  * `{summary}`
    * The overview that may change when several messages group together.
    * For example, 2 new messages
  * `{info}`
    * The info text and additional details associated with the notification.
    * For example, Message from WhatsApp
  * `{time}`
    * The current time in the HH:mm format. 12-hour or 24-hour time formatting is inherited from your system settings.
    * For example, 14:40
  * `{date}`
    * The current date displayed as the full month and the day.
    * For example, June 28
  * `{timestamp}`
    * The full timestamp, typically `{time}` and `{date}` put together.
    * For example, 14:40 June 28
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

> ⓘ Ticker text is depreciated and is only included for backwards compatibility.