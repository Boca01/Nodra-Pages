---
title: Nodra Support
---

# Nodra Support

Need help with Nodra? This page explains how to get assistance, report a problem, and understand current limitations.

## Contact

For questions, suggestions, and bug reports, email **boca.dev01@gmail.com**.

When reporting a problem, please include:

- Your Android version and device model.
- The Nodra app version (shown in About).
- What you were trying to do and what happened instead.
- Steps to reproduce the issue, if possible.

**Please do not send passwords, private files, access tokens, or sensitive screenshots.** Remove personal information from any diagnostic details before sharing.

## Frequently asked questions

### Why does Nodra ask for file access?

Nodra needs access to files and folders to perform its main file-management tasks. On Android 11 and later, it may ask you to enable the special All Files Access permission in Android settings. You can also select specific folders using Android's system folder picker where supported.

### Can Nodra access every Android folder?

No. Android restricts access to some locations, including `Android/data` and `Android/obb`, even when file access is enabled.

### What happens if I forget my private-folder password?

Nodra cannot recover that password. Files stored in the private folder may become permanently inaccessible. Keep a separate backup of important files.

### How does the recycle bin work?

Supported local files moved to Nodra's recycle bin can be restored before permanent deletion. Recycle-bin items are scheduled for automatic removal after 30 days. The recycle bin is not encrypted.

### Does Nodra support ZIP, RAR and 7z?

Nodra supports creating, browsing and extracting ZIP files. RAR and 7z are not currently supported.

### Can I connect Google Drive?

Google Drive integration is optional and requires authorization. Its availability may depend on configuration and release verification. Some Drive operations are not supported.

### Does Nodra run games from ISO files?

No. Nodra can browse supported ISO9660/Joliet images as virtual read-only locations, but it does not run games or mount discs as Android system volumes.

## Known limitations

- Some storage operations depend on Android version, device manufacturer and document provider.
- SD cards and USB storage may behave differently across devices.
- Office document previews show extracted content and may not preserve original formatting.
- Older binary Office formats such as `.doc`, `.xls` and `.ppt` do not have built-in previews.
- RAR, 7z, UDF and physical optical discs are not currently supported.

## Privacy

Read the [Nodra Privacy Policy](./privacy-policy.html) for information about permissions, local storage, optional cloud access and data handling.

## Availability

Nodra is being prepared for its first Google Play release. Features and availability may change as testing and release reviews are completed.

---

© 2026 Nodra. Developed by Boca01.
