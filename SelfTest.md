# SelfTest Diagnostics
The SelfTest is a built-in diagnostic tool designed to pinpoint exactly why SpeakThat might not be reading your notifications. You can launch it by tapping the stethoscope icon in the top right corner of the main screen.

## Steps
There are 9 total steps SpeakThat will run through during the SelfTest.

1. **NotificationListener Permission**
   * SpeakThat will check that it has permission to access your notifications.
2. **POST_NOTIFICATIONS Permission**
   * SpeakThat will check that it has permission to create its own notifications. If it doesn’t, you will be prompted to grant it.
3. **Master Switch**
   * SpeakThat will check that its master switch is not disabled. 
4. **TTS Initialization**
   * SpeakThat will check that your text-to-speech engine has been initialized and is ready to receive text. If the TTS failed to initialize, the test will result in a fail with error 0415 (TTS Failed).
5. **Volume Check**
   * SpeakThat will check that your volume is not muted. This prevents cases where SpeakThat correctly reads a notification, but you can’t hear it because your volume was all the way down.
6. **Audio Mode**
   * SpeakThat will check that your device is not in its Silent audio mode. This again is to prevent cases where your phone is muted, preventing you from hearing its readout.
7. **Rules System**
   * SpeakThat will check your active rules to see if any will currently prevent SpeakThat from reading notifications.
8. **Post Test Notification**
   * SpeakThat will send you a notification. If all other checks passed, the notification should be read by SpeakThat.
9. **Monitor for Response**
   * SpeakThat will monitor its debug logs to detect that it received its own notification, was able to start reading successfully, and finished reading successfully. If the readout does not conclude after 60 seconds, the test will result in a fail with error 0415 (TTS Failed).

---

## Codes
The test will conclude in a 4-digit code. Each result has a unique corresponding code that can be shared with me along with the debug log from the test.

| Code | Reason | Description |
| :--- | :--- | :--- |
| **0000** | Success | The test passed and SpeakThat is working correctly. |
| **0400** | Notification not posted | SpeakThat was unable to create its notification. Make sure it has permission to post notifications. |
| **0404** | Notification not received | SpeakThat did not receive the notification. Make sure it was granted access to your notifications. |
| **0410** | Master switch off | SpeakThat’s master switch was disabled. Re-enable it from the main screen and try again. |
| **0411** | Audio mode | Your device’s audio mode prevents you from hearing SpeakThat. Change your audio mode to Sound and try the test again. |
| **0412** | DND active | Your device has Do Not Disturb mode activated. Turn it off, and try the test again. |
| **0413** | Blocked by rules | One or more of SpeakThat’s conditional rules blocked the readout. Check the rules and disable any that might block readouts. |
| **0414** | Filtered | The notification was received, but the readout was stopped by a filter. Check your filter settings, disable Notification Deduplication, and disable Dismissal Memory and try the test again. |
| **0415** | TTS failed | SpeakThat saw the notification, but your text-to-speech engine did not activate or stopped responding. Check your text-to-speech engine. |
| **0420** | Unknown | The test failed but SpeakThat isn’t sure why. Export the logs and send them to me for investigation. |
| **0440** | Audio issue | SpeakThat read the notification, but you didn’t hear it. Check your volume and audio settings and disconnect any Bluetooth devices that may affect audio. |
| **0999** | Interrupted | The test was interrupted by the user. Run the test again, but don’t shake your device or wave your hand over the front-facing camera. |