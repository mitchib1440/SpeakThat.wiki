# Filter Settings
Fine control over exactly what gets read out. Prevent notifications from being read if they’re from specific apps, contain specific words, or correct pronunciation. 

## App List Filtering
Decide what apps will have their notifications read. Selecting either Whitelist or Blacklist will cause a section titled App List to be displayed underneath these options.

* **No app filtering**
  * Read all notifications and do not filter specific apps.
* **Whitelist**
  * Creates an App List and ONLY read notifications from the list of apps added to the list. Do not read notifications from any other apps. Use this option if you would like SpeakThat to read notifications from a few apps (such as weather, messages or your news app) on your phone but nothing else.
* **Blacklist**
  * Creates an App List and reads notifications from every app, EXCEPT the ones on the App List. Use this option if you have apps that notify you with sensitive or confidential information (such as banking, medical, or NSFW apps) but you would like everything else to be read.

> ⓘ The following section will only appear if either Whitelist or Blacklist is selected. The App List’s functionality depends entirely on which mode you have selected.

### App List
Specify the apps used for the Whitelist or Blacklist.
Type the name of an app into the search box titled Search apps or enter package name and select the app from the list of results. You can also enter an app’s package name manually if you know it.
Press Add when you’re done and the app will be added to the list.

> ⓘ The app list can be hidden by pressing the white triangle above the Add button.

### Private Mode
Once an app is added to the list, a checkbox labelled Private will be displayed on its right. Ticking this checkbox puts that app in Private Mode. If a Private app sends a notification, SpeakThat will read the app name, but not its contents.
For example, *You received a private notification from {app}.*

> ⓘ Any notification NOT in private mode will be skipped entirely.

### Delete
To remove an app from the App List, press the bin icon on its far right.

---

## Word Blacklist
Stop notifications containing specific words or phrases from being read out. This is useful for sensitive content, annoying but consistent spam notifications, or keeping certain subjects from being spoken. You can also set certain words or phrases as Private.

### Blacklisted Words
To blacklist a word or phrase, type it into the text box titled Word to blacklist. You can type a single word, or an entire phrase. Then press the Add button and it will be displayed in the list.

> ⓘ Entries will be matched case-insensitive.

> ⓘ The Blacklisted Words filter isn’t limited to just words. You can also add entire phrases or sentences.

> ⓘ The Blacklisted Words list can be hidden by pressing the white triangle above the Add button.

### Private Mode
Once a word is added to the list, a checkbox labelled Private will be displayed on its right. Ticking this checkbox puts that word in Private Mode. If a notification contains that word, SpeakThat will read the app name, but not its contents.
For example, *You received a private notification from {app}.*

> ⓘ Any notification NOT in private mode will be skipped entirely.

### Delete
To remove a word from the Word Blacklist, press the bin icon on its far right.

---

## Word Swap
Replace words with alternatives for the text-to-speech engine to read. This is useful for censoring language you would rather not be read out loud, correcting pronunciation for words the text-to-speech engine commonly gets wrong, or playfully changing what your friends appear to say.

### Word Swaps
To swap a word or phrase with an alternative, enter the word you would like replace in the box labelled Word to swap. Enter the replacement in the box labelled Swap with.

> ⓘ If you leave the Swap with box empty, the word will be removed and nothing will be left in its place.

> ⓘ Word Swaps are matched case-sensitive. If you would like to negate this, enter your word in all-lowercase. 

> ⓘ The Word Swaps list can be hidden by pressing the white triangle above the Add button.

### Edit
You can edit Word Swaps by tapping their text in the list. This brings up a dialog box allowing you to modify the entry.

### Delete
To remove a Word Swap, press the bin icon on its far right.

---

## Tidy Speech
Filter spoken notifications to remove some common annoyances such as emojis and various unicode symbols.

### Remove emojis
When enabled, emojis will not be spoken.

---

## URL Handling
Modify the way URL and other web links are read. This avoids tag spam as many websites flood their web addresses with tracking codes and tags that track your visits or how you found the webpage.

* **Read full link**
  * Do not process web links. Read them out fully no matter how long they are.
  * For example, `https://www.youtube.com/watch?v=iwvHk4SUrMQ&t=222s`
* **Read domain only**
  * Read the website name and top-level domain, but nothing else.
  * For example, `youtube.com`
* **Don’t read**
  * Skip web addresses entirely and optionally replace them with something else.

> ⓘ The following option is only available if URL Handling is set to Don’t read.

### Custom replacement text
Optionally replace web addresses with a consistent substitute. (Such as “web link”)
This text box can be left blank to remove web addresses and replace them with nothing.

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

## Persistent/Silent Notification Filtering
Prevent certain types of notifications from being read. This feature uses the different types of notifications assigned by Android.

### Enable persistent/silent notification filtering
Activates the feature and reveals five notification types that can be individually filtered. 

> ⓘ The following options are only available if Enable persistent/silent notification filtering is enabled.

### Filter persistent notifications
Prevent persistent (sometimes called permanent) notifications from being read. These are the notifications that typically appear to indicate a service is active. Sometimes they cannot be dismissed.

### Filter silent notifications
Prevent silent notifications from being read. These are the notifications that appear without showing any popups or making any sound. They appear in the Silent section of your notification shade.

### Filter foreground service notifications
Prevent foreground service notifications from being read. These are the notifications that inform you that a foreground service, such as a VPN or anti-malware service, is active and cannot run without a visible notification. 

### Filter low priority notifications
Prevent low priority notifications from being read. This is a priority level given to notifications that do not request your immediate attention.

### Filter system notifications
Prevent system notifications from being read. These are notifications from your Android device or its vendor and typically come from system apps.