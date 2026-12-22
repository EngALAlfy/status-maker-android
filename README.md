# Status Maker - Status Saver and Text Status Designer

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Flutter Android app with two parts: a status saver that lists image and video statuses viewed in WhatsApp and WhatsApp Business so they can be saved or shared, and a designer for creating styled Arabic text statuses.

## Tech stack
- Flutter / Dart (SDK `>=2.7.0 <3.0.0`, pre null-safety)
- State management: Provider
- Sembast (saved designs), SharedPreferences
- `video_player`, `screenshot`, `social_share`
- Firebase Cloud Messaging, local notifications, AdMob

## Features
- Reads statuses from the WhatsApp and WhatsApp Business status folders (images and videos)
- Save a status to the app's own folder or share it
- Text status designer: font, size, styles, text and background colors, alignment, decoration
- Save designs locally and reopen them from a saved list
- Export a design as an image and share it
- Bottom navigation, intro screens, push notifications

## Getting started
This project targets Flutter 2.x.
```bash
flutter pub get
flutter run
```
