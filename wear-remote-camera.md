# Galaxy Camera Privacy Policy

Last updated: 16 December 2026

Galaxy Camera lets a Wear OS watch control the camera of an Android phone. It has two parts: the phone app, Galaxy Camera, and the watch app, Remote Camera. Both are installed from the same Play listing. This policy explains what happens to the information they use.

## No account, no ads, no server

Galaxy Camera has no user accounts, no sign-in and no advertising. The developer does not run a server and receives no data from the app: no analytics, no crash reports, no usage statistics.

## How the watch reaches the phone

The watch app sends its commands (take a photo, show the preview, set the flash or self-timer) to the phone app through the Wear OS Data Layer, the connection Android and Wear OS provide between a phone and its paired watch. Usually this goes over Bluetooth or the local Wi-Fi network. When the watch is connected to the phone only through the internet, Wear OS may relay these messages through Google's servers; Galaxy Camera does not choose or see the route. Only your phone and your own watch, signed in with the same Google account, can exchange these messages.

On the phone, the app hands each command to a small server inside the app that listens only on the phone itself (`127.0.0.1`). It cannot be reached from the internet or from other devices.

Galaxy Camera does not send anything to the internet itself.

## Camera and photos

- **Our Camera mode** uses the phone's camera. Photos are saved on your phone in `DCIM/RemoteCamera`.
- **Stock Camera mode** uses your phone's own camera app. Photos are saved by that app as usual.

Galaxy Camera does not upload, copy or read your photos.

## Watch preview

When you open the preview page on your watch, the phone app makes a small, low-resolution picture of the camera view about once a second and sends it to your watch. These pictures are not stored and are not sent anywhere else.

## Accessibility service (Stock Camera mode)

In Stock Camera mode, and only after you agree and turn it on, Galaxy Camera uses the Android Accessibility Service API to:

- check which app is in front, to know whether the camera app is open;
- press the shutter button inside the camera app when you tap your watch;
- on Android 11 and newer, take screenshots while the camera app is in front, to show the preview on your watch.

The service does not read, click or capture anything in other apps. Nothing it sees is stored, collected or shared. Screenshots go only to your watch, as described under "Watch preview". You can turn the service off at any time in Android Settings → Accessibility.

## What is stored on your devices

The following is stored only in the apps' private storage:

- on the phone: your settings, such as the camera mode and the camera's shutter position from calibration; the token of its local server; when the watch last connected and when the last photo was taken, to show setup progress;
- on the watch: the self-timer you chose.

You can remove all of this by clearing the apps' storage or by uninstalling them.

## Children

Galaxy Camera is not directed at children under 13 and does not knowingly collect personal information from anyone.

## Changes

If this policy changes, the new version will be published at this address with a new date.

## Contact

Questions about this policy: aditya.wibisana@gmail.com
