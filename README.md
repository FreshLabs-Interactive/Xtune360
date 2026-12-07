<p align="center">
  <img src="Aurora/banner.png" alt="Xtune360" width="630">
</p>

<p align="center">
  <b>Your own music, everywhere on your Xbox 360: on the dashboard and inside your games.</b><br>
  A background music player for RGH/JTAG consoles, with a floating "now playing" dock and a full-screen controller app.
</p>

<p align="center">
  <img src="docs/app_now_playing.png" alt="The Xtune360 app's Now Playing screen" width="760">
</p>

---

## Contents

- [What it is](#what-it-is)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Adding your music](#adding-your-music)
- [Using Xtune360](#using-xtune360)
  - [Controller shortcuts (anywhere)](#controller-shortcuts-anywhere)
  - [The dock](#the-dock)
  - [The app](#the-app)
  - [The visualizer](#the-visualizer)
  - [Get Info: online cover art and tags](#get-info-online-cover-art-and-tags)
- [Settings](#settings)
- [Languages](#languages)
- [Aurora artwork](#aurora-artwork)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Building from source](#building-from-source)
- [Credits and licenses](#credits-and-licenses)

---

## What it is

Xtune360 has two parts that work together:

| Part | File | What it does |
|---|---|---|
| **The plugin** | `Xtune360.xex` | Loaded by DashLaunch when the console boots, and always running. It plays your music in the background (on the dashboard and inside every game) and draws a small **floating dock** showing what's playing. |
| **The app** | `default.xex` | A full-screen app you open from Aurora, FreeStyle Dash or XeXMenu. Browse your library, choose what plays, change settings, and fetch **missing cover art and song info from the internet**. |

You don't need to keep the app open: once you've picked something to play, go back to the dashboard or start a game and the music carries on.

> **Modded consoles only.** Xtune360 is unofficial homebrew. It needs an RGH/JTAG console running DashLaunch and will not run on a retail console. Online lookups use the regular internet, not Xbox Live.

## Features

**Music playback**
- Plays **MP3, OGG Vorbis, FLAC** (up to 192 kHz / 32-bit) **and WAV** from USB drives or the internal hard drive.
- Plays on the dashboard **and in games**, mixed alongside the game's own sound.
- Shuffle, repeat (all / one / off), gapless playback, and `.m3u` playlists.
- **Remembers where you left off**: track, position, volume, shuffle and repeat survive a reboot.
- Starts playing automatically when the console boots (can be turned off).

**Floating dock**
- Shows cover art, a scrolling title, artist, album, progress, time, shuffle/repeat state and volume.
- Always visible on the dashboard by default; in games it slides in when the song changes, then hides.
- Three sizes (large, medium and small), six positions, adjustable opacity and eight accent colours.
- Toggle it any time with a controller shortcut.

**The app**
- **Library:** Artists → Albums → Songs, all songs, playlists, "Shuffle all", and shuffle-play any list.
- **Now Playing:** big cover art, seek, volume, shuffle and repeat.
- **Visualizer:** eleven animated styles of the music (spectrum bars, LED meter, mirror, oscilloscope, radial, mountains, ridges, starfield, bloom, silk, bubbles) in four colour schemes, with a full-screen mode.
- **Get Info:** finds missing album covers and tags for untagged songs online (iTunes Search, MusicBrainz and Cover Art Archive), over HTTPS.
- **Settings:** every option, applied instantly. No reboot needed.

**Seven languages**
- English, Español, Français, Deutsch, Italiano, Português and Русский, for the app, the dock and the pop-ups.
- Follows your console's language automatically, or pick one in **Settings → Language**.

**Built to stay out of your games' way**
- All internet access happens **only while the app is open**, never during a game.
- Cover art for the dock is pre-shrunk by the app, so the plugin never decodes images while you play.

<p align="center">
  <img src="docs/app_library_albums.png" alt="Library" width="400">
  <img src="docs/app_album.png" alt="Album view" width="400"><br>
  <img src="docs/app_get_info.png" alt="Get Info" width="400">
  <img src="docs/app_settings.png" alt="Settings" width="400">
</p>

## Requirements

- An **RGH or JTAG** Xbox 360.
- **DashLaunch** installed (it loads the plugin at boot).
- A dashboard or launcher to start the app: **Aurora**, FreeStyle Dash or XeXMenu.
- Your music in MP3, OGG, FLAC or WAV on a USB drive or the hard drive.
- *Optional:* an internet connection (wired or Wi-Fi) for Get Info. Xbox Live is **not** needed or used.

## Installation

Get the files from the [Releases](../../releases) page. A release contains:

```
Aurora_Covers    coverart for Aurora dash
Xtune360.xex     the plugin
default.xex      the app
config.ini       settings (with comments)
cacert.pem       certificates for secure (HTTPS) lookups
```

Copy them to the console using FTP (Aurora has a built-in FTP server) or a USB drive and a file manager.

### 1. Install the plugin

1. Copy `Xtune360.xex` to **`Hdd:\Plugins\`** (create the folder if needed).
2. Open DashLaunch's **`launch.ini`** (usually `Hdd:\launch.ini` or `Usb:\launch.ini`) and add the plugin under `[Plugins]`, using any free slot:

   ```ini
   [Plugins]
   plugin1 = Hdd:\Plugins\Xtune360.xex
   ```

   If `plugin1` is already used by another plugin, use `plugin2`, `plugin3`, and so on.

> Keep the file name **exactly** `Xtune360.xex`: the app finds the plugin by that name.

### 2. Install the app

1. Create a folder such as **`Hdd:\Xtune360\`**.
2. Copy `default.xex`, `config.ini` and `cacert.pem` into it.
3. In Aurora, make sure that folder is inside one of your content scan paths, then rescan. Xtune360 shows up with your other apps.

The first time the app runs, it copies `config.ini` and `cacert.pem` to **`Hdd:\Xtune360\`**. That folder is where your settings, saved state and downloaded artwork live from then on.

### 3. Reboot

Restart the console. A few seconds after the dashboard appears, your music starts playing and the dock appears (bottom right by default). If you haven't added music yet, see the next section.

## Adding your music

By default Xtune360 looks in these folders, including all subfolders:

```
Usb0:\Music
Usb1:\Music
Hdd:\Music
```

Just create a `Music` folder on a USB drive or the hard drive and copy your songs in. Any folder layout works. `Artist\Album\01 - Title.mp3` is a good habit.

- **Formats:** `.mp3`, `.ogg`, `.flac`, `.wav`, plus `.m3u` playlists.
- **Song info:** read from the files' tags (ID3v1/v2 and Vorbis comments). Untagged files are named from their path, for example `Artist - Title.mp3` or `Artist\Album\03 - Title.mp3`. Get Info can fill in the gaps.
- **Cover art:** taken from the art embedded in the file, or from a `cover.jpg`, `folder.jpg` or `front.jpg` in the album's folder, or from art Get Info downloaded.
- **Added new music?** Open the app and choose **Library → Rescan music folders**, or press the **LB + RB + X** shortcut from anywhere.
- **Other folders:** edit `Folders` in `Hdd:\Xtune360\config.ini` (separate several with `;`), then rescan.

Up to 5,000 songs are indexed by default (`MaxTracks` in `config.ini`).

## Using Xtune360

### Controller shortcuts (anywhere)

These work on the dashboard and **in any game**, from any connected controller. **Hold LB + RB**, then press:

| Button | Action |
|---|---|
| **Back** | Play / pause |
| **D-pad ← / →** | Previous / next song |
| **D-pad ↑ / ↓** | Volume up / down (hold to keep changing) |
| **LT / RT** | Seek back / forward 10 seconds |
| **Start** | Dock on / off (remembered separately for the dashboard and for games) |
| **Y** | Show a "now playing" pop-up |
| **Left stick click** | Shuffle on / off |
| **Right stick click** | Repeat mode: all → one → off |
| **X** | Rescan your music folders |

> Some games use LB + RB together. If a shortcut clashes with a game, you can turn shortcuts off in **Settings → Controller shortcuts**.

### The dock

<p align="center">
  <img src="docs/dock.png" alt="The floating dock" width="560">
</p>

The dock is the small panel that floats over the screen and shows what's playing: cover art, title, artist, album, a progress bar, the time, and the shuffle, repeat and volume state.

Each dock setting has three modes, set separately for the **dashboard** and for **games**:

| Mode | Behaviour |
|---|---|
| **Always** | Stays on screen. *Default on the dashboard.* |
| **Auto** | Slides in when the song changes or you use a shortcut, then hides after a few seconds (6 by default). *Default in games.* |
| **Off** | Never shown. "Now playing" pop-ups appear instead, if enabled. |

**Three sizes** (**Settings → Dock size**):

<p align="center">
  <img src="docs/dock_sizes.png" alt="Large, medium and small docks" width="420">
</p>

| Size | Shows |
|---|---|
| **Large** *(default)* | Cover art, title, artist and album, progress bar, time, shuffle/repeat and track number |
| **Medium** | Cover art, title, artist and album, progress bar and time |
| **Small** | A slim strip: cover art, title, artist and a thin progress line |

You can also change the position (bottom right, bottom left, bottom centre, top right, top left, top centre), opacity and accent colour. Bottom positions are recommended: they give the dock the most time to be drawn on every frame. While the dock is hidden, Xtune360 can show a small Xbox-style pop-up on song changes instead (**Settings → Now-playing pop-ups**).

When you start or quit a game, the music pauses for a moment (2.5 seconds by default) while the new title loads, then carries on from where it was.

### The app

Open **Xtune360** from your dashboard's app list. It has five sections; switch between them with **LB / RB**.

| Section | What it's for |
|---|---|
| **Now Playing** | Big cover art and the current song. Play/pause, seek, volume, shuffle and repeat. |
| **Visualizer** | The music, animated. See [The visualizer](#the-visualizer). |
| **Library** | **Shuffle all songs**, **Artists**, **Albums**, **Songs**, **Playlists**, and **Rescan music folders**. Pick an artist to see their albums, an album to see its songs, and press **A** on any song to play it, with the rest of that list queued after it (the app then jumps to Now Playing). |
| **Get Info** | Look up missing cover art and song info online (see below). |
| **Settings** | All dock and player options. Changes take effect immediately. |

**App controls**

| Button | Action |
|---|---|
| **LB / RB** | Switch section |
| **D-pad / left stick** | Move through lists. In Settings: **← / →** changes the selected option |
| **A** | Open / play / select. On Now Playing: play / pause |
| **B** | Go back |
| **X** | In Library: shuffle-play the list you're looking at. On Now Playing: shuffle on / off |
| **Y** | On Now Playing: repeat mode |
| **D-pad on Now Playing** | **← / →** seek, **↑ / ↓** volume |
| **D-pad ← / → in long lists** | Page up / page down |
| **On the Visualizer** | **← / →** style, **X** colours, **Y** full screen (**B** or **Y** to leave), **↑ / ↓** volume, **A** play / pause |
| **LT / RT** | Previous / next song (works in every section) |
| **Start** | Play / pause (works in every section) |
| **Back** | Exit the app. The music keeps playing. |

If the app says **"The Xtune360 player isn't running"**, the plugin isn't loaded. See [Troubleshooting](#troubleshooting).

### The visualizer

<p align="center">
  <img src="docs/visualizer.png" alt="The Visualizer page" width="760">
</p>

The **Visualizer** section draws the music as it plays. Press **← / →** to change the style and **X** to change the colours. Your choice is remembered.

<p align="center">
  <img src="docs/visualizer_styles.png" alt="The eleven visualizer styles" width="900">
</p>

| Style | What it shows |
|---|---|
| **Spectrum bars** | Classic frequency bars, bass on the left, with falling peak markers and a reflection |
| **LED meter** | The same as a retro segmented display |
| **Mirror** | Bars mirrored from the centre outwards, bass in the middle |
| **Oscilloscope** | The sound wave itself, with a glow |
| **Radial** | Bars all around the album cover, which glows with the bass |
| **Mountains** | A smooth filled spectrum, with a slower "echo" range behind it |
| **Ridges** | The last couple of seconds of spectrum as glowing ridge lines receding into the distance |
| **Starfield** | Flying through stars; the louder and bassier the music, the faster you go |
| **Bloom** | A slowly turning flower whose petals are the spectrum, with a softer echo around it and a heart that beats with the bass |
| **Silk** | Four translucent ribbons, one each for bass, low mids, high mids and treble, flowing faster when the music is busy |
| **Bubbles** | Bubbles rise from a glowing spectrum along the bottom: the louder a band, the more and bigger bubbles it releases |

**Colours:** *Accent* (your accent colour from Settings), *Rainbow*, *Fire* and *Ice*.

Press **Y** for **full screen**: the sidebar and button hints disappear, and the song and style show for a few seconds whenever they change. Press **Y** or **B** to go back.

The picture adjusts to the music's loudness by itself and isn't affected by the volume setting. The visualizer only runs while the app is open, so it costs your games nothing.

> The visualizer needs the plugin from the same release as the app. If it says the plugin needs updating, copy the new `Xtune360.xex` over the old one and restart the console.

### Get Info: online cover art and tags

Get Info looks up what's missing in your library:

- **Album covers:** searched by artist and album name on iTunes and the Cover Art Archive.
- **Song info for untagged files:** artist, title and album, found from the file name. Original studio albums are preferred over compilations, live versions and remixes.

To use it:

1. Make sure the console is connected to the internet.
2. Open the app and press **LB / RB** to go to **Get Info**.
3. Choose **Look up missing covers and tags now** and press **A**. Progress and results are shown on screen. You can keep using the app or stop the lookup at any time.

Notes:

- Lookups **only run while the app is open**. Nothing touches the network while you're in a game.
- Each album is only looked up once. Results are saved in `Hdd:\Xtune360\cache`, and things that weren't found are retried after 30 days (or immediately with **Retry items that weren't found before**).
- Options on the Get Info screen: look up automatically every time the app opens, choose sources (iTunes and/or MusicBrainz), the iTunes store country, and whether to also save a `cover.jpg` into each album folder.
- Downloaded art shows up in the app and in the dock. Your music files themselves are never modified.

## Settings

Almost everything can be changed from the app's **Settings** and **Get Info** screens, and changes apply right away. Everything is also stored in **`Hdd:\Xtune360\config.ini`**, a plain text file with comments that you can edit by hand (restart the console after hand edits).

The most useful options:

| Setting (`config.ini`) | Default | What it does |
|---|---|---|
| `[General] Language` | `auto` | `auto` (same as the console), `en`, `es`, `fr`, `de`, `it`, `pt` or `ru` |
| `[Music] Folders` | `Usb0:\Music;Usb1:\Music;Hdd:\Music` | Folders to scan, separated by `;` |
| `[Music] Volume` | `80` | Starting volume, 0–100 |
| `[Music] AutoPlay` | `1` | Start playing when the console boots |
| `[Music] ResumeLastSession` | `1` | Continue where you left off |
| `[Music] Shuffle` | `0` | Shuffle at startup |
| `[Dock] Dashboard` | `always` | Dock mode on the dashboard: `off`, `auto`, `always` |
| `[Dock] InGame` | `auto` | Dock mode in games |
| `[Dock] AutoHideSeconds` | `6` | How long the dock stays up in `auto` mode |
| `[Dock] Size` | `large` | `large`, `medium`, `small` |
| `[Dock] Position` | `bottom-right` | `bottom-right`, `bottom-left`, `bottom-center`, `top-right`, `top-left`, `top-center` |
| `[Dock] Opacity` | `100` | 100 = solid (fastest); lower = see-through |
| `[Dock] AccentColor` | `3DDC84` | Hex colour for highlights |
| `[Visualizer] Style` | `bars` | `bars`, `led`, `mirror`, `scope`, `radial`, `mountains`, `ridges`, `starfield`, `bloom`, `silk`, `bubbles` |
| `[Visualizer] Colors` | `accent` | `accent`, `rainbow`, `fire`, `ice` |
| `[Toasts] Enabled` | `1` | Pop-ups on song change while the dock is hidden |
| `[Controls] Enabled` | `1` | LB + RB controller shortcuts |
| `[Titles] PauseIn` | *(empty)* | Title IDs (hex, comma separated) where music pauses automatically, e.g. rhythm games |
| `[Titles] DockAlwaysIn` | *(empty)* | Title IDs where the dock is always shown, whatever `InGame` says |
| `[Advanced] TitleSwitchDelayMs` | `2500` | How long music pauses while a game or dashboard loads |
| `[Advanced] DebugLogFile` | *(empty)* | Troubleshooting log. Switched on and off from **Settings → Troubleshooting log**, which writes `Hdd:\Xtune360\log.txt` here |

Less common options (colour fixes for unusual games, anti-flicker timing, troubleshooting switches) are described in the comments inside `config.ini`.

## Languages

Xtune360 speaks **English, Spanish, French, German, Italian, Portuguese (Brazil) and Russian**. The app, the dock and the pop-ups all switch together.

- **Automatic (default):** Xtune360 uses your console's own language (*System Settings → Language* on the console). Languages Xtune360 doesn't have fall back to English.
- **Pick one yourself:** open the app, go to **Settings → Language**, and press **← / →**. The app changes immediately, and so do the dock and pop-ups.
- **By hand:** set `Language` under `[General]` in `config.ini` to `auto`, `en`, `es`, `fr`, `de`, `it`, `pt` or `ru`.

Song titles, artists and albums written in Cyrillic now display properly too, in every language.

Spotted a clumsy translation? Translations live in one file, [`tools/i18n/strings.py`](tools/i18n/strings.py). Corrections are very welcome as a pull request or an issue.

## Aurora artwork

Xtune360 comes with its own artwork for Aurora in [`Aurora/`](Aurora): a cover (900×600), background (1280×720), banner (420×96) and icon (64×64).

<p align="center">
  <img src="Aurora/cover.png" alt="Xtune360 cover art" width="600">
</p>

The easiest way to add it is [Aurora Asset Editor](https://github.com/XboxUnity/AuroraAssetEditor) on your PC:

1. Turn on Aurora's FTP server and connect to it from Aurora Asset Editor.
2. Pick **Xtune360** from your games list.
3. Load `cover.png`, `background.png`, `icon.png` and `banner.png` into their slots and save. The editor converts and uploads them.

## Troubleshooting

| Problem | What to try |
|---|---|
| **The app says the player isn't running** | Check that `Xtune360.xex` is in `Hdd:\Plugins\`, that the name is exactly `Xtune360.xex`, and that `launch.ini` points to it. Then reboot. |
| **No music plays** | Make sure your songs are in one of the [music folders](#adding-your-music) and in a supported format. Open the app and choose **Library → Rescan music folders**. Check that **Start playing when the console boots** is on, or press **LB + RB + Back** to start playback. |
| **The dock doesn't show** | Check the dock mode in **Settings** (dashboard and games are separate). Press **LB + RB + Start** to toggle it. In games the default is `auto`, so it only appears when the song changes. |
| **The dock flickers in a particular game** | Try a bottom position. You can also raise `HoldGameMs` in `config.ini` (for example to `10`). This may cost that game a little frame rate. |
| **The dock's colours look wrong in a game** | Set `SwapRedBlue = 1` (or `0`) under `[Dock]` in `config.ini`. |
| **Get Info says "could not connect"** | Check the console's network connection (Aurora's network settings). |
| **Get Info says the certificate expired or the clock is wrong** | Set the console's date and time, for example with Aurora's NTP time sync. |
| **Get Info says "certificate not trusted"** | Replace `Hdd:\Xtune360\cacert.pem` with a current copy from [curl.se/ca/cacert.pem](https://curl.se/ca/cacert.pem). |
| **A song shows the wrong cover or info** | Get Info matches by name. Tag the file properly (or put a `cover.jpg` in its folder), then rescan. |
| **Something crashes or freezes** | Turn on the log: open the app, go to **Settings → Troubleshooting log (log.txt)** and switch it **On**. Then reproduce the problem and attach `Hdd:\Xtune360\log.txt` to a [GitHub issue](../../issues). See [Sending a log](#sending-a-log). |

### Sending a log

When something goes wrong, a log lets us see what the player was doing. You don't need to edit any files:

1. Open the Xtune360 app and go to **Settings** (press **LB / RB**).
2. Scroll down to **Troubleshooting log (log.txt)** and press **→** to switch it **On**. The app saves the setting straight away, and the player starts writing `Hdd:\Xtune360\log.txt` immediately.
3. Exit the app and do whatever causes the problem: start the game, wait for the freeze, and so on. If the console froze, restart it; the log is kept.
4. Copy `Hdd:\Xtune360\log.txt` to your PC (Aurora's FTP or a USB drive) and attach it to a [GitHub issue](../../issues), with a short description of what happened.
5. Switch the log back **Off** in the same place when you're done.

The log only contains Xtune360's own activity (settings, which dashboard or game is running, music and dock status), nothing personal. It restarts itself when it reaches 1 MB, so leaving it on can't fill the drive.

If the problem stops the app from opening, you can switch the log on by hand: set `DebugLogFile = Hdd:\Xtune360\log.txt` under `[Advanced]` in `config.ini`. To narrow a problem down you can also set `PluginAudio = 0` (no music) or `OverlayHook = 0` (no dock) there and reboot.

## FAQ

**Does it slow down my games?**
The plugin's work in a game is decoding one music stream (a small fraction of one CPU core) and drawing the small dock. All network activity and image decoding happen in the app, which isn't running while you play. If the dock ever costs a game frame rate, try the **small** dock or set **Dock in games** to *Off*.

**Can I play music without the dock?**
Yes. Set the dock to *Off* for the dashboard and/or games. Pop-ups can still tell you what's playing.

**Will the game's own music play too?**
Yes, Xtune360 plays alongside the game's audio. Turn the game's music volume down in its own options. For games where you never want Xtune360 playing, such as rhythm games, add their title ID to `PauseIn`.

**Do I need Xbox Live?**
No. Get Info uses the normal internet. Keep modded consoles off Xbox Live.

**Does it change my music files?**
No. Downloaded covers and tags are stored separately in `Hdd:\Xtune360\cache`. The only optional exception is **Also save cover.jpg into album folders**, which adds an image file next to your music.

**Where are my settings stored?**
In `Hdd:\Xtune360\`: `config.ini` (settings), `state.txt` (what was playing and where), and `cache\` (downloaded art and info). Deleting that folder resets everything. The app recreates it on its next start.

## Limitations

- **Unsupported formats:** AAC/M4A, WMA and Opus. Convert them to MP3, OGG or FLAC.
- **Untagged files:** they're identified by file name only (no audio fingerprinting), so a file called `track01.mp3` can't be identified.
- **Music folders:** they can't be added from the controller yet. Edit `Folders` in `config.ini`.
- **Character set:** text covers Western European languages and Cyrillic. Other scripts (Japanese, Chinese, Korean, Greek, Arabic...) show as `?`.

## Building from source  (Source code to be released with v3.0)

You need Visual Studio 2010 with the Xbox 360 SDK, plus **xkelib**. Build `Xtune360.sln` as **Release | Xbox 360**, then run `make_rgh.bat` to get console-ready files in `rgh\`. Full build instructions, how it works inside, the repository layout and the PC test tools are in **[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)**.

## Credits and licenses

Xtune360 builds on these open-source libraries: minimp3 (CC0); stb_vorbis, stb_image and stb_image_write (public domain); dr_flac (public domain / MIT-0); and BearSSL (MIT). The Mozilla CA certificate bundle is MPL 2.0, and the DejaVu fonts use the Bitstream Vera license.

Cover art and song information come from the [iTunes Search API](https://performance-partners.apple.com/search-api), [MusicBrainz](https://musicbrainz.org) and the [Cover Art Archive](https://coverartarchive.org). They're fetched for displaying your personal library; check those services' terms before redistributing anything.

Xtune360 is an unofficial homebrew project. It is not affiliated with or endorsed by Microsoft. "Xbox" and "Xbox 360" are trademarks of Microsoft Corporation.
