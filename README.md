<div align="center">

<img src=".github/assets/banner.jpg" alt="Lekker Song Quiz on a phone and a car screen" width="100%">

<br>

[![Download](https://img.shields.io/badge/Download-with%20songs%20built%20in-ffd23f?style=for-the-badge&logo=android&logoColor=white&labelColor=03251a)](https://github.com/DWeaka/lekker-song-quiz/releases/latest/download/Lekker-Song-Quiz.zip)
&nbsp;
[![Version](https://img.shields.io/github/v/release/DWeaka/lekker-song-quiz?style=for-the-badge&label=version&color=2cf59a&labelColor=03251a)](https://github.com/DWeaka/lekker-song-quiz/releases/latest)
&nbsp;
[![Android](https://img.shields.io/badge/Android-8%2B%20%7C%20Android%20Auto-00bedc?style=for-the-badge&labelColor=03251a)](#-install)

**The road-trip music quiz for your phone and your car screen.**<br>
Hear a few seconds of a song, shout the answer, and tap who got it first. The songs are built in, and it works offline.

[Tutorials](#-tutorials) · [Install](#-install) · [In the car](#-in-the-car) · [How to play](#-how-to-play) · [Themes](#-themes) · [Resolutions](#-resolutions)

</div>

<br>

<img src=".github/assets/phones.jpg" alt="Categories, a decade theme, scoring and the winner on a phone" width="100%">

## 🎬 Tutorials

<a href="https://github.com/DWeaka/lekker-song-quiz/blob/main/.github/assets/tutorial-phone.mp4"><img src=".github/assets/tutorial-phone.jpg" alt="Video: how to play on the phone" width="100%"></a>

**How to play on the phone** (1:14): pick a theme, listen, reveal the answer, and see who gets the points. Tap the picture to watch.

## 📲 Install

1. **On your Android phone, download [`Lekker-Song-Quiz.zip`](https://github.com/DWeaka/lekker-song-quiz/releases/latest/download/Lekker-Song-Quiz.zip)** (about 1 GB, so use Wi-Fi). This page is private: sign in to GitHub in the phone's browser first.
2. **Open the zip and install the app.** In **My Files › Downloads**, tap the zip and choose **Extract**, then open the new folder and tap `Lekker Song Quiz.apk`.
   If the phone asks, allow **My Files** to install apps. If Play Protect warns you, tap **More details → Install anyway**. You can delete the zip and the folder afterwards.
3. **Open Lekker Song Quiz once.** The first time, it unpacks the songs: this takes a few minutes and needs about 2.5 GB free. If installing fails, uninstall the old Lekker Song Quiz first.
4. *(Optional)* **Add more music** by plugging the phone into a PC (**File transfer**) and copying MP3s into a theme folder in<br>
   `Internal storage › Android › data › com.lkrgames.lekkersongquiz › files › Music`, for example `Mixed Hits › Road Trip`.
5. **Tap New game.** Pick a theme, choose who's playing, and start.

> [!TIP]
> About 50 songs per theme is plenty for many games. Each round uses a different song.

## 🚗 In the car

The quiz runs on any Android Auto car screen. Because it isn't from the Play Store, Android Auto needs one setting turned on first:

1. On the phone, open **Android Auto settings**. On Samsung phones that's **Settings › Connected devices › Android Auto**.
2. Scroll down and tap **Version** ten times, then confirm to turn on developer mode.
3. Tap **⋮** at the top right, then **Developer settings**, and tick **Unknown sources**.
4. Connect to the car and tap **Lekker Song Quiz** in the app list. Pick a theme from **Themes**, or tap **Play** for a quick game.

<img src=".github/assets/car.jpg" alt="Lekker Song Quiz on an Android Auto car screen" width="100%">

## 🎵 How to play

- **Listen:** a few seconds of a random song play (3, 5 or 10 seconds, your choice).
- **Guess:** shout the song title and the artist.
- **Score:** tap who got the **title** and who got the **artist**. Each answer goes to whoever said it first, so there are no draws.
- **Win:** after the last round, the player with the most points wins. Play 1 to 6 players, each with their own colour.

Artist themes only score the title. In **Movies & TV** you guess the movie, show or cartoon the song is from: the reveal shows its poster, with the song underneath. After the reveal the song plays on; ⏮ starts it from the beginning.

## 🎨 Themes

49 themes in 6 categories. The game is grey and green, and every theme adds a touch of its own colour.

| Category | Themes |
|---|---|
| **Mixed Hits** | Songs Everyone Knows, One-Hit Wonders, TikTok Viral Songs, Love Songs, Wedding Dance Floor, Road Trip |
| **Lekker Afrikaans** | Afrikaans hits from the 2000s, 2010s and 2020s |
| **Decades** | 70s, 80s, 90s, 2000s, 2010s and 2020s hits |
| **Movies & TV** | Guess the Movie, Guess the Cartoon, Guess the TV Show, Disney Songs |
| **Genres** | Rap & Hip Hop, Rock Classics, Dance & EDM, Country |
| **By Artist** | 26 artists, from ABBA and The Beatles to Taylor Swift and The Weeknd |

A theme shows up once its folder has songs in it.

<br>

---

## 🛠 Resolutions

Problems we ran into while building and testing it, and how each was fixed.

| Problem | Fix |
|---|---|
| Chrome downloaded the whole 1 GB APK, then said **failed** | A Chrome bug (since Chrome 150) in its safety check for APK files leaves big APK downloads stuck as a hidden `.pending-` file. The file itself was fine. The app now comes in a zip, which Chrome finishes normally; extract it and tap the APK. |
| The quiz didn't appear on the car screen | Android Auto hides apps that aren't from the Play Store. Turn on **Unknown sources** in Android Auto's developer settings ([steps above](#-in-the-car)). If it's still missing, check **Android Auto settings › Customise launcher**. |
| The car screen stayed on a setup page | Android Auto's first-time **Welcome** screen on the phone was still waiting. Open Android Auto on the phone once and tap **Continue**. |
| The PC couldn't install the app or copy songs ("unauthorized") | The phone hadn't trusted the PC yet. Unlock it, tick **Always allow from this computer** on the **Allow USB debugging?** prompt, then tap **Allow**. If no prompt shows, re-plug the cable. |
| Songs copied over USB debugging (adb) didn't show in the game | Files sent that way belong to the USB connection, not the app. The install script now makes them readable. Songs copied with normal **File transfer** work as they are (tested). |
| Some songs with very long names wouldn't copy | Windows' 260-character path limit. The script sends those through a short temporary copy. |
| All the music came to 25.7 GB, too big for the phone | The phone now gets at most **50 songs per theme** (a theme with room for all its songs, like the Lekker Afrikaans ones, keeps every one), re-encoded as 20 kbps mono Opus, with talking and silence cut out. That's about **1 GB** for about 1,900 songs. The PC keeps every original. |
| The copy to the phone stopped partway | The adb connection stalled during a long copy. The script now restarts it and carries on; running it again also skips songs already on the phone. |
| Old songs stayed on the phone after the song list changed | The removal step lost its quote marks on the way to the phone, so names with spaces weren't deleted. It now runs as a small script on the phone. |
| Messy song names, like "Artist - Title (Official 4K Video)" | The game reads each song's title, artist and album tags and recognises artists it knows. It also leaves out hour-long mixes, vlogs and quiz videos. |
| The car menu took about 9 seconds to open, and taps lagged | The app re-read its whole song list on every refresh. It now reads it once and keeps it in memory, so each tap takes about 50 ms. |
| Android Auto turned all the car buttons white, so player colours disappeared | Each player also has a letter badge (**B**lue, **R**ed, …), and the scoreboard picture shows their colour. |
| Android Auto doesn't allow custom car layouts | The scoreboard is drawn as the "album art" picture, with big score tiles, the round and the winner. |
| The app icon had odd square edges | It's now an Android adaptive icon, so the phone and the car shape it cleanly. |
| The first snippet didn't start by itself | It now plays as soon as the round intro ends. |
| Two players could both claim the same answer | Each answer can only go to one player: whoever got it first. |
| The image generator made collages instead of single images | One prompt per message, with every prompt standing on its own, fixed it. |

No Android or Android Auto updates were needed on the test phone (Samsung Galaxy A25).

<div align="center">
<br>
<img src=".github/assets/lekker.png" alt="Lekker, the record mascot" width="120">
<br>
<sub>Lekker Song Quiz by <b>LKR Games</b></sub>
</div>
