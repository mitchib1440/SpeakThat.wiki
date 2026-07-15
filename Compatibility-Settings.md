Fixes for common device-related issues. 

## Audio Output Settings
SpeakThat uses Android’s audio system to play its voice.
Android splits audio into different “channels” (sometimes known as “streams”) so apps can behave nicely together. This allows for convenience features like music lowering temporarily when a navigation app speaks, or alarms staying loud even if everything else is muted.

> ⓘ Different channels typically have separate volume sliders on your device. You may need to enter Android’s volume settings to see them all. Follow this official Android guide for more information.

### Audio stream type
Sets the channel SpeakThat will use for its speech. This will also determine the volume slider you will need to adjust should you want to modify SpeakThat’s volume.

* **Media**
  * The same channel used for general audio such as videos, music, and social media. This is the default option as it’s the most predictable across all devices.
* **Notification**
  * The same channel used for your notification sounds. May be louder or quieter on some devices. If Media isn’t working well for you, or you want SpeakThat’s volume to act independently of your music volume, this is the next best option.
* **Alarm**
  * The same channel used for your alarms. It is usually very loud and may bypass Do Not Disturb mode, depending on your manufacturer. It’s also unlikely that your volume buttons will have an effect on it. This will provide more reliability at the cost of control, and is sure to be too loud for many situations. Not recommended for SpeakThat.
* **Voice Call**
  * The same channel used for phone calls. SpeakThat’s audio may sound compressed as a result of using this, as it would over a typical phone call. Depending on your phone manufacturer, it may put your device in “call mode” which may affect other apps. Not recommended for SpeakThat.
* **Assistance**
  * The same channel used for virtual assistants such as Google Assistant. This option may be useful to enforce compatibility for very specific devices or for other accessibility apps, but is generally not recommended for SpeakThat.

> ⓘ The following option will ONLY appear if Voice Call is selected.

### Use speakerphone for Voice Call
If your Audio stream type is set to Voice Call, an extra switch will be displayed under the options. This enables the use of speakerphone for SpeakThat’s voice, making it much louder.

### Stream volume
This slider adjusts the volume of the currently selected audio stream, though it’s always worth checking the slider for yourself following the guide mentioned in the Audio Output Settings section. There is no default value for this slider as it simply reflects what your current system volume is set to.

### Content type
This tells Android what kind of sound SpeakThat is producing so that the system can handle audio mixing correctly. It is strongly recommended to leave this set to “Speech” unless you have a reason to change it. (For example, some text-to-speech engines refusing to play audio unless they play as Music)

* **Speech**
  * This is the default option and is recommended for all users. Android will understand that SpeakThat is producing a human voice and will ensure it has the clarity and priority it needs to be heard clearly.
* **Music**
  * SpeakThat’s audio will be treated like a music track. This is rarely useful for a text-to-speech engine and may override audio ducking. Not recommended for SpeakThat.
* **Notification Sound**
  * The same type used for standard notification sounds such as dings and jingles. These are able to interrupt music and may be exempt from some audio modes and Do Not Disturb on some devices. Not recommended for SpeakThat.
* **Sonification**
  * Used for UI beeps and clicks. It’s designed for very short sounds and is not ideal at all for spoken words. Not recommended for SpeakThat.

### Don't Use Speaker
Prevent SpeakThat from reading via your phone's in-built speakers.

---

## Bluetooth Phone Call Simulation
Open a dialog box and select your Bluetooth device. When reading a notification through this device, SpeakThat will simulate a phone call. This helps certain devices prioritize SpeakThat's voice.

---

## Audio Ducking Compatibility
Experimental functions and features that may improve your experience, but are not encourage in Android’s official documentation and too “hacky” to be considered real SpeakThat features.

### Disable Media Behaviour Fallback
SpeakThat’s Media Behaviour for lowering audio can fail on some devices. This is entirely dependent on what device you use, and how that manufacturer has customised Android’s audio stack. Enabling this switch means that if a Media Behaviour method fails, no attempt will be made for any alternative logic and the notifications will simply be read while your other media is still playing.

### Enable Legacy Duck/Pause Hacks
> ⓘ This option is only applicable if your Media Behaviour is set to Lower Audio.

