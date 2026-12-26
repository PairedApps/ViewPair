# ViewPair

**A free video player for Android TV and phones that lets you watch together.** Open a video, create a room, and it plays at the same moment for everyone in it: in the next room or in another city.

Website: **https://viewpair.net** · Download: [latest release](../../releases/latest)

https://github.com/user-attachments/assets/9d1965da-c736-4468-ac88-7d1154a2e7cc

<img src="screenshots/1-tv-player.jpg" width="720" alt="ViewPair on a TV: a cartoon is playing, a chat message at the top, playback controls at the bottom">

<p>
<img src="screenshots/2-tv-code.jpg" width="430" alt="A TV showing the six-digit room code">
<img src="screenshots/3-phone-player.jpg" width="120" alt="Playback controls on a phone">
<img src="screenshots/4-phone-chat.jpg" width="120" alt="The room chat on a phone">
</p>

<img src="screenshots/5-browser.jpg" width="720" alt="The same room in a browser: video, chat and voice">

## What it does

- **One pause for everyone.** Pause, seeking, episode and audio track change for the whole room at once. If the video takes longer to load for someone, the others wait. Subtitles, quality and volume are your own.
- **Joining is simple.** On the same Wi-Fi network the devices see the room by themselves. Over the internet you enter a six-digit code once, and the room is remembered.
- **Chat over the video.** On a TV you answer with ready phrases or by speaking into the remote. Everyone sees the ready phrases in their own language.
- **Voice chat.** The film gets quieter while someone is talking.
- **Joining from a browser** at [viewpair.net/watch](https://viewpair.net/watch/): video, chat, voice and controls. Starting a video needs the app. Tested in Chrome.
- **Difficult formats.** If the device can't decode something, ViewPair does it by itself: HEVC, VP9, AV1, MPEG-2, and AC-3, E-AC-3, TrueHD and DTS sound.
- **Seeking with previews**, resuming where you stopped, subtitles, picture size.
- **Works alone too**: opens links and files, and can be chosen as the external player in other video apps.
- 11 languages: English, Russian, Ukrainian, Spanish, Portuguese (Brazil), German, French, Italian, Polish, Turkish, Korean.

## What it is not

There are no films or channels in ViewPair. It only plays what you open. Usually everyone in the room loads the same link on their own, so the service it comes from may limit how many people can watch at once. A file from your phone or TV is sent to the others by your device. Only show what you have the right to show.

## Your data

No accounts, no email, no ads. The chat of a private room is encrypted with a key that only its members have. The app sends anonymous usage statistics without titles, links, names or messages; you can turn them off in the settings. Details: [rules and data](https://viewpair.net/rules/).

## Requirements

- Android 8 or newer: TV, TV box, phone or tablet, `arm64-v8a` or `armeabi-v7a`
- Package name: `net.viewpair.player`
- This is a beta. Tested on an Android 11 TV and a Redmi Note 14. Reports from other devices are welcome: open an [issue](../../issues) with the device, its Android version, what you were playing and what happened. Please don't post private links.

## Download and updates

Get the APK from the [latest release](../../releases/latest) or from [viewpair.net](https://viewpair.net). On a TV, open `viewpair.net/tv` in the browser or in the Downloader app. When a new version is out, the app offers to update itself.

SHA-256 of the signing certificate:
`1cc3c65d6d37d2c341ee4f641423f980dc8856e182a67d2395d65f5bdaa7dde1`

The app's own source code is not public; this repository holds releases and this page. [Licenses](https://viewpair.net/licenses.txt) and the [source code of the libraries](https://viewpair.net/source/) that require it are on the website.

The screenshots show the cartoon [Big Buck Bunny](https://peach.blender.org/), © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
