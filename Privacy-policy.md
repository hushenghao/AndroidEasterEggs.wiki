# Privacy policy

**Update Date: 2026/12/07**

The purpose of this Privacy Policy is to explain how **Easter Eggs** handles permissions and device information. We **do not collect, upload, or share any of your personal data with third parties**. Any optional access described below (such as the installed apps list or local crash diagnostics) is processed strictly on your device and only runs with your consent or explicit action; you can revoke your privacy policy consent at any time in Settings > About.

## Device sensitive permission

### Storage permissions (Android 9 and below only)

* Used to save cat pictures <img src='https://github.com/hushenghao/AndroidEasterEggs/assets/28776451/44f909e6-6fa0-4750-9b83-ffa7d904a4af' width='30'/> to the album, they are usually stored in the `/sdcard/Pictures/Cats/` path. It is requested when you save or share a cat from the Cat editor, or share a Neko cat in the Easter eggs for Android 13, 12, 11 and 7.

### [POST_NOTIFICATIONS (Android 13 and above)](https://developer.android.com/develop/ui/views/notifications/notification-permission)

* Send a notification when a new cat arrives. It is shown as a conversation titled with the cat's name, and tapping it opens that cat. The Easter eggs for Android 13, 12, 11 and 7 require this permission.
* Show the flight progress of the spacecraft in the Landroid Easter egg (destination, distance and ETA, landing status) as an ongoing, live-update notification; tapping it returns to the game. The Easter eggs for Android 17 and 16 use this notification.
* Send a notification when the app crashes if notification permission has already been granted (the app does not request notification permission on the crash screen). It carries the crash details and offers actions to copy them or report them as a new issue.

### [POST_PROMOTED_NOTIFICATIONS (Android 16 and above)](https://developer.android.com/develop/ui/views/notifications/live-update)

* Used by the Android 17 and 16 Landroid Easter eggs to display the spacecraft's flight progress as a live-update ongoing notification.

### Installed Apps List (Optional)

* In the Rocket Launcher Easter egg, only the built-in Easter egg icons are displayed by default.
* Only when you explicitly switch the icon source in Settings to "All app icons" or "All icons" does the app query the system launcher app list locally (via `QUERY_MAIN_LAUNCHER` / `<queries>`) to display installed app names and icons in the game. This list is processed strictly on your device and is never stored, uploaded, or shared with any third party.

### Local Crash Reports

* When an uncaught crash occurs, the app collects the crash stack trace along with basic device and app metadata (device model, brand, device code, Android SDK version, app version, and build revision) locally so you can inspect or troubleshoot the issue.
* No screenshots are captured, and no crash data is uploaded automatically. The information leaves your device only if you actively tap Copy (writing it to the system clipboard) or Report Issue (opening a pre-filled GitHub issue page for your manual review and submission).

## Third-party SDK

### GitHub Release API (FOSS / Non-Play Store Builds)

* In the open-source (FOSS) variant, when you manually tap the check-for-updates button in Settings, the app sends a standard HTTPS request to the GitHub API (`https://api.github.com/repos/hushenghao/AndroidEasterEggs/releases/latest`) to fetch the latest version number, changelog, and APK download link. This request does not carry any personal or device identifier data.

### Google Play Core (In-App Review, In-App Update)

* This SDK will be integrated only when this application is downloaded from the Play Store.

The SDK is used for the following features. Google Play processes the data described for each of them:

* **In-App Review** — Prompts the user to rate and review this application on the Play Store without leaving the app. Google Play processes the rating and the optional review text entered by the user, in order to publish the review on the Play Store. The data is encrypted. The review is displayed publicly on the Play Store or, if the app is in a closed test track, shared privately with the developer. Users can delete their reviews in their Google Play Store account or Google Account.
* **In-App Update** — Checks whether a newer version of this application is available on Google Play, and installs the update through Google Play when one is available. Google Play processes device metadata, the application version and the list of installed modules and asset packs, in order to determine whether an update is available and what the expected update size is. The data is encrypted, it is not transferred to any third parties, and it is deleted after a fixed retention period.

The Play Core Software Development Kit is provided under the following terms:

1. By using the Play Core Software Development Kit, you agree to these terms in addition to the [Google APIs Terms of Service](https://developers.google.com/terms) ("API ToS"). If these terms are ever in conflict, these terms will take precedence over the API ToS. Please read these terms and the API ToS carefully.

2. For purposes of these terms, "APIs" means Google's APIs, other developer services, and associated software, including any Redistributable Code.

3. “Redistributable Code” means Google-provided object code or header files that call the APIs.

4. Subject to these terms and the terms of the API ToS, you may copy and distribute Redistributable Code solely for inclusion as part of your API Client. Google and its licensors own all right, title and interest, including any and all intellectual property and other proprietary rights, in and to Redistributable Code. You will not modify, translate, or create derivative works of Redistributable Code.

5. Google may make changes to these terms at any time with notice and the opportunity to decline further use of the Play Core Software Development Kit. Google will post notice of modifications to the terms at <https://developer.android.com/guide/playcore/license>. Changes will not be retroactive.

## Content sources and copyright notice

This application is an unofficial third-party app intended to showcase and discuss the Easter egg features of various Android versions. It is not affiliated with, authorized by, or otherwise associated with Google LLC.

Some of the descriptive information, version details, and images, icons, or other resources in this application are obtained from publicly available sources on the Internet or from the Android Open Source Project (AOSP). All copyrights and other rights in such content remain with their respective owners. We cite such content only within a reasonable, non-commercial scope and provide attribution wherever the source can be identified. Such inclusion does not grant us any rights in the content, nor does it constitute any warranty as to its accuracy or completeness.

If any rights holder believes that any content used in this application infringes their lawful rights, please contact us using the details below and provide the necessary proof of rights. We will promptly remove, replace, or adjust the relevant content after verification.

## Other

Our Privacy Policy may change from time to time and we will post any privacy policy changes on this page, so please review them regularly. In some cases, we may provide you with other forms of notification of changes or updates.

## Contact information

Contact: Hu Shenghao

If you have any questions or complaints, please contact us via email: **<dede.hu@qq.com>**
