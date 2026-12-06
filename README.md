# XR Cinema Online

Watch YouTube on your XR or AR glasses, with your phone as the remote.

Glasses normally just mirror your phone, so the video has to keep playing on the phone
too. XR Cinema Online sends the video to the glasses as a full picture of its own and
leaves the phone with only the controls. It plays normal videos and side-by-side 3D.

**[Download the latest version](https://github.com/knightmedz/xr-cinema-online/releases/latest/download/xr-cinema-online.apk)**
· [Website](https://xrcinema.evoneg.com) · [Privacy policy](https://xrcinema.evoneg.com/privacy)

This is a beta. It has been developed and tested with RayNeo glasses on a Samsung phone.
Other glasses and phones should work but have not been tried yet, so reports are welcome.

## What it does

- **A full picture, not a mirrored phone.** The video fills the glasses at their own
  sharpness, whatever shape your phone is and whichever way up you hold it.
- **Side-by-side 3D that looks right.** 3D videos fill each eye at the correct shape, in
  the best quality the glasses can show.
- **Captions you can read in 3D.** They are drawn once for each eye, and you choose
  their size, look, position and depth.
- **The phone becomes a quiet remote.** While a video plays the phone screen goes dark
  and locks. Double tap to play or pause, hold to unlock. Tap once and the glasses show
  how far the video is, the time of day and the phone's battery.
- **Turn off glasses screen.** One button pauses the video and blanks the glasses when
  someone comes over. RayNeo glasses switch their display off altogether.
- **YouTube for everyday watching.** Open on YouTube's home page, your subscriptions or
  a search for 3D videos. A video carries on to the next one in the list, with Next and
  Previous on the phone.
- **RayNeo glasses switch themselves.** They are put into 3D for a 3D video and back
  into 2D for a normal one, and their brightness can be set from the phone. Other
  glasses are switched by hand, and the app tells you when they are in the wrong mode.
- **Works with your earbuds.** Play, pause and skip from a headset; the video pauses if
  your earbuds disconnect.
- **Private.** No adverts, no analytics, no account, no sign-in. The app asks for no
  access to your files.

## What you need

- XR or AR glasses that show your phone's screen over USB-C. A side-by-side 3D mode is
  needed only for 3D videos.
- An Android phone running Android 11 or later, with a USB-C port that can send video
  and a setting to mirror the screen to the glasses.

## Installing

1. Download `xr-cinema-online.apk` from the link above, on your phone.
2. Open the file. Android asks you to allow your browser or file manager to install
   apps; allow it for this once.
3. If Google Play Protect says it has not seen this app before and recommends a scan,
   choose "Scan app". The install carries on once the scan is done.
4. Open XR Cinema Online and follow the three steps on its first screen.

### On a Samsung phone

Recent Samsung phones have Auto Blocker switched on. It refuses every app that does not
come from the Play Store or the Galaxy Store, so the install is blocked until you switch
it off:

1. Open Settings > Security and privacy > Auto Blocker and switch it off. The phone asks
   you to confirm that it is you.
2. Install the app as described above.
3. Switch Auto Blocker back on afterwards if you like. It only stops apps being installed,
   so XR Cinema Online keeps working with it on. You will need to switch it off again to
   install an update.

Android does not update apps installed this way by itself. To get a new version,
download and open the new file; your settings are kept. A tool such as Obtainium can
watch this page and offer updates for you.

## Checking your download

Each release lists the SHA-256 checksum of its file. Every release is signed with the
same key, so Android will refuse an update that does not come from the same developer.
The signing certificate's SHA-256 fingerprint is:

    20:13:F9:9B:13:82:C5:C2:0F:09:1F:C6:CC:C6:8B:9E:7A:1F:82:E8:F8:09:18:23:F1:7D:61:FD:6C:5B:8E:74

## Why it is not on Google Play

To show a 3D video properly, the app stretches the video player across both eyes and
draws the captions itself. App stores do not allow apps to change that player, so this
edition is a direct download. Its sister app, XR Cinema, plays the videos on your phone
and your Plex library; see the [website](https://xrcinema.evoneg.com).

## Problems and ideas

Please open an issue on this page's Issues tab. It helps to say which glasses and which
phone you use, and what the top of the app's screen says about the glasses.

This page holds the app's releases. Its source code is not published.

## Independent app

XR Cinema Online is not made, endorsed or supported by YouTube, Google or any maker of
glasses. Their names belong to their owners and are used here only to say what the app
works with.
