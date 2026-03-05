## What is SpeakThat!?
SpeakThat (styled as “_**SpeakThat!**_”) is an open-source Android application that reads incoming notifications out loud using Android’s text-to-speech (TTS) engine. It was designed to continue the legacy of older notification reading applications, mainly Touchless Notifications developed by [DYNA Logix](https://dynalogix.eu/) in the mid-2010s.

SpeakThat differs from other notification readers in its customization and user interface. Some notifications contain information that you would rather not be made public. SpeakThat allows you to control exactly what gets read out, and when. You can decide what apps get their notifications read out, set up words that prevent readouts, enable private mode for certain notifications, add cooldown periods to prevent spam, and just about anything else you could want.

While plenty of notification readers feature adverts or in-app purchases, SpeakThat offers all of its features for free. No ads, no paying for extra readouts, and absolutely no subscriptions. SpeakThat is open-source under the GPL-3.0 license, giving you permission to use it, modify it, and share it provided any derivatives are under the same license and its original copyright holder, Mitchell “mitchib1440” Bell, is attributed.

## Backstory
### Me
Hi! I’m Mitchell (but my friends call me Mitchi), I'm 25, and live in the West Midlands, United Kingdom. I've been on the internet for a while making videos and music, primarily on YouTube. [[Gaming](https://www.youtube.com/user/SurviveAlive333)] [[Music](https://www.youtube.com/c/oceanstream72oceanvideos)] [[Podcasts](https://www.youtube.com/@magnacast8689)] [[Misc](https://www.youtube.com/channel/UCUESoSGLtaCQ13YY4mWdMbA)] [[Vlogs](https://www.youtube.com/channel/UCS8FgBMeas0TLid5pjm8RCA)] I'm a UI designer by day, and I build robots to entertain the local kids by nightfall.

I started creating SpeakThat in early July, 2025 after a colleague was showing me the latest developments in AI-accelerated programming. I was very reluctant, but decided it was time to give it a shot with a project I had wanted to do for many years.

### Early Beginnings
You see, I have been using notification readers for almost as long as I have used smartphones. On my first proper smartphone, I had been using [Utter!](https://www.youtube.com/watch?v=A_irIFVI1x0), created by Ben Randall. It wasn’t a notification reader but rather a voice assistant (think Google Assistant or Siri… but more advanced by over 10 years) One of its many features was that it could read notifications out loud using the text-to-speech service it already relied on. While it didn't offer as many options as modern readers do, it showed me how great it was to have a phone read notifications. My eyes felt more free, not being forced to look at what was a very small screen to see very small announcements.

Utter! soon got replaced by [Saiy](https://apkpure.com/saiy-voice-command-assistant/ai.saiy.android/download), which was a ground-up re-write and open-source to boot! The issue with both of these, however, was that they were fundamentally NOT notification readers. It was just a neat feature they had. And as it wasn't the primary focus of the app, they didn't get many new features. And out of curiosity I decided to see what was available if I searched for dedicated notification reader apps.

### The Holy Grail
That's when I came across Touchless Notifications, created by [DYNA Logix](https://dynalogix.eu/). This was everything I had wanted and more. It had genuinely useful features, such as shake-to-stop, word filters, pronunciation correction, and a comprehensive triggers system similar to what is possible with MacroDroid or Tasker. I used Touchless Notifications, specifically the Pro version, very happily for many years.

I noticed, however, that some time in 2019 it appeared to have been removed from the Play Store. I asked the creator what had happened and he explained to me that the app had been unfairly removed by Google for having more than one app shortcut - one for the app settings UI, and another to launch its “Summary” feature. And despite this being a rule that didn't seem to be enforced for anyone else, and potentially didn't even exist, DYNA Logix decided to not fight it as he had other apps on the Play Store and didn't want to risk angering Google. He recommended that I download an APK extractor and save the package file for Touchless Notifications Pro so I could continue to use it on my future devices. And that's what I did for the next 6 years.

### The Problem
Fast forward to 2025 and it's quite clear that Touchless Notifications was designed for an older version of Android. Unlike Utter!, it still works okay. But I had a feeling that may not be for long. And modern Android had introduced some annoying bugs that definitely weren't going to be fixed half a decade after the final update was released. The writing was most certainly on the wall.

I had a look at what was available on the market and wasn’t really all that satisfied. Touchless Notifications had spoiled me with its vast feature set. Some of the other apps on the market were very close to what I wanted, but none had the full suite of features I wanted. And many of the apps were either poorly designed, had intrusive ads, or had awkward paid elements.

### The Solution
Knowing the impending doom, I decided to make my own. I had this idea for a while, however coding is not an easy thing to get into, and this would be no easy feat. But with the help of AI-assisted coding (and a brief attempt at creating basic Android apps back in 2018), it becomes a very feasible dream. And so after a few failed versions, I'm pleased to introduce SpeakThat! The most comprehensive notification reader making use of my now 12+ years of user testing similar apps.


## Editions
SpeakThat has three different editions for each of its releases. These editions are designed to comply with the requirements enforced by various distribution channels.

### GitHub
* As SpeakThat’s source code is available on GitHub, its releases are published there as well. As directly installed apps do not receive automatic updates, the GitHub edition of the app includes a self-updating system. The self-updater’s settings can be changed in the General Settings screen. These are not present in any other edition of SpeakThat.

### Store
* The Store edition of SpeakThat is functionally identical to the GitHub edition, but with all self-updater functionality removed. This is in compliance with FOSS stores such as F-Droid, Neo Store, and Droid-ify that do not allow self-updating apps. These stores will handle updates by themselves, so the built-in updater is not needed.

### Play
* The Play edition of SpeakThat is functionally identical to the Store edition, the key difference being the method of donating to the project. Donations are entirely optional and SpeakThat will never lock functionality behind a paywall. While the GitHub and Store editions contain external donation links, the Play edition uses Google Play Billing services to remain in compliance with Google’s developer policy which prohibits external payments.
* As donations-per-user can be counted this way, Play users are also able to change the colour of the SpeakThat logo on its main screen. This is purely cosmetic and makes no difference to the app’s notification-reading behaviour.


## Functionality
The core functionality of a notification reader is to announce incoming notifications. SpeakThat uses a synthesised voice built into Android to convert text into human speech. This happens in real-time, and the speech starts as soon as the notification has been processed.

Some notifications are meant to be private, however. This is where typical notification readers fall short. They read everything given to them. SpeakThat is different. Each notification goes through over a dozen checks including app filtering, word filtering, cooldown prevention, media detection, smart rules evaluation, and privacy controls. Only notifications that pass all relevant checks are sent to the speech engine.

## Acknowledgements

As I mentioned in the overview, SpeakThat was mostly inspired by Touchless Notifications by [DYNA Logix](https://dynalogix.eu/). Without his original app, I may have never fallen in love with notification readers and SpeakThat would simply not exist. Thank you ever so much for creating something truly ahead of its time. And I’m sorry it received such unfair punishment from Google!

SpeakThat uses many icons from the [Material Icons](https://fonts.google.com/icons) library. These are available under the Apache 2.0 license, and make SpeakThat look much more professional than it has any right to be! So a huge thank you to the Material design teams.

I should also thank the people making improvements in AI-assisted programming. SpeakThat simply couldn’t exist in its current form without this technology. I’ve personally been using [Cursor](https://cursor.com/) for my use. It's far from flawless and we've nearly fallen out several times, but they have improved their software massively since I started using it.

Thanks also to the [Android](https://www.android.com/) development teams for making an operating system capable of working for everyone. Your work is greatly underappreciated!

Special thanks to my Mum, who supported the project from the very beginning and was willing to help me test it by trialling it on her phone! Thanks, Rusty!

I’d also like to thank my work colleagues, especially Connagh, who convinced me to try AI-assisted programming as I was very hesitant at first!

As this is the first time I had ever attempted anything like this, I ended up checking some of my basic notification reading and audio processing code to that of [Voice Notify](https://voicenotify.app/), created by [Pilot51](https://pilot51.com/wiki/Main_Page). I didn’t take any code directly, but since a lot of users were telling me certain things were working with Voice Notify but not with SpeakThat, its publicly-accessible code was incredibly helpful in making sure I wasn’t taking the wrong path. So massive thanks to Pilot51.

On the subject of open source, I can't _not_ mention [Izzy](https://www.izzysoft.de/) from the [IzzyOnDroid repository](https://android.izzysoft.de/intro.php), who quite frankly deserves a gold medal and lifetime-supply of free drinks for his patience with me. Not only has he provided [thousands more users access to SpeakThat](https://dlstats.izzyondroid.org/#app-trends?app=com.micoyc.speakthat&from=2025-07-01&to=2026-03-05&clients=_total&top=50&type=F-Droid+Classic&agg=monthly), he makes sure everything is done as ethically and respectfully as possible, **and** he constantly helps clueless fools like me getting started with F/LOSS. I have no idea how you do it, but more power to you, good sir!

Thanks to [HowToMen](https://www.youtube.com/@howtomen) for [featuring SpeakThat](https://youtu.be/iwvHk4SUrMQ?si=DVL6sAUJEvglgTdu&t=222) on his YouTube channel!

And of course, thank you to all of the contributors, of which there are far too many to list at this point. But whether you contributed translations, code, donations, or even just constructive criticism, thank you so much. You shaped SpeakThat into something that truly helps people.

## Legalities
**_SpeakThat!_** is free and open-source software, released under the GNU GPL v3.0, a copyleft license that ensures modified and redistributed versions remain free and properly attributed.

This license allows you to download, modify, and redistribute SpeakThat, provided that any redistributed or modified versions remain under the same license and retain the original copyright notices.

* SpeakThat! Copyright © Mitchell Bell
* SPEAKTHAT is a registered trademark of Mitchell Bell