# Main Screen
SpeakThat’s main screen displays some basic information about the app’s status, the master switch for permanently disabling SpeakThat until you re-enable it, as well as some basic in-app navigation.

## Master Switch
The master switch is a global control for SpeakThat’s notification reading, and is the first thing checked when an incoming notification is received. With the switch disabled, SpeakThat will remain silent and will not read notifications under any circumstances. This works well when you need SpeakThat to remain silent for a short period of time and you intend to turn it back on later.

> ⚠ If you will not be using SpeakThat for a long time, you should remove its Notification Access permission using the Permission Settings button on the main screen. This fully disables SpeakThat’s access to notifications and ensures it remains completely inactive until you re-enable it.

## Notification Permissions
SpeakThat will display the status of its notification access. If it does not have access to your notifications, SpeakThat will not function, even if its master switch is enabled.

## SpeakThat! Latest
Information about the version of SpeakThat you are using will be displayed in a scrolling section. This will include the changelog, as well as any relevant information about the SpeakThat project. The section will reveal the entire update in a dialog box when long-pressed.

## Permission Settings
Opens Android’s permission settings where you can grant or revoke SpeakThat’s permission to access your notifications.

## SpeakThat! Settings
Open SpeakThat’s settings categories screen. Once open, you can find all of SpeakThat’s configuration options including its voice settings, behaviour settings, filter settings, and conditional rules.

> ➜ See “Configuration” for a breakdown of every category and option SpeakThat offers.

## Notifications Read
The bottom of the main screen displays a total count of notifications SpeakThat has read. For more statistics, see the About screen.

---

## App Bar Icons

### SelfTest (First icon on the top right)
The stethoscope icon in the top right corner of the main screen launches SpeakThat’s SelfTest feature. SpeakThat will send a notification, then detect if it received it. The result from this test is very useful for troubleshooting SpeakThat’s common faults.
> ➜ See [[SelfTest]] for a full breakdown of error codes.

### About (Second icon on the top right)
The circled “i” in the top right corner of the main screen opens SpeakThat’s About screen. This screen tells you information about the app, its developer, and a list of statistics related to your own usage.
> ➜ See the [[About]] for more details.


## Notification History
Located at the bottom of the main screen, the Notification History card records your 15 most recent notifications. This allows you to easily review what SpeakThat has processed and quickly create filters for annoying or repetitive notifications after they happen.

### Recent Notifications List
This list displays up to 15 of your most recent notifications, showing the app icon, app name, arrival time, title, and body text so you know exactly what SpeakThat read.
Tapping on one of these notifications brings up the Filter Similar menu, which allows you to create a new filter based on the notification.

Each notification can also be long-tapped to show two options.
- Replay Original
  - Send the original notification's title and body to your text-to-speech engine to hear how the raw notification data would sound.
- Test Current Filters
  - Read the notification and apply your current filtering logic, such as Word Filters and Word Swaps, to confirm it reads with correct pronunciation.
> ⓘ "Test Current Filters" will be hidden if your speech template uses tags that rely on live notification data (like {bigtext}, {summary}, {time}, etc.). This data is not stored as part of Notification History, and the option to preview the text with your current filters is hidden to prevent inaccurate readouts.

### Filter Similar
Tapping on any notification in the history list (or tapping its filter icon) will open the **Filter Similar** menu. This is a powerful, time-saving tool that lets you generate filters on the fly without having to type them out manually in the Filter Settings.

**Original**
The original notification's title and contents will be displayed at the top of the menu. This text can be selected using Android's native text-selection UI. Once a selection has been made, three options will appear.

- Copy
  - Copy the selection to your clipboard.
- Create filter
  - Open the Filter Settings screen and pre-populate the Word Filter with your selection.
- Create swap
  - Open the Filter Settings screen and pre-populate the Word Swap's first text box with your selection.


Select how notifications like the one you tapped should be filtered in the future:

* **Smart filter**
  * SpeakThat will intelligently replace changing variables (like numbers, percentages, times, and dates) with placeholders such as `[NUMBER]` or `[TIME]`. This is perfect for notifications that constantly update, like download progress bars or media times.
* **Exact match**
  * Creates a filter that matches the notification's text exactly, word-for-word.
* **Everything from [app]**
  * Instantly blocks the app from ever being read out again.

#### Filter Preview & Private Mode
If you choose *Smart filter* or *Exact match*, SpeakThat will display a **Filter preview** text box so you can see the exact text being added to your filter list. 

You also have the option to check the **Private mode** box before saving. This ensures future notifications matching this filter will still announce the app's name, but will hide the actual contents. 

Once you are happy with the setup, tap **Create Filter** to instantly apply it to your app.

### All-Time Statistics
At the very bottom of the Notification History card, you will find your lifetime statistics. This displays the total number of notifications SpeakThat has ever received, how many it actually read out loud, and what percentage of your total notifications that represents.