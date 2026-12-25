# Habit Tax Privacy Policy

Last updated: 25 December 2026 (a short note when little time is left)

Habit Tax (Android, package `doom.scroll.dealer`) shows a tax assessment in front of the apps you choose, so you decide whether to pay, watch an ad, or go back. This policy explains what the app handles, where it goes, and what it never does.

Short version: what you guard stays on your phone. Payments go through Google Play. Ads, if you choose to watch one, come from Google AdMob. If the app crashes, a crash report goes to Firebase Crashlytics.

## What stays on your device

| Data | Why | Kept |
| --- | --- | --- |
| The apps installed on your phone that can be launched | To let you pick taxable apps | Read when the picker opens, not stored |
| The apps you chose and their taxable periods | To know when to show the assessment | Until you remove them or uninstall |
| Which app is on screen (its package name), via the Accessibility service (full-time office) or Android's usage records (part-time office) | To show the assessment, and a short note when little time is left, over a taxable app, and to measure how long a taxable app is on screen so only time in use is taxed | In memory only |
| Filings, exemptions, time used and amounts paid, per app | To know how much of a taxable period is left, and for the daily tax return | 30 days, then deleted |

None of this is sent off your device: not to the developer (there are no servers, accounts or analytics), not to Google Play, not to the ad network, and not in crash reports. It is not backed up to the cloud. Uninstalling the app deletes it.

## Office hours: how the app knows which app is on screen

You choose one of two modes in the app's Office setup. Each asks for your agreement on a disclosure screen first, and you can switch it off at any time in Settings.

**Full-time office: Accessibility service.** Habit Tax uses the Android Accessibility Service API only to learn which app is in the foreground. It does not read text, messages, passwords, or anything inside other apps. When little time is left, it shows a short note over the taxable app. When a taxable app plays in a picture-in-picture window, it may close that window with the same drag gesture you would use.

**Part-time office: usage access and display over other apps.** Instead of the Accessibility service, Habit Tax reads Android's record of which app was opened last (usage access), every few seconds while the screen is on, using only app package names. "Display over other apps" lets it show the assessment, and a short note when little time is left, over a taxable app. While this mode runs, Android shows Habit Tax as running in the background. Nothing else from Android's usage records is kept, and none of it leaves the device.

## Payments: Google Play

Paying a tax is an in-app purchase processed by Google Play. Google handles your payment details under the [Google Privacy Policy](https://policies.google.com/privacy). Habit Tax receives only the purchase result it needs to open the app for its period. It does not tell Google Play which app you were paying for.

## Ads: Google AdMob

You can choose to watch a rewarded ad instead of paying. Ads are provided by Google AdMob. The Google Mobile Ads SDK runs in the app and may collect and share with Google: your device's advertising ID and app set ID, approximate location derived from your IP address, interactions with ads, and crash and diagnostic data. Google uses this to serve and measure ads and to prevent fraud. Ad requests from Habit Tax contain no app names and nothing about what you guard.

Where the law requires consent (for example in the EEA, the UK and Switzerland), the app asks for it through Google's consent form before ads are requested, and offers "Ad privacy" on the home screen to change your choice. You can reset or delete your advertising ID in Android Settings → Privacy → Ads. See [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).

## Crash reports: Firebase Crashlytics

When the app crashes, Google Firebase Crashlytics sends the developer a crash report: the stack trace (which part of Habit Tax's code failed), the device model, Android version, app version, free memory and disk, whether the app was in the foreground, and a random installation ID that lets crashes from one install be grouped. It contains no app names, nothing about what you guard, and nothing that identifies you. Google keeps crash reports for 90 days. See [Firebase privacy](https://firebase.google.com/support/privacy).

## Children

Habit Tax is intended for adults and is not directed at children under 13 (or the minimum age in your country). The developer does not knowingly collect data from children.

## Your choices

Remove any app from the taxable list, turn the Accessibility service or usage access off, change your ad consent, or uninstall the app. Because the developer holds no data on any server, there is nothing to export or delete; data held by Google is subject to Google's own controls at [myaccount.google.com](https://myaccount.google.com/).

## Changes

If this policy changes, the new version is posted here with a new date. A change that sends any new data off your device will also be shown in the app first.

## Contact

Questions: aditya.wibisana@gmail.com
