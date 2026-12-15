# Slicer

Slicer is an Android app that makes photos and videos smaller. It works on the phone itself, writes new files, and never changes your originals.

## What it does

- Compresses JPEG photos with MozJPEG. You can pick a quality (Small, Balanced, Best or your own value).
- Can shrink photos to a maximum size: 3000, 2048 or 1280 pixels on the longest side.
- Compresses videos to MP4 (HEVC, or H.264 when HEVC is not available). You can lower the resolution to 1080p, 720p or 480p.
- Works on up to 400 files at a time. You can pick files or a whole folder.
- Compresses several photos at once on phones with enough memory and cores.
- Keeps photo details such as the date, camera info and color profile. Black and white photos stay black and white.
- Copies a file unchanged when compressing would not make it smaller. Other image types (PNG, HEIC, WebP) are copied as they are.
- Keeps working in the background. A batch picks up where it left off if the app is closed.
- Saves to `Pictures/Slicer` or to a folder you choose.

## Screenshots

| Start | Selected files | Settings | Compressing | Results |
|---|---|---|---|---|
| ![Start screen](docs/images/1-home.png) | ![Selected files](docs/images/2-selected.png) | ![Quality settings](docs/images/3-quality.png) | ![Compressing](docs/images/4-progress.png) | ![Results](docs/images/5-results.png) |

These are screenshots of the release build on an Android 16 emulator, using generated test images and a test video.

## Benchmarks

These numbers come from a debug test run on a Samsung SM-S931W (Galaxy S25) with Android 16, on 2026-08-01. That was before the current native pipeline and parallel compression, so they are an early reference, not a measure of this release. The test images were generated, not real photos.

| Test | Time | Peak Java heap | Peak native heap |
|---|---:|---:|---:|
| 100 small images | 7.04 s | 40.3 MB | 9.3 MB |
| 1,000 small images | 34.10 s | 50.5 MB | 9.3 MB |
| One 12 MP image | 7.61 s | 3.5 MB | 274.9 MB |
| One 24 MP image | 14.43 s | 3.0 MB | 347.9 MB |

The UI was tested with an optimized build on the same phone (median of five runs):

| Test | Result |
|---|---|
| Cold start with 400 results saved | 207.6 ms to first screen |
| Scrolling 1,000 results | 7.1 ms frame CPU time (p95) |

How these were measured, and how to run the tests yourself: [docs/BENCHMARKING.md](docs/BENCHMARKING.md).

## Install

1. Download `Slicer-1.0.apk` from the [latest release](https://github.com/sgandhi15/slicer-app/releases/latest).
2. Open it on your phone and allow installing from your browser or file manager when Android asks.

Slicer needs Android 12 or newer.

The APK is signed with a certificate whose SHA-256 fingerprint is:

```
F8:28:A3:E7:4A:B3:E0:7D:8B:5D:DD:99:6F:1B:55:22:5D:5B:22:16:9B:20:2D:38:38:98:DE:7F:1E:3C:61:B2
```

## Build from source

You need the Android SDK with NDK and CMake 3.22.1, plus JDK 21 (the one bundled with Android Studio works). The first build downloads the MozJPEG source, so it needs internet.

```bash
git clone https://github.com/sgandhi15/slicer-app.git
cd slicer-app
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/`.

`./gradlew assembleRelease` builds an unsigned release APK. To sign it, create a properties file with `storeFile`, `storePassword`, `keyAlias` and `keyPassword`. Then point to it with `slicer.signing.properties=/path/to/file` in `~/.gradle/gradle.properties`, or with the `SLICER_SIGNING_PROPERTIES` environment variable.

How the app works inside: [docs/ENGINEERING.md](docs/ENGINEERING.md).

## License

MIT. See [LICENSE](LICENSE). Slicer uses [MozJPEG](https://github.com/mozilla/mozjpeg), which has its own licenses.
