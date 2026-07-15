# What is SpeakThat!?
SpeakThat (styled as “_**SpeakThat!**_”) is an open-source Android application that reads incoming notifications out loud using Android’s text-to-speech (TTS) engine. It was designed to continue the legacy of older notification reading applications, mainly Touchless Notifications developed by [DYNA Logix](https://dynalogix.eu/) in the mid-2010s.

SpeakThat differs from other notification readers in its customization and user interface. Some notifications contain information that you would rather not be made public. SpeakThat allows you to control exactly what gets read out, and when. You can decide what apps get their notifications read out, set up words that prevent readouts, enable private mode for certain notifications, add cooldown periods to prevent spam, and just about anything else you could want.

While plenty of notification readers feature adverts or in-app purchases, SpeakThat offers all of its features for free. No ads, no paying for extra readouts, and absolutely no subscriptions. SpeakThat is open-source under the GPL-3.0 license, giving you permission to use it, modify it, and share it provided any derivatives are under the same license and its original copyright holder, Mitchell “mitchib1440” Bell, is attributed.

# Functionality
The core functionality of a notification reader is to announce incoming notifications. SpeakThat uses a synthesised voice built into Android to convert text into human speech. This happens in real-time, and the speech starts as soon as the notification has been processed.

Some notifications are meant to be private, however. This is where typical notification readers fall short. They read everything given to them. SpeakThat is different. Each notification goes through over a dozen checks including app filtering, word filtering, cooldown prevention, media detection, smart rules evaluation, and privacy controls. Only notifications that pass all relevant checks are sent to the speech engine.

# Editions
SpeakThat has three different editions for each of its releases. These editions are designed to comply with the requirements enforced by various distribution channels.

### GitHub
* As SpeakThat’s source code is available on GitHub, its releases are published there as well. As directly installed apps do not receive automatic updates, the GitHub edition of the app includes a self-updating system. The self-updater’s settings can be changed in the General Settings screen. These are not present in any other edition of SpeakThat.

### Store
* The Store edition of SpeakThat is functionally identical to the GitHub edition, but with all self-updater functionality removed. This is in compliance with FOSS stores such as F-Droid, Neo Store, and Droid-ify that do not allow self-updating apps. These stores will handle updates by themselves, so the built-in updater is not needed.

### Play
* The Play edition of SpeakThat is, except for the accessibility service features, functionally identical to the Store edition, the key difference being the method of donating to the project. Donations are entirely optional and SpeakThat will never lock functionality behind a paywall. While the GitHub and Store editions contain external donation links, the Play edition uses Google Play Billing services to remain in compliance with Google’s developer policy which prohibits external payments.
* As of v1.8.5, features requiring the accessibility permission are no longer available on the Google Play edition of SpeakThat. This is due to a policy conflict with Google, who requested that I ruin SpeakThat's home screen with a large disclaimer about how the service is used. I did my best to explain my side of things but they didn't want to hear it and stopped responding to my emails. So this feature is now only available for the FOSS versions.
* As donations-per-user can be counted this way, Play users may unlock additional colours for SpeakThat's main logo on its home screen. This is purely cosmetic and is normally unlocked based on the number of notifications SpeakThat has read, but this can be accelerated by donations on the Google Play edition as a way to support the app's development more conveniently.

# Acknowledgements

As I mentioned in the overview, SpeakThat was mostly inspired by Touchless Notifications by [DYNA Logix](https://dynalogix.eu/). Without his original app, I may have never fallen in love with notification readers and SpeakThat would simply not exist. Thank you ever so much for creating something truly ahead of its time. And I’m sorry it received such unfair punishment from Google!

SpeakThat uses many icons from the [Material Icons](https://fonts.google.com/icons) library. These are available under the Apache 2.0 license, and make SpeakThat look much more professional than it has any right to be! So a huge thank you to the Material design teams. Some of SpeakThat's branding also features Bugdroid (also known as "The Bot"). The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 3.0 Attribution License. He's a cutie so I had to include him.

I should also thank the people making improvements in AI-assisted programming. SpeakThat simply couldn’t exist in its current form without this technology. I’ve personally been using [Cursor](https://cursor.com/) for my use. It's far from flawless and we've nearly fallen out several times, but they have improved their software massively since I started using it.

Thanks also to the [Android](https://www.android.com/) development teams for making an operating system capable of working for everyone. Your work is greatly underappreciated!

Special thanks to my Mum, who supported the project from the very beginning and was willing to help me test it by trialling it on her phone! Thanks, Rusty!

I’d also like to thank my work colleagues, especially Connagh, who convinced me to try AI-assisted programming as I was very hesitant at first!

As this is the first time I had ever attempted anything like this, I ended up checking some of my basic notification reading and audio processing code to that of [Voice Notify](https://voicenotify.app/), created by [Pilot51](https://pilot51.com/wiki/Main_Page). I didn’t take any code directly, but since a lot of users were telling me certain things were working with Voice Notify but not with SpeakThat, its publicly-accessible code was incredibly helpful in making sure I wasn’t taking the wrong path. So massive thanks to Pilot51.

On the subject of open source, I can't _not_ mention [Izzy](https://www.izzysoft.de/) from the [IzzyOnDroid repository](https://android.izzysoft.de/intro.php), who quite frankly deserves a gold medal and lifetime-supply of free drinks for his patience with me. Not only has he provided [thousands more users access to SpeakThat](https://dlstats.izzyondroid.org/#app-trends?app=com.micoyc.speakthat&from=2025-07-01&to=2026-03-05&clients=_total&top=50&type=F-Droid+Classic&agg=monthly), he makes sure everything is done as ethically and respectfully as possible, **and** he constantly helps clueless fools like me getting started with F/LOSS. I have no idea how you do it, but more power to you, good sir!

Thanks to [HowToMen](https://www.youtube.com/@howtomen) for [featuring SpeakThat](https://youtu.be/iwvHk4SUrMQ?si=DVL6sAUJEvglgTdu&t=222) on his YouTube channel!

And of course, thank you to all of the contributors, of which there are far too many to list at this point. But whether you contributed translations, code, donations, or even just constructive criticism, thank you so much. You shaped SpeakThat into something that truly helps people.

# Legalities
**_SpeakThat!_** is free and open-source software, released under the GNU GPL v3.0, a copyleft license that ensures modified and redistributed versions remain free and properly attributed.

This license allows you to download, modify, and redistribute SpeakThat, provided that any redistributed or modified versions remain under the same license and retain the original copyright notices.

* SpeakThat! Copyright © Mitchell Bell
* SPEAKTHAT is a registered trademark of Mitchell Bell