# Aetheria Native Android

Aetheria Native Android is a mobile, tablet, and Samsung DeX cinema & local media player built with **Capacitor Android**, **Media3 ExoPlayer** (with **LibVLC** fallback), and **Rust (`aetheria-core`)**.

## Download & Install

Download the latest **`Aetheria.apk`** from the [Releases](../../releases) page and install it on Android (`arm64-v8a` / `armeabi-v7a`).

## Extensions

Aetheria ships clean without built-in scrapers. To add streaming sources, download **`Lyra.lyra`** from [lyra-shell](https://github.com/TonySuprm/lyra-shell/releases) and import it via **Settings → Extensions & Addons → Import `.lyra`**.

## Key Features

- **Hardware-Accelerated ExoPlayer + LibVLC Engine**: Smooth playback for 4K/x265/HDR/HDR10/Dolby Vision streams and local Storage Access Framework (`content://`) files, with automatic Picture-in-Picture (PiP) and Samsung DeX support.
- **Native Subtitle Characteristics & OpenSubtitles v3**: Preserves embedded subtitle fonts, colors, sizes, outlines, bitmap cues, and top/bottom positioning, plus configurable Typography & Sync controls.
- **Chapter Markers & Skip Intro / Outro**: Random-access Matroska (MKV/WebM) and MP4 chapter parsing with timeline chapter ticks, active chapter drawer, `SKIP INTRO` / `SKIP OUTRO` prompt, and optional auto-skip.
- **Local Files & Audio Library**: Matches local media and audio to posters, animated TMDB clearlogos, and cover art with persistent resume memory.

## License

Copyright © 2026 TonySupreme
