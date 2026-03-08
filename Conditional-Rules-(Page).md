# Conditional Rules
Decide if SpeakThat should automatically enable or disable itself based on your device’s state. 

## Rules
Decides how SpeakThat is automatically enabled or disabled.

### Off
SpeakThat will not follow any automation and will remain permanently active unless you disable it manually. 

**Use this if:**
* You always want notifications read
* You prefer full manual control
* You do not want any automation complexity

### Conditional Rules
Use SpeakThat’s built-in rules system for simple, common scenarios.

> ⓘ Conditional Rules are evaluated each time a notification is received. If a rule prevents reading, SpeakThat skips that notification but remains enabled.

**Examples:**
* Only read notifications when a Bluetooth headset is connected
* Disable reading during specific times
* Avoid reading while connected to certain devices
* Read notifications from a specific app using a custom format

> ➜ See “[[Conditional Rules Guide|Conditional-Rules-Guide]]” for full setup instructions.

### External Automation
Use third-party automation apps such as MacroDroid or Tasker to control SpeakThat.
External Automation allows full control using broadcast intents and is suitable for advanced users who desire complex, yet highly reliable automation.

> ⓘ External Automation requires a third-party app such as MacroDroid or Tasker. These apps are not free and are proprietary.

> ➜ See “[[External Automation Guide|External-Automation-Guide]]” for full setup instructions.