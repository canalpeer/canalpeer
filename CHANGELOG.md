# What's new in CanalPeer

## 2.1.2 (2026-12-27)

- A "Full screen" button by the small video. Choosing the channel twice still works.
- Choosing a channel that failed tries it again.
- A channel list link pasted in Open link opens Add list.
- Shorter, more precise messages.
- Android: the new version notice also shows with the video small.
- Android: Settings scrolls to the last option.
- Android TV: fixes for moving through the guide and Manage lists with the remote.

## 2.1.1 (2026-12-22)

- Channel lists update on their own when you open the app if more than 1 hour has passed (it was 12). On iPhone and Android, also when you come back to the app.
- Android TV: OK on the remote now shows the buttons (pause, picture format, settings) with the channel full screen. Press OK again, or Back when the buttons are hidden, to open the channels.
- Android TV: the buttons no longer vanish at once when you resume with the remote's pause key, and they also show after opening the channels.

## 2.1.0 (2026-12-22)

- Android: a picture format button with Fit, Fill (crops the edges) and Stretch, to use the whole screen. On a phone it shows sideways; on a TV, next to the guide's small picture or with the MENU key. Fill can also crop low subtitles.
- iPhone: a picture format button with Fit, Fill (crops the edges) and Stretch, to use the whole screen. It shows with the phone sideways. Fill can also crop low subtitles.
- iPhone: picture in picture. Leave the app and the channel goes on in a small window; closing it or locking the phone stops the channel. Subtitles do not show in the small window.
- iPhone: the app is about half the size to download.

## 2.0.0 (2026-12-21)

- Channel lists: add .m3u lists by link and browse them by list and group, with logos, viewers per channel, search, recent channels and Live (the most watched now). Lists update on their own and keep working when their link is down. Refresh, edit or delete them in Manage lists.
- Change channel without leaving the video: Up/Down on the remote, swipe on the phone, arrows on the computer. OK or Back opens the guide on the current channel.
- Android TV: send a list link from the phone by scanning the code.
- Subtitles: a button next to the audio one when the channel has them. Off by default.
- Computer: the channel plays small next to the guide; choose it again for full screen.
- Every tracker of a channel is now used, so more channels find viewers and play.
- A channel whose broadcast stops shows "Broadcast stopped" and no longer switches the app to WARP.
- Shorter texts throughout the app.
- New "Upload speed" setting: a slider from None to Unlimited (0.5, 1, 3 or 5 Mbps in between) that limits how much you share with other viewers. Handy on slow connections. It is Unlimited by default.
- The VPN (WARP) now connects much faster when some of its servers don't answer.

## 1.9.0 (2026-12-07)

- Android: new "Engine for other apps" setting. Turn it on and list players such as OTT Navigator can play AceStream channels through CanalPeer, with links like http://127.0.0.1:6878/ace/getstream?id=…, without the official AceStream app. It keeps working in the background and uses CanalPeer's built-in VPN when needed. It is off by default.
- Windows, Mac and Linux: the same "Engine for other apps" setting, in the settings of the home window. While CanalPeer is open, programs such as VLC or Kodi can play AceStream channels through it at 127.0.0.1:6878.
- Android: OTT Navigator can now open acestream:// channels with CanalPeer. Before, it only offered the official app.
- Android TV: the recent channels are back on the home screen. The QR code had pushed them below the edge of the screen; it is now on the left side.
- Windows, Mac and Linux: on Linux and Steam Deck, CanalPeer now finds the mpv player installed from Flathub (the Discover store).

## 1.8.2 (2026-11-30)

- Android: the message "The device's video decoder is not responding" no longer appears by mistake while the channel plays fine. It was a false alarm, more frequent on modest devices.

## 1.8.1 (2026-11-29)

- Much less battery and processor use while a channel plays: the app was doing internal cleanup work over a hundred times a second for no reason. Phones and TV boxes should run cooler.
- iPhone: the app catches up with Android. Recent channels on the home screen, settings with the built-in VPN, the app in your language, movies with a progress bar, audio track choice, and a button to send the channel to a TV that has CanalPeer.

## 1.8.0 (2026-11-29)

- Android TV: send the link from your phone. The home screen now shows a QR code: scan it with your phone, type or paste the link on the page that opens, and the TV plays it. The phone and the TV must be on the same Wi-Fi.
- Android: if the device's video decoder stops responding, CanalPeer now tells you to restart the device instead of staying on "Loading…" forever.
- The list of recent channels now keeps 50 channels instead of 20.

## 1.7.0 (2026-11-26)

- Built-in VPN: it no longer gets stuck after the app has been open for a long time or the device has been asleep. CanalPeer checks the connection before using it and reconnects by itself.
- Safer playback: when a channel allows it, CanalPeer checks that the video it receives really comes from that channel, and ignores viewers that send something else.
- Windows, Mac and Linux: updates are now signed, so CanalPeer only installs the ones we publish. If an update cannot be installed by itself, the app offers it as a download.
- CanalPeer is also available for Linux (x64 and arm64).
- CanalPeer is now open source. The code is at github.com/pineda89/canalpeer.

## 1.6.1 (2026-11-10)

- Android TV and Fire TV: the mute button in the player can now be reached with the remote. Press down from the play button.

## 1.6.0 (2026-11-10)

- Recent channels: the first screen lists the last 20 channels you watched on this device. Choose one to watch it again, without pasting the link. Next to each name is the start of its id; press it (or hold it on Android) to copy the full link.
- Built-in VPN (Cloudflare WARP), in the new settings panel (the gear). Automatic, the default, connects directly and switches to WARP by itself when a channel cannot connect. On always uses it; Off never does. While it is on, all of CanalPeer goes through it.
- CanalPeer now shares the channels you watch with other viewers, also through the VPN, so channels work better for everyone.
- Settings panel (the gear), on the first screen and in the player: the VPN and, on Android, video decoding.
- The stop button is now a back arrow: it takes you back to the channel list.
- Android phones and tablets: play the channel on another device. Choose the screen button at the top of the player: Android TV or Fire TV with CanalPeer open, or a TV with DLNA (LG, Samsung, Sony…). With DLNA it keeps playing while you use other apps; the notification has Stop.
- Mac: the player shows as CanalPeer in the Dock, with its icon.
- CanalPeer now sends anonymous usage statistics: when the app opens (platform and version) and which content starts playing. Nothing that identifies you or your device is kept.

## 1.5.1 (2026-11-04)

- Android TV and Fire TV: a Paste button next to the box on the first screen. Copy a link, choose Paste and press OK to watch it, without typing it with the remote.

## 1.5.0 (2026-11-02)

- Android: works on Android 7 and 8 too. Until now it needed Android 9, and older TV boxes said "There was a problem parsing the package".
- Android TV and Fire TV: press OK on the remote to open the controls, move with the arrows and press OK again. The volume is there too. Back closes them.
- Android phones: picture in picture. Press Home, or the new button, and the channel keeps playing in a small window.
- Android: Back takes you to the app you opened the channel from. Stop still takes you to CanalPeer.
- Android: now in Spanish, French, German, Italian and Portuguese, following your device's language.
- Android: if a channel shows no picture, CanalPeer tries another way to decode it by itself. If your device still has trouble, switch "Video decoding" to Software on the first screen.
- Android: Play no longer hides behind the "Paused" message.

## 1.4.4 (2026-11-01)

- Going back or forward in a live channel no longer jumps to the wrong moment on channels with a higher quality than announced.
- Android: the update notice shows how much of the download is done.

## 1.4.3 (2026-11-01)

- Android: channels whose sound came out mute on Fire TV now play with sound.

## 1.4.2 (2026-10-31)

- Volume control in the player, on phones and on the computer.

## 1.4.1 (2026-10-31)

- Android: opens the channels of apps with their own engine, such as Ace Serve.

## 1.4.0 · desktop 1.3.0 (2026-10-31)

- Channels start in a few seconds: a slow server no longer holds up the rest.
- Keeps working, and keeps getting updates, when canalpeer.com is blocked during matches.
- From now on Android, Windows and Mac share one version number.

## 1.3.0 · desktop 1.2.0 (2026-10-29)

- Movies: they play like a channel, with a progress bar and going back and forward.
- Choose the audio track when a channel or movie has more than one.

## 1.2.0 · desktop 1.1.0 (2026-10-28)

- A new first screen to paste a channel and watch it.
- Android phones: touch controls over the video.
- Windows: a single file to download and open.

## 1.1.5 · desktop 1.0.3 (2026-10-25)

- Every start brings the newest list of known channels, so they open even when their servers are blocked.

## 1.1.4 · desktop 1.0.2 (2026-10-24)

- Hundreds of channels come built in and open even when their servers are blocked.

## 1.1.3 · desktop 1.0.1 (2026-10-24)

- Channels you have watched open again even when their servers are blocked.

## 1.1.1 · desktop 1.0.0 (2026-10-23)

- Android: CanalPeer tells you when there is a new version and installs it.
- Windows and Mac: CanalPeer for the computer, which updates itself when you close it.

## 1.0.0 (2026-10-23)

- First version for Android and Fire TV: open an acestream:// link and watch it, with no other app.