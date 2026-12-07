# Xtune360 - developer notes

How Xtune360 is built, how it works inside, and how it is tested. For installing and using it, see the [README](../README.md).

## Building

You need **Visual Studio 2010 + the Xbox 360 SDK** (2.0.21256 is the usual homebrew version, and isn't included here) and **xkelib** (the community kernel import library). Put the `xkelib` folder (containing `xkelib.lib`) next to `Xtune360.sln`. A folder one level up, or the `XKELIB_DIR` environment variable, also works.

Open `Xtune360.sln` and build **Release | Xbox 360**. The projects live in `projects\Plugin` and `projects\App`; output goes to the toolset's default folder, `Release\` inside each project folder:

- `projects\Plugin\Release\Xtune360.xex`: the plugin. It exports ordinals 1–8 (see `projects\Plugin\Xtune360.def`) for the app. The linker's intermediate file is called `Xtune360.exe` even though it's a DLL; that's expected.
- `projects\App\Release\Xtune360App.xex`: the app. **Copy it to the console as `default.xex`.** It includes BearSSL, compiled as C with the platform defines set in the project.

**Then run `make_rgh.bat`** (put `xextool.exe` next to it). It copies the plugin as built: RGH/JTAG loads devkit-format plugins, and other DashLaunch plugins ship that way. It converts the app to retail + unencrypted and renames it to `default.xex`, then puts everything ready to copy in `rgh\` next to the `.sln`. The linker warning LNK4070 about `/OUT:Xtune360.dll` is harmless.

The plugin is built as a **system DLL** at base address `0x91880000`, set only in `projects\Plugin\xex.xml`, the same way other DashLaunch plugins such as Lightshow and RPC360 are built. Don't also set a linker base address, because ImageXex then fails with IM1038. DashLaunch plugins have to be system DLLs: the SDK's default puts DLLs in the game-DLL region, which is cleared whenever a game starts. Each plugin needs its own address range. Ours is `0x91880000–0x919A0000`, just below XNotifyTweaks (`0x91AC0000`) and xLume (`0x91B00000`). If another plugin ever occupies that range, pick a free gap and change it in `xex.xml`.

If the plugin doesn't start, the app says so on its Now Playing screen; check the `launch.ini` entry and the plugin's path.

The projects deliberately keep the Xbox 360 toolset's default output names and folders, because the toolset ignores some overrides and the XEX step then can't find its input. If a project file still gives your VS/XDK trouble, regenerate both with `python tools/gen_projects.py`, or create new *Xbox 360 Application* / *Dynamic Library* projects. The generator script lists exactly which files and libraries each one needs.

## How it works

```
 boot ─► DashLaunch loads Xtune360.xex (system plugin, survives title switches)
          ├─ main thread ── hotkeys, title switches, dock state, toasts, app requests
          ├─ audio thread ─ Player ─► minimp3 / stb_vorbis / dr_flac / WAV ─► 48 kHz resampler ─► kernel audio driver (own client)
          └─ dock       ── drawn inside each present (xboxkrnl!VdSwap detour)
                 ▲ exports (ordinals 1-8): state, commands, play queue, reload config, audio tap (visualizer)
 Aurora ─► default.xex (the app) ── software-rendered UI ─► one D3D textured quad
                 └─ worker thread ── library scan, pre-shrunk art, HTTPS lookups ─► Hdd:\Xtune360\cache
```

- **Dock overlay:** every title presents frames through the kernel's `VdSwap`, which the plugin detours. It reads the front buffer's descriptor (CPU address, size, tiling, format, byte order) and writes the dock pixels straight into that buffer. Nothing is game-specific. All drawing happens inside the present call, on the title's own render thread, because on the console the plugin's own threads only get CPU every 15-30 ms while a dashboard runs. If the GPU has already written the frame (the dock pixels drawn there last time are gone), the dock is drawn before the real `VdSwap` queues the flip. Frames the GPU finishes later are waited for during the next present (`HoldDashboardMs`, `HoldGameMs`) and get the dock the moment they land: their flip is already queued, but a bottom-anchored dock is scanned out last, which leaves time. This code never takes a lock, allocates or uses a kernel handle, because the render thread can be killed mid-frame when the title exits. The dock waits 3 seconds and 60 stable frames after a title switch before drawing.
- **Audio:** the plugin does not use XAudio2. XAudio2 is one engine per process, and a second copy inside a running title collides with the title's own. Instead the plugin registers as its own client of the kernel's audio render driver (`XAudioRegisterRenderDriverClient`), the layer XAudio2 itself sits on, which mixes several clients. A decoder thread resamples to 48 kHz into a lock-free ring buffer. The driver's callback only copies 256-sample frames out of it. The client is registered once per boot and never torn down on title switches; a switch only pauses decoding so the music file can be closed. A watchdog re-registers if the kernel stops calling back.
- **Visualizer:** the driver callback copies the front-left/right channels of every frame it submits into a 4096-frame ring (integer copies only, like the rest of the callback). The app reads the newest 2048 frames through ordinal 8 once per frame, undoes the volume curve, and runs a 2048-point FFT itself (`src/app/Spectrum.cpp`): Hann window, 256 log-spaced bins from 32 Hz to 16 kHz, +3 dB/octave tilt, automatic gain on the loudest bin, attack/release smoothing and falling peaks. `src/app/Visualizer.cpp` draws the styles. On that page only the visualizer's own rectangle is redrawn and uploaded each frame (`AppUi::DirtyRows`). Ordinal 8 is optional: an older plugin without it gets a "please update the plugin" message rather than a refusal.
- **App ↔ plugin:** the app runs in the same address space as the plugin. It finds `Xtune360.xex` with `XexGetModuleHandle` and calls its exported functions. Before calling anything it checks that the API versions match.
- **HTTPS on a 360:** the app uses BearSSL with TLS 1.2. It trusts the Mozilla root certificates loaded from `cacert.pem` at runtime, so you can update that file without rebuilding when root certificates change. Sockets use `XNET_STARTUP_BYPASS_SECURITY` plus the insecure-socket option, the standard approach for RGH homebrew.
- **Console clock:** if the console clock is unset, certificate dates are checked against the build date.

## Translations

All user-facing text lives in **`tools/i18n/strings.py`**: one line per string, with columns for English, Spanish, French, German, Italian, Portuguese (Brazil) and Russian. Plurals list (one, other) per language, plus (one, few, many) for Russian. After editing, run:

```sh
python3 tools/i18n/make_strings.py
```

This regenerates `src/core/Strings.inc` and checks that every translation keeps the same placeholders (`%s`, `%u`, `%d`) in the same order as English. Every non-ASCII character is written as an escape, so VS2010 compiles the file the same on any Windows code page. Code uses `T(S_ID)`, `Tf(S_ID, ...)` (printf-style), `Plural(S_ID_ONE, n)`, and `FormatCount` / `FormatDecimal` for the language's digit grouping and decimal comma (`src/core/Lang.h`).

The language comes from `[General] Language` in `config.ini`. `auto` maps the console's `XGetLanguage()` value to one of the seven languages, with English as the fallback. The plugin re-applies it when the app saves settings.

**Adding a language:**
1. Add a column to every entry in `strings.py` and to `LANGS`.
2. Add the language to the `Language` enum and the code/name tables in `src/core/Lang.cpp`, plus its plural rule and its `XC_LANGUAGE_*` mapping.
3. If it needs letters outside Latin-1 or Cyrillic, add their code points to `CODEPOINTS` in `tools/fontgen/make_font.py`. Then regenerate both fonts:

   ```sh
   python3 tools/fontgen/make_font.py src/core/FontData.h dock
   python3 tools/fontgen/make_font.py src/app/AppFontData.h app
   ```

   Keep the dock font small, because it stays in system memory during games.
4. Run `XT_LANG=<code> ./preview ui ~/Music out/` and check every screen for clipped text.

## Repository layout

| Path | What |
|---|---|
| `src/core/` | Portable C++03: decoders, tags, art cache, library, player, dock rasterizer, framebuffer compositor, config read/write |
| `src/net/` | HTTP/1.1 + TLS client, trust store, JSON parser, metadata fetcher (iTunes, MusicBrainz, CAA) |
| `src/app/` | App UI (all four screens), library index, plugin bridge interface |
| `src/xbox/` | Plugin: entry/main loop, kernel audio-driver output, hotkeys, `VdSwap` hook, kernel exports, app API |
| `src/xbox/app/` | App shell: D3D presenter, controller input, XNet sockets/DNS, plugin bridge |
| `third_party/` | minimp3, stb_vorbis, stb_image, dr_flac, BearSSL |
| `projects/` | Visual Studio 2010 projects (generated by `tools/gen_projects.py`) |
| `config/` | `config.ini` (commented) and `cacert.pem` (Mozilla CA bundle) |
| `tools/preview/` | PC test harness: decode, tags, player, dock, **full app UI with scripted button presses**, live lookups |
| `tools/fontgen/`, `tools/gen_projects.py` | Font baking and project generation |
| `tools/i18n/` | All UI text in seven languages (`strings.py`) and the generator for `src/core/Strings.inc` |

## Testing

The portable code (everything except `src/xbox/`) was built and run on x86-64 **and on big-endian PowerPC under QEMU** (the 360's byte order):

- **Decoding:** all formats decode identically on both CPUs.
- **Audio path:** the plugin's decoder thread → 48 kHz resampler → ring buffer → driver-frame path ran against a simulated driver pulling 256-sample frames: no underruns, correct pitch from 22.05/32/44.1 kHz sources, about 78 dB signal-to-noise on a test tone.
- **Dock:** renders and composites byte-identically into a simulated tiled 2:10:10:10 front buffer.
- **App UI:** driven by scripted controller presses on both CPUs; the screens match pixel for pixel.
- **HTTPS against the real services:** TLS validates Apple's real certificate chain using the shipped `cacert.pem`, and rejects an untrusted chain. Redirects work across 3 hosts (Cover Art Archive → archive.org).
- **End-to-end lookups:** cover and tag lookups found 6/6 on the test library, on both x86 and big-endian PowerPC. Results reach the plugin side with no image decoding: 0.01 ms per track change versus 2.75 ms when decoding embedded art.
- **Robustness:** chunked responses, relative redirects, truncated replies, refused connections, and JSON fuzzing with 20,000 corrupted documents. All of it, including the worker thread and TLS, is clean under AddressSanitizer + UBSan.

The `src/xbox/` code (plugin and app shells) is syntax-checked against stand-in headers on the PC and has been run on an RGH console with Aurora (dashboard, app, games, title switches). When something misbehaves on a console, check:

| Check | If it fails |
|---|---|
| Music plays; the dock appears | Colours or placement look wrong: fixes are in `config.ini` (`SwapRedBlue`, `ByteSwap`, `Position`). |
| The app's Now Playing shows the plugin as "not running" | Make sure the plugin file is named `Xtune360.xex` and is listed in `launch.ini`. |
| Get Info says "could not connect" | Check the console's network connection (Aurora's network page). DNS uses `XNetDnsLookup`. |
| Get Info says "certificate expired or clock is wrong" | Set the console clock, e.g. with Aurora's NTP sync. |
| Get Info says "certificate not trusted" | Replace `Hdd:\Xtune360\cacert.pem` with a current Mozilla bundle (curl.se/ca/cacert.pem). |
| Anything crashes or freezes | Set `DebugLogFile = Hdd:\Xtune360\log.txt` under `[Advanced]` in `config.ini`, reproduce it, and send that file. To find which part is responsible, set `PluginAudio = 0` or `OverlayHook = 0` and restart the console. |

## PC preview tool

```sh
cd tools/preview && make
./preview ui ~/Music out/ fetch     # drive the real app UI, save a PNG per screen, run live lookups
XT_LANG=ru ./preview ui ~/Music out/  # same, in another language (en es fr de it pt ru)
./preview dock song.mp3 out/        # dock renders + simulated 360 front buffer
./preview play ~/Music 60 out.wav 10
./preview decode song.flac out.wav
make ppc                            # big-endian PowerPC build for qemu-ppc
```


## Online lookups and gameplay (details)

Lookups never run while you're playing a game:

- **Where lookups run:** all network code, TLS and JSON parsing live **only in the app**, which is a separate title. When you launch a game the app closes, and its threads, sockets and memory go with it. The plugin has no network code at all.
- **No decoding in games:** the app saves each cover twice. One copy is full size, for its own Now Playing screen. The other is pre-shrunk to 80×80 raw pixels (`.dock`) for the plugin. During a game, a track change only reads a 25 KB file, with no JPEG decoding. The app also pre-shrinks art that's already embedded in your files or sitting in album folders.
- **Cost in games:** the plugin's work during gameplay is the same as before, plus one small file read per song.
- **Lookups are polite and run once:** they respect the services' rate limits (iTunes about 20/min, MusicBrainz 1/s). Results are saved to `Hdd:\Xtune360\cache`, and misses are remembered for 30 days, so each album is only looked up once.

Covers are matched by artist + album. Tags for untagged files are matched by artist + title guessed from the file name, preferring the original studio album over compilations, live albums and remixes. In testing against the live services, Dreams → *Rumours*, Billie Jean → *Thriller*, Smells Like Teen Spirit → *Nevermind*, Bohemian Rhapsody → *A Night at the Opera* and Get Lucky → *Random Access Memories*.

