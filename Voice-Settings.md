## Voice Characteristics
Change SpeakThat’s voice to better suit your personal preferences.

### Speech rate
Adjusts the speed of the speech.

The default is 1.0. You can select a value between 0.1 and 3.0. The higher the number, the faster the speech will be.

### Voice pitch
Adjusts the pitch of the speech.

The default is 1.0. You can select a value between 0.1 and 2.0. The higher the number, the higher the speech will be.

### TTS volume
Adjusts how loud the text-to-speech will be when spoken. This is a separate control from your phone’s volume buttons and will only affect SpeakThat.

The default is 100%. You can select a value between 0% and 150%. The higher the number, the louder the speech will be.

> ⓘ Volume boosting (any value above 100%) is only supported on some devices and may cause distortion.

## Language & Voice
Select the language, accent, and voice that will be used by SpeakThat to read notifications.

### Language preset
Sets SpeakThat’s interface and text-to-speech language at the same time. This list consists of SpeakThat’s main supported languages. If a language isn’t listed, it hasn’t been translated.

### Auto-Language
If Android thinks a notification is in a different language, allow it to override your language selection. This only works if you're running Android 10 or higher.
Please note that this detection is done by Android itself, not SpeakThat. Detection between languages that use the same alphabet may be inaccurate.

> ⓘ You can submit translations via SpeakThat’s Weblate page. A button is listed under the Language Preset option, which takes you to SpeakThat’s official website. There you will find all of the information you need to submit translations.

### Show advanced voice options
As SpeakThat allows maximum customisation, its voice settings can be fine-tuned.
The Language Preset option changes two main things.

* TTS language
* Specific voice

Enabling the Show advanced voice options switch disables the Language Preset and reveals these two options that can be changed individually.

> ⓘ The following options will ONLY appear if Show advanced voice options is enabled.

### TTS engine
Sets the engine SpeakThat uses to read your notifications.

> ⓘ If you are not sure what to select, leave it as System Default.

SpeakThat does not create its own voice. Instead it relies on your device’s text-to-speech (TTS) engine to generate human speech.

SpeakThat was designed for Google’s own text-to-speech engine called “Speech Recognition & Synthesis”, which can be downloaded and/or updated from the Google Play Store. Though most Android devices will have this installed already.

Also worth noting is that some device manufacturers (such as Samsung, Honor, Amazon) substitute Google’s engine with their own. These may have more or fewer options.
Privacy-focused Android versions (Such as /e/OS, GrapheneOS, LineageOS) use open-source alternatives. You should always select the most modern engine you can to minimise issues.

> ⚠ If SpeakThat doesn’t seem to speak, it may be that you don’t have a text-to-speech engine installed on your device. 

> ⚠ While I try to support as many text-to-speech engines as possible, legacy engines like IvonaTTS are simply too old to keep maintaining compatibility with. You are more than welcome to try them, but I cannot guarantee they will work.

### UI language
Change the language SpeakThat uses for its user interface. This is the text you read when you have SpeakThat's app open.

> ⓘ As mentioned, SpeakThat only supports a handful of languages. It's a solo project and relies on the contributions from kind volunteers to localise it to other regions. Please be patient if your language isn't listed.

### TTS language
This is the text given to the text-to-speech engine along with your notification content to give context and form complete sentences. (Such as “… notified you: ...” or “You received a private notification from … ”)

> ⓘ The structure SpeakThat uses to read notifications can be completely customised using the Speech Format option in the Behaviour Settings.

### Specific voice
This option lets you choose the exact voice your text-to-speech engine will use. This will include its language, accent, and quality level.

The voices shown here come directly from your TTS engine, not from SpeakThat. Third-party engines may show very few options, or none at all.

Android’s default TTS engine usually offers a huge number of voices They are divided by language, accent, and quality.

Most languages include multiple variations, such as English (United States), English (United Kingdom), and sometimes additional regional accents. Many voices also come in different quality levels:

* **High Quality**
  * Best sounding, recommended when possible
* **Standard**
  * Smaller download size, slightly lower clarity
* **Network / Online**
  * Streams from the internet, saves storage, but may reduce quality and requires data

If storage space is limited, lower-quality voices are fine. Just expect a small drop in clarity.

---

## Preview & Actions
This section contains two extra items useful if you’re experimenting with the voice settings.

### Test Voice Settings
Pressing this button will play a short sentence or two of audio using the settings you have currently selected so that you can preview how the voice will sound. You can also test your voice settings on the main screen of the app by tapping SpeakThat’s logo, though this will only work in English.

### Reset to Defaults
This button resets all options on the screen to their default settings. If you find SpeakThat is acting in a way you didn’t expect after changing some options, this button should fix it.