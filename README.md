# Offline MP3 Player for Android

A minimal, offline MP3 player built with Expo and React Native. No accounts, ads or subscriptions.

## Features
- Lists MP3 files on the phone by file name, A to Z, with search
- Play, pause, previous, next and seek, including with the screen locked
- Mix: play two songs at once, each with its own volume
- Playlists: create, rename, delete; long-press a song and drag it onto a playlist, or tap +
- Black and white dark and light themes

## Limits
- The lock screen has play/pause and seek controls, but no previous/next buttons
- The mixed audio is played live and is not saved as a file
- The APK is signed with a debug key: fine for your own phone, not for the Play Store

## Build the APK
On GitHub: **Actions > Build APK > Run workflow**, then download `music-player-apk`.

Locally (needs the Android SDK): `npm ci && npx expo run:android --variant release`

## Privacy
Music is read on the device. Playlists and the theme are stored in a local database. There are no analytics, ads, accounts or server calls in the app code, and Android backup is turned off.

| Permission | Why |
|---|---|
| READ_MEDIA_AUDIO (Android 13+) | Find your music |
| READ_EXTERNAL_STORAGE (Android 12 and older only) | Find your music |
| FOREGROUND_SERVICE, FOREGROUND_SERVICE_MEDIA_PLAYBACK | Keep playing in the background |
| MODIFY_AUDIO_SETTINGS | Audio playback |

Internet, microphone, photo, video, location and file-write permissions are blocked. The build fails if they appear in the APK. Android or a library may add internal permissions; see `permissions.txt` in the build download.

## Test on your phone
- [ ] Allow and deny audio access
- [ ] Only MP3 files appear
- [ ] Play, pause, previous, next, seek
- [ ] Locked screen playback for several minutes
- [ ] Incoming call and unplugging headphones pause the music
- [ ] Mix: both songs play, volumes are separate, notification pause stops both
- [ ] Drag a song onto a playlist
- [ ] Theme stays after restarting
- [ ] Everything works in airplane mode

Rebuilding Android APK workflow.
