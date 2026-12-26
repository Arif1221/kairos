<div align="center">

<img src="docs/store/icon-512.png" width="112" alt="Kairos app icon" />

# Kairos

**An offline music player for Android with time-synced lyrics, hi-res and bit-perfect audio, and a design that follows your album art.**

[![Latest release](https://img.shields.io/github/v/release/Arif1221/kairos?label=release&color=8B6CFF)](https://github.com/Arif1221/kairos/releases/latest)
[![Build](https://img.shields.io/github/actions/workflow/status/Arif1221/kairos/build.yml?branch=main)](https://github.com/Arif1221/kairos/actions/workflows/build.yml)
[![Android 9+](https://img.shields.io/badge/Android-9%2B-3DDC84?logo=android&logoColor=white)](#requirements)
[![License: Apache 2.0 with credit](https://img.shields.io/badge/license-Apache%202.0%20%2B%20credit-blue)](LICENSE)

[Website](https://kairos-music.vercel.app) · [Download the APK](https://github.com/Arif1221/kairos/releases/latest) · [Report a bug](https://github.com/Arif1221/kairos/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/Arif1221/kairos/issues/new?template=feature_request.yml)

</div>

Kairos plays the music already on your phone: MP3, FLAC, M4A/AAC, OGG, Opus and WAV. No account, no ads, no tracking. The only network use is optional lyrics fetching from [LRCLIB](https://lrclib.net), off until you turn it on. It is built with Jetpack Compose and Media3 (ExoPlayer).

<p align="center">
  <img src="docs/screenshots/home.webp" width="23%" alt="Home: greeting, smart playlists and a Continue listening card" />
  <img src="docs/screenshots/player.webp" width="23%" alt="Now playing: album art, format chip (M4A 16-bit / 44.1 kHz) and waveform seek bar" />
  <img src="docs/screenshots/library.webp" width="23%" alt="Library: 2,071 songs with A–Z index, shuffle and sort" />
  <img src="docs/screenshots/settings.webp" width="23%" alt="Settings: theme, colour from album art, blurred background and lyrics options" />
</p>

## Features

**Lyrics**
- Time-synced lyrics with a karaoke-style fill that moves line by line, start to finish
- Reads lyrics embedded in the file (MP3 `USLT`/`SYLT`, FLAC Vorbis comments, M4A `©lyr`) and `.lrc` files next to your songs
- Word-level timestamps, `[offset]` tags, and a per-song timing fix in 0.1 s steps
- Tap a line to jump there
- Fetch missing lyrics from LRCLIB (synced or plain, your pick), keep them in the app, or save them as `.lrc` next to the song
- Share one or several lines as an image card in the album's colours

**Sound**
- Hi-res output (32-bit float) and bit-perfect USB output on Android 14+
- 10-band equalizer, bass boost and virtualizer
- ReplayGain (track and album), gapless playback
- Sleep timer that can fade out or stop at the end of the song

**Library**
- Songs, albums, artists and genres, with an A–Z fast scroller
- Songs with several artists ("A feat. B") show under each of them
- Choose which folders to scan; skip short clips
- Playlists, favourites, and auto playlists: Most played, On repeat, Recently added, Forgotten gems, genre mixes and more
- Listening stats: time listened, top songs and artists, streaks, and a year-in-review story
- Song radio and Smart Shuffle built from what you play together, with artists and albums spread out
- Drag to reorder the queue; shake to reshuffle what's coming up
- Backup and restore of favourites, playlists, history and settings to one file

**Design**
- The whole app takes its accent colour from the cover that is playing
- One player surface: swipe the mini player up into the full player and back down
- Swipe the cover to change song; swipe rows to play next or remove
- A living background: the album art drifts and breathes behind every screen while music plays
- Vinyl mode for the player, an edge glow with each new song, and a "Kairos moment" when the chorus hits
- Light, dark and pure-black themes

## Download

Get the latest APK from [Releases](https://github.com/Arif1221/kairos/releases/latest). Play Store listing coming soon.

### Requirements
Android 9 (API 28) or newer. Bit-perfect USB output needs Android 14.

## Privacy

Kairos does not collect, send or share any data. If you turn on *Fetch lyrics online*, it sends a song's title, artist, album and length to lrclib.net to find its lyrics, and nothing else. Your library, playlists and listening history stay in the app's private storage on your phone. Read the full [privacy policy](PRIVACY.md).

## Build from source

You need Android Studio Ladybug (2024.2) or newer, or JDK 17 and the Android SDK.

```bash
git clone https://github.com/Arif1221/kairos.git
cd kairos
./gradlew assembleDebug          # debug APK in app/build/outputs/apk/debug/
./gradlew testReleaseUnitTest    # unit tests (lyrics parser)
```

Release builds are signed in CI with a key stored in GitHub secrets. Local release builds without that key are signed with your debug key, so they install on your own phone.

## How it is built

| Part | What it uses |
|---|---|
| UI | Jetpack Compose, Material 3, one `MainViewModel` exposing `StateFlow`s |
| Playback | Media3 ExoPlayer in a `MediaSessionService` (notification, lock screen, headset buttons) |
| Library | MediaStore scan into Room; settings in DataStore |
| Lyrics | A tag reader and LRC parser in plain Java, with no Android imports, so they run in unit tests |
| Colour | Palette API: the accent is the colour that covers the most of the cover |
| Audio | `DynamicsProcessing` EQ, float output, `AudioManager` mixer attributes for bit-perfect USB |

```
app/src/main/java/com/skarif/kairos/
├── ui/          screens, player layer, theme, motion tokens, components
├── playback/    PlaybackService, PlayerConnection, AudioEffects, BitPerfect
├── data/        Room database, MediaScanner, SettingsStore, Lyrics and Artwork repositories
└── lyrics/      TagReader and LrcParser (pure Java)
```

## Developer

<img src="docs/developer.jpg" width="96" align="left" alt="SK Arif Hossain" />

**SK Arif Hossain** builds Kairos on his own: design, code and releases. B.Tech IT student from West Bengal, India.

[Instagram](https://www.instagram.com/seeking.starlight) · [GitHub](https://github.com/Arif1221) · [LinkedIn](https://www.linkedin.com/in/skarifhossain-it)

<br clear="left" />

## Contributing

Bug reports, ideas and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. For security issues, see [SECURITY.md](SECURITY.md).

## Credits

Kairos is built with these, and thanks everyone behind them:

| Project | By | Licence |
|---|---|---|
| [Kotlin](https://kotlinlang.org) and kotlinx.coroutines | JetBrains | Apache 2.0 |
| [Jetpack Compose](https://developer.android.com/jetpack/compose), Material 3, AndroidX (Core, Activity, Lifecycle, Navigation) | Google, Android Open Source Project | Apache 2.0 |
| [Media3](https://developer.android.com/media/media3): ExoPlayer and MediaSession | Google, Android Open Source Project | Apache 2.0 |
| Room, DataStore, Palette | Google, Android Open Source Project | Apache 2.0 |
| [Guava](https://github.com/google/guava) | Google | Apache 2.0 |
| [Urbanist](https://github.com/coreyhu/Urbanist) font | Corey Hu | SIL OFL 1.1 |
| [LRCLIB](https://lrclib.net) lyrics | LRCLIB | Free public API |

The same list is in the app under Settings > Credits.

## License

Copyright © 2026 SK Arif Hossain. Kairos is under the [Apache License 2.0](LICENSE): **use it, change it, ship it, but credit it.** Anything you distribute that uses this code must keep the [NOTICE](NOTICE) file and credit "Kairos by SK Arif Hossain" where your app lists its credits. The names "Kairos" and "Kairos Online" and the icon are not part of the licence: give your version its own.

Versions 0.9.2 and earlier were released under GPL-3.0.

The Urbanist font is under the [SIL Open Font License](app/src/main/assets/licenses/urbanist-OFL.txt).
