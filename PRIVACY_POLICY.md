# KeepShot Privacy Policy

HMDForge · Effective 13 December 2026

## Who runs KeepShot?

HMDForge develops KeepShot, an Android screenshot manager. This policy applies to the free app, these help pages and feedback you choose to send. Contact [hmd.dev3@gmail.com](mailto:hmd.dev3@gmail.com) with questions or privacy requests.

KeepShot works without an account. HMDForge does not run a cloud library, receive your screenshot collection or sell your data. This release has no advertising, purchases or subscriptions.

## Your photos and screenshot monitoring

KeepShot asks Android for image access to find screenshots, show previews and manage them over time. Full access allows it to read other images too. It checks media records such as names, paths, timestamps and dimensions to identify likely screenshots. On supported Android versions, choosing only selected photos limits discovery. Older devices use storage permissions to read images and, where needed, write changes.

While Screenshot Monitor is on, a foreground service watches for newly saved images even when you’re using another app. It checks Android’s media library, without recording your screen. On new installations, monitoring is off until you choose Enable monitor and grant full photo access. When enabled, monitoring resumes after a device restart by default, subject to Android restrictions. Turn off Start at Device Startup to prevent this. Previously saved choices can carry over after an update. Pause monitoring on Home or turn it off in Settings. Existing timers continue when monitoring is paused. Notifications report activity and actions. Optional display-over-other-apps access lets KeepShot show a temporary bubble and timer controls.

KeepShot applies the retention rule you choose. Media management access can reduce confirmation prompts when removing or restoring images. Android may still ask you to approve a change. If approval is pending or a change fails, the original may remain visible. Check your gallery before assuming a file has been removed.

## Search and app folders

KeepShot stores a local library of image references, metadata, timers, groups, labels, search information and settings. It can read filenames, embedded metadata and visible text to suggest a source app or match a collection. It can look up launchable apps and their labels on the device. With optional Usage Access it can also examine foreground app activity near a capture, including recent captures up to seven days old. Matches are estimates. Source folders are views inside KeepShot.

Text recognition uses Google ML Kit on the device. Recognized text can include sensitive content shown in a screenshot. KeepShot can store it in its local search index. Turning off indexing alone may still allow recognition for identification or when you request Copy text. Review both indexing and app identification in Settings. Text you copy goes to the Android clipboard.

## Hidden Space and device security

After a successful move to Hidden Space, KeepShot stores an encrypted copy in private app storage and removes the public original. Hiding removes the screenshot’s indexed search text. Returning it to the Library makes an ordinary gallery copy again. Ordinary screenshots, local database records and the regular Recovery Bin do not have the same protection as Hidden Space.

Hidden files use per-file AES-256-GCM encryption with protected keys. You can use the device lock or set a separate pattern, PIN or password. Android handles device credentials and biometric checks. KeepShot does not receive your fingerprint or face template. Custom lock verification and key material stay on the device. HMDForge cannot recover a forgotten custom lock. KeepShot requests screen capture protection while the space is unlocked. No device protection is infallible.

## What happens when you share?

When you choose to share, Android can grant access to the original image or to a prepared copy. Edited and hidden images can be exported as readable temporary files in the app cache. Share & Delete can start cleanup when the receiving app opens the file, even if you later cancel sending. This does not confirm delivery.

Review the image, visible text and any metadata before sharing. The receiving app controls its own copies. Hiding or deleting a local file cannot remove earlier shares, independently synced photos or backups held by other services.

## Technical data and external services

The release Android manifest does not request direct internet access. Google documents that its bundled ML Kit SDK may process device and OS details, app version and package, per-installation identifiers, feature usage, performance and error diagnostics for diagnostics and usage analytics. Google describes HTTPS for transmission of this technical data. Text recognition runs locally. See [Google’s ML Kit disclosure](https://developers.google.com/ml-kit/android-data-disclosure).

If you open our feedback form, email us or visit a video, the external service processes your request under its own terms. Google Forms receives the answers you submit. Email includes your address and message. HMDForge uses this information to respond, troubleshoot and improve KeepShot. Avoid sending private screenshots, passwords or unlock codes. See [Google’s privacy policy](https://policies.google.com/privacy).

These pages use no added analytics scripts or tracking pixels. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) logs visitors’ IP addresses for security. External providers may process data in other countries under their own privacy and retention policies.

## How long information is kept

Regular screenshots stay in shared storage until removed. Keep forever exempts a screenshot from KeepShot’s timer. When a move to the regular Recovery Bin succeeds, the private copy is scheduled for permanent cleanup after 30 days. You can restore it or delete it sooner. Hidden Space has separate bin settings for immediate deletion or 7, 14 or 30 days. Cleanup can be delayed by Android scheduling, permissions or device conditions.

KeepShot retains local records, settings and search data while needed for app features or until removed or reset. Temporary sharing files are cleared by cleanup routines, which may run later. Clearing app storage or uninstalling removes local app data, including private copies and keys. KeepShot disables Android app backup. Restore or unhide important files first. Clearing app data does not delete ordinary gallery files.

HMDForge keeps feedback until the issue is resolved and deletes it within 30 days after resolution, including Google Forms responses and linked spreadsheet entries. This schedule also applies to feedback sent by email. Providers may have separate backup or legal retention obligations.

## Your choices and privacy rights

Use KeepShot settings to change monitoring, startup, the bubble and organization options. Revoke photo and special access in Android Settings. These changes may limit automatic discovery, grouping or cleanup. See [Support and deletion](support.html#delete) for local removal instructions.

Depending on your location, you may have rights to access, correct, export, object to processing of, restrict or delete personal information and to complain to a privacy authority. Email [hmd.dev3@gmail.com](mailto:hmd.dev3@gmail.com) with enough information to locate a submission. We may need to verify the request. We cannot access your private device files remotely. Where applicable, we rely on your choices and permissions, providing requested services, legitimate interests in support and reliability, and legal obligations.

## Age and policy updates

KeepShot is intended for ages 13 and older, subject to local age and guardian consent rules. We do not knowingly solicit feedback from children under 13. If a child has provided personal information, contact us so we can review and remove it. We will update the effective date on this page when the policy changes and provide further notice when required.