This option forces SpeakThat to use its original audio ducking methods from before version 1.6.0. This version replaced SpeakThat’s ducking logic with a more universally accepted system across Android devices, with the drawback of it not working as well for some music players. This switch re-enables SpeakThat’s original ducking method. On some devices, this will work better than the official method. On other devices, it won’t work at all. Unfortunately, Android’s audio stack is full of complexities out of my control, so features like this will entirely depend on what device and apps you use.

### Fallback strategy
Determines the alternative action if SpeakThat’s audio focus request is ignored.

* **Manual volume control**
  * Take manual control of the volume for the selection. SpeakThat will lower the Media audio channel and restore it once the speech concludes. The Ducking volume slider found directly above determines the volume your media will be lowered to.
* **Pause media instead**
  * If the audio focus request is denied, SpeakThat will attempt to pause the media via the media controls. If this fails, SpeakThat will attempt a “soft pause” (muting the audio channel while speech plays).

> ⓘ If all fallback strategies fail, the notification will be read while the media is still playing.

> ⓘ If the Disabled Media Behaviour Fallback switch is enabled in SpeakThat’s Development Settings, all fallback methods will be skipped.

> ⓘ If Enable Legacy Duck/Pause Hacks switch is enabled in SpeakThat’s Development Settings, SpeakThat will skip all fallback methods and use its older duck/pause system from before v1.6.0. The newer system is more widely compatible across devices, but it is also less aggressive. If you prefer stronger ducking/pausing, you may get better results by also setting your Audio Stream Type (in Voice Settings) to Notification. This improves the chances of successful ducking/pausing, but may reduce reliability on some devices.

---

## Smart Media Notification Filter
Some apps, such as YouTube, act as media player as well as social networks. This makes them tricky to filter. If they weren’t filtered, every time they update their playback notification to let you know how long is left in the current video, SpeakThat would read it. If they are set to never be read, then all social elements will be skipped too. (Such as when someone responds to your comment)
Smart Media Notification Filter attempts to block media notifications from being read, while still reading social and update notifications.

### Enable smart media notification filtering
Activates the feature and reveals the Filtered Media Apps list.

> ⓘ The following options are only available if Enable smart media notification filtering is enabled.

### Filtered media apps
A customisable list of apps that post both media and social notifications. Apps on this list will be processed by the filter. To add an app to the list, type the name of an app in the Search apps to add to media filter textbox. Then press the Add button.

### Delete
To remove an app from the list, press the bin icon on its far right.

### Advanced Options
Displays additional options to help media filtering work more reliably.

> ⓘ The following options are only available if Enable smart media notification filtering is enabled.

### Exception apps
Add apps you never want filtered, even if they look like media notifications. Add an app the the exceptions list by typing its name in the textbox, and pressing the Add button.

### Important keywords
Add words like “reply” or “comment” if you always want notifications containing those words to be read, even when they come from a media app.
Add an app the the keywords list by typing its name in the textbox, and pressing the Add button.

> ⓘ If you’re unsure, leave Important keywords empty and only add Exception apps for apps you trust to send important non-media updates. 

---

## Duplication Workarounds
Prevents SpeakThat from reading notifications it has already read within the last 30 seconds. Useful for apps that post the same notification multiple times.

### Enable notification deduplication
Activates the check for incoming notifications. Most users don’t need this option, but it acts as a hotfix if you do.

### Include notification timestamps
Also compare the timestamps when determining if a notification is a duplicate. an identical notification coming in a few seconds later will not be filtered out if this switch is on.

### Enable dismissal memory
Occasionally, dismissing a notification can cause it to be read out. This is due to an Android bug where the notification momentarily re-appears as the system flags it as dismissed. This switch activates the memory. Enable this if you find notifications are being read back to you immediately after you dismiss them.

### Memory duration
Determines how long SpeakThat will remember dismissed notifications to prevent unwanted readout. This option exists as different manufacturers and Android vendors cause large differences between devices. So you may need to tweak this before it’s perfect for your device.

* **5 minutes**
  * Remember dismissed notifications for 5 minutes.
* **15 minutes**
  * Remember dismissed notifications for 15 minutes.
* **30 minutes**
  * Remember dismissed notifications for 30 minutes.
* **1 hour**
  * Remember dismissed notifications for 60 minutes.