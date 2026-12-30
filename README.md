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
- **Kitsu Anime & Categorized Search (`v0.2.8`)**: Preinstalled Kitsu Anime addon out of the box with separated **TMDB Results** (Movies / Series) on top and **Kitsu Anime Results** (Movies / Series) below.
- **Dynamic Seasonal Anime & Full-Season Resolution (`v0.2.8`)**: Auto-refreshing **Anime This Season** carousel, full-season deep linking for Season 3+ entries (with Kitsu / Jikan / AniList episode fallback), arc-aware Torrentio resolution (fixing Monogatari S3+), and English-only Donghua titles & logos.
- **Local Files & Audio Library**: Matches local media and audio to posters, animated TMDB clearlogos, and cover art with persistent resume memory.

## License

Copyright © 2026 TonySupreme
