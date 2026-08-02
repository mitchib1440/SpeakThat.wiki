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

#### Keep emojis if text contains (comma separated)
Enter a keyword that will override emoji removal. For example, entering the word "reacted" will ensure notifications such as "reacted 👍🏻 to your message" will keep their emojis. Multiple keywords can be set and separated by a single comma. Leave blank to make no exceptions.

#### Filter empty text
Don't speak emojis if the notification contains is empty after emoji removal

### Force lowercase
Turns uppercase characters into lowercase ones for readouts. This happens right before the text is sent to your text-to-speech engine.

### Separate Digits
Consecutive numerical characters will be spaced out to prevent reading them as a whole number. For example, if a notification contains `12345`, your text-to-speech engine might try to pronounce it as `twelve-thousand-three-hundred-and-forty-five`. Enabling this will force it to pronounce each digit as a separate word. This is useful for phone numbers or non-sensitive codes.

#### Minimum digits
Defines the lowest number of consecutive digits that can activate the Separate Digits feature. This is set to `5` by default, meaning a number consisting of five or more digits will be separated, but four or below will be left untouched. 

#### Separator
Sets the character that will be inserted between digits when this feature is used. This is set to `Space` by default, but you can also use a comma (`,`) or a period (`.`) if that works better for your language. Note that both the comma and the period will also have a space placed after them before the following digit to prevent creating accidental decimal numbers.

- Space
  - Adds a space between digits. For example, `12345` ⟶ `1 2 3 4 5`
- Comma
  - Adds a comma followed by a space between digits. For example, `12345` ⟶ `1, 2, 3, 4, 5`
- Period
  - Adds a full-stop followed by a space between digits. For example, `12345` ⟶ `1. 2. 3. 4. 5`

> ⚠ Some text-to-speech engines attempt to make sense of this and stitch the numbers back together. This is especially prominent in AI-based engines or poorly trained voice models. It's not uncommon for these models to introduce strange sounds into the speech, which SpeakThat has no control over.

---

## URL Handling
Modifies the way URL and other web links are read. This avoids tag spam as many websites flood their web addresses with tracking codes and tags that track your visits or how you found the webpage.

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