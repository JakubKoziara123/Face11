# Face 1:1 · Life-size portraits on Android

**See a face at roughly its real-world size in photos and videos.** Face 1:1 uses the size of your screen and the facial features it detects to estimate how large a face should appear. Open a close-up and a wider shot of the same person, and you can compare them without adjusting the zoom by hand each time.

**[Download the latest Android APK](https://github.com/JakubKoziara123/Face11/releases/latest/download/Face11.apk)** · [Release history](https://github.com/JakubKoziara123/Face11/releases)

Android 11 or later · ARM64 · Polish interface and built-in PDF guide

| Home screen | Screen calibration |
|:---:|:---:|
| <img src="screens/start.png" width="360" alt="Home screen with display profile, photos, video, albums and saved collections"> | <img src="screens/card.png" width="360" alt="Calibration bar on the left and slider, fine adjustment and save buttons on the right"> |
| Tap **Zmień** (Change) to choose your display. | Match the mint bar to the short edge of a bank card, then tap **Zapisz** (Save). |

## When is it useful?

- **Comparing portraits.** Review expressions, makeup or hairstyles across photos taken at different distances. A foldable phone or tablet gives you more room to see the whole face.
- **Presenting a portfolio.** Frame each photo at home. At the client's location, mirror your phone to a TV or projector, calibrate that display once and play the saved collection offline.
- **Reviewing video.** Let the app follow a moving face, or lock the framing to see how the person moves within the shot.

**How accurate is 1:1?** Calibration tells the app how many pixels fit in a millimetre. Face size is still an estimate based on iris size, pupil distance or facial proportions. Perspective, glasses and head angle can affect the result. For a closer match, enter a known distance between the pupils in millimetres under **Opcje → Rozstaw źrenic (PD)**. Use the result as a visual reference only.

## Your first portrait

1. Download **Face11.apk** on your Android device and open it to install. For updates, install over your existing copy to keep your saved collections.
2. Tap **Zmień**, choose your display and select **Kalibruj**. Use the short edge of a standard payment card (53.98 mm) as a ruler. Hold it beside the bar without pressing on the display. No card details are needed.
3. Open **Zdjęcia** (Photos) or **Foldery** (Albums). Start with a clear, front-facing photo. Tap **Twarz** (Face) to switch people in a group shot.

### Photo controls

<img src="screens/top.png" width="540" alt="Upper photo toolbar with image counter, mirror, object reference and options">

<img src="screens/photo.png" width="540" alt="Lower photo toolbar with previous, life-size, face selection, fit and next buttons">

| To do this | Use |
|---|---|
| Go forward or back | Double-tap the right or left half of the image. |
| Move or zoom | Drag with one finger or pinch with two. |
| Restore the estimated size or fit the whole picture | **1:1** or **Całe** |
| Flip the view horizontally | **Lustro** (Mirror) |
| Hide or show the controls | Tap once. Press Back to return to the picker. |

### Side profiles and hidden eyes

<img src="screens/person.png" width="390" alt="Same person menu with options to use the current face, find the best reference or turn the mode off">

For a series of one person, tap **Ta sama osoba** (Same person) on a clear front view. Use that face as a reference or let the app find the best shot in the series. For a profile, **Opcje → Profil ręczny** lets you mark the bridge of the nose and the bottom of the chin with a magnifier.

If the eyes disappear from the frame, try **Przedmiot** (Object). Mark two edges of a rigid detail such as a pendant in a photo with a visible face. Check the match in the next photo or mark the same edges again. This works best when the detail stays close to the face and keeps the same angle.

### Video playback

<img src="screens/clip.png" width="540" alt="Video controls showing pause, timeline, playback time and Auto 1:1 mode">

**Wideo** opens clips that play and loop automatically. Tap **Pauza** to pause or drag the timeline to inspect a frame. Tap the mode name to choose **Auto 1:1** for gradual adjustments, **Śledzenie** for tracking or **Stała skala** for a fixed view. Tap **1:1** to resume automatic framing after a manual zoom.

### Prepare a client presentation

<img src="screens/save.png" width="490" alt="Collection editor with Save and next, Restore and Collection buttons">

1. **At home**, open **Moje katalogi → Nowy katalog** (My collections → New collection). Adjust the size, position and mirror setting for each photo. Tap **Zapisz i dalej** (Save and next). The arrow alone skips saving.
2. **At the venue**, start screen mirroring, for example with Samsung Smart View. Choose **TV** or **Projektor**. Match the calibration bar to the card on the TV or projection wall while adjusting the slider on your phone.
3. **Start the show** with **Pokaz**. Face 1:1 adapts your saved framing to the calibrated display. Recalibrate if you change the projection size.

## Privacy and updates

Face analysis runs on your device. Collections store local copies of the selected photos and their framing settings. Clearing app data or uninstalling removes those copies. The originals stay in your gallery.

The app checks GitHub for updates at launch. Open **Zmiany** (Changes) to check manually or **Instrukcja** (Guide) to read or save the offline PDF.

*Screenshots show the Android app with sample controls and no personal photos. This repository distributes the Android installer and documentation.*

**Created by Jakub Koziara**
