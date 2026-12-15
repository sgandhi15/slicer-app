# Slicer engineering notes

How Slicer works today, the choices behind it, and what is still open. Measurement commands and past numbers are in [BENCHMARKING.md](BENCHMARKING.md).

Slicer is a single-module Android app (minSdk 31, targetSdk 36) written in Kotlin with Jetpack Compose. Photos are re-encoded with MozJPEG 4.1.5 through JNI (`app/src/main/cpp`). Videos are re-encoded with Media3 Transformer. All processing happens on the device.

## Goals

The app is built for batches of hundreds of files. In order of priority:

1. A batch survives rotation, backgrounding and process death.
2. Cancelling or failing never leaves a half-written file where the user can see it.
3. One photo fits inside a predictable memory budget, whatever its size.
4. Large selections and result lists never block the UI.
5. Speed changes are backed by measurements.

## Batch flow

1. The user picks files (system picker, `image/*` and `video/*`) or a whole folder (tree URI; only its direct image and video children are listed).
2. `HomeViewModel` validates the selection off the main thread with four workers. Each file becomes a JPEG (MIME type, `.jpg`/`.jpeg` extension and an `FFD8` header), another image type, a video, or unsupported. A selection is capped at 400 files.
3. Pressing Start writes a batch row and one item row per file to Room (schema version 5) before any slow provider work begins. Read grants are then persisted for the individual files. Files inside a picked folder rely on the folder's grant.
4. `BatchWorker`, a foreground `CoroutineWorker` (`MEDIA_PROCESSING` on API 35+, `DATA_SYNC` below), claims items one at a time. It prepares each output in app-private storage, publishes it, and records the result and the batch totals in one transaction.
5. The UI only observes Room. Results are paged from Room into a `LazyColumn`, and the summary counts come from the batch row.

Item states: `Queued -> Processing -> Compressed | CopiedOriginal | Failed | Cancelled`.

## Photos

### JPEG

- MozJPEG decodes and encodes in one streaming pass (`jpeg_transcode.cpp`). Rows go straight from the decoder to the encoder in the source's own color space (YCbCr, RGB or grayscale). No full-size Android bitmap is allocated. Grayscale stays one-component.
- Encoder settings: `JCP_MAX_COMPRESSION`, progressive scans, trellis quantization (AC and DC), optimized Huffman tables, accurate integer DCT, and 4:2:0 subsampling for color images. Scan optimization is off because it roughly doubled encode time for under 1% smaller files.
- Quality presets are Small 55, Balanced 80 and Best 90. A custom value is also allowed.
- Optional size limit on the longest side: Full, 3000, 2048 or 1280 px. The decoder first scales by the largest n/8 factor that stays at or above the limit. A streaming bilinear pass, holding two rows at a time, then gives the exact size. The EXIF pixel sizes of resized photos are updated.
- When no resize is needed and the source already looks at least 10 quality points below the chosen quality, the file is copied rather than re-encoded.
- The original is copied unchanged when:
  - the output is not smaller;
  - the metadata cannot be copied safely;
  - memory is short;
  - the input is CMYK/YCCK or not 8-bit (no color conversion is guessed).
- Truncated or corrupt originals fail. They are never copied to the destination.

### Other images and copies

HEIC, PNG, WebP and other non-JPEG images are copied byte for byte.

### Metadata

- Copied segment by segment, without loading whole files: JFIF, EXIF, RGB ICC profiles, Photoshop/IPTC and comments. Unknown or offset-linked APP segments are dropped instead of being kept with stale offsets. The source APP14 (Adobe) segment is not carried over. The encoder's own APP14 segment is kept.
- Metadata is written to a size-limited sidecar file, checked, and then moved over the encoded file, so a failure cannot leave a half-rewritten output.
- If a photo has no capture date, one is added to EXIF. It comes from a date in the file name (for example WhatsApp names), or otherwise from the provider's last-modified time. This also applies to originals that were copied.

### Validation

A compressed file is accepted when:

- its JPEG markers are complete;
- its dimensions match;
- its entropy data ends with EOI;
- `jpeg_finish_decompress` and `jpeg_finish_compress` succeeded with warnings treated as errors.

It is not decoded a second time. A copied original must also pass a strict MozJPEG scanline decode. If the native library is unavailable, a memory-checked platform decode is used instead.

## Parallel compression

Look-ahead encoding (`EncodeAhead`) compresses upcoming JPEGs while the worker publishes the current item. The number of encoders is the smallest of:

- available native budget / 400 MiB, minus one share kept for an inline retry;
- the CPU count: the larger of half the cores, or the number of fast cores minus two;
- 6.

It is never less than 1 (`NativeEncodingMemoryPolicy.kt`). Each encode takes an equal share of the budget, split as encoders plus one. If a look-ahead result is anything other than `Compressed`, it is thrown away and the item is processed inline. Claiming, publishing and recording results stay strictly one at a time.

Look-ahead files live in `noBackupFilesDir/encode-ahead` and are deleted when the worker starts and stops.

## Memory

- The native budget is the available system memory minus a reserve of at least 256 MiB, or twice Android's low-memory threshold if that is larger.
- MozJPEG is built with allocation hooks (`codec_allocations.cpp`). Every codec allocation, including progressive buffers and trellis workspace, is charged to the budget, with a further 1 MiB kept for I/O bookkeeping. An allocation over the budget fails cleanly, and the original is kept.
- The Java side keeps a 64 MiB reserve and charges nothing per pixel. There is no megapixel cap. Admission is based on the budget alone.
- The budget limits codec allocations, not total process RSS.

## Video

- Media3 Transformer writes MP4.
  - It tries HEVC first and keeps HDR. If that fails, it falls back to H.264, tone-mapped to SDR when the source is HDR.
  - Samsung slow-motion clips are flattened.
- Target bitrate is pixels x fps x bits per pixel:
  - Small 0.045, Balanced 0.07, Best 0.11, times 1.5 for H.264.
  - fps is clamped to 1-60, and 30 is assumed when unknown.
  - The result is capped at 0.8x the source bitrate, with a 300 kbps floor.
- Resolution can be limited by the short side: Original, 1080 (default), 720 or 480. Videos are only scaled down.
- The original is copied instead when:
  - the video cannot be probed;
  - its bitrate is already at or below the target;
  - the result is not smaller;
  - the encoder silently produced a smaller frame than asked for;
  - every encoder fails.
- A capture date is added only when the MP4 has none. Free space of at least the input size plus 200 MiB is required.
- Videos run inline, one at a time. Look-ahead JPEG encodes can run while a video exports. Videos are not charged to the native memory budget.

## Output

- Default destination: `Pictures/Slicer/` through MediaStore. Rows stay `IS_PENDING=1` until fully written. The user can choose another folder instead (SAF tree URI).
- File names are `<name>-slicer-<batch token>-<position><ext>`. Compressed videos get `.mp4`. Originals are never modified.
- SAF has no pending state, so:
  - the intent to create a file is recorded in Room before the provider call;
  - after a crash, recovery deletes a file in the chosen folder matching that item's name (with or without a provider ` (n)` suffix).
  - A partial SAF file can still be briefly visible after process death. That is a platform limit.
- A batch stops if cleanup of an incomplete output cannot be confirmed. Such a file is never reused or overwritten.

## Retries and cancellation

- Provider and I/O failures marked retryable get at most three attempts per item, through new WorkManager requests delayed 10 s and then 20 s. `SecurityException` (lost permission) and validation failures are permanent.
- Cancel stops the queue. Native code checks for cancellation between rows, reads and codec progress steps. A stop by WorkManager cleans up the current item and queues it again.
- On startup, `SlicerApplication` reconciles unfinished batches with unique work, cleans abandoned temporary files and pending MediaStore rows, and fails items whose source grant was lost.
- Grants for finished source files are released. Destination and picked-folder grants are kept. The total budget for persisted grants is 480.

## Release build

- R8 and resource shrinking are on for release. `rules.keep` keeps the JNI entry points of `MozJpegNative`.
- A baseline profile (`app/src/main/baseline-prof.txt`) is generated by `BaselineProfileGenerator` in the `:benchmark` module.
- NEON is enabled for ARM, and libc++ is linked statically.
- Release signing reads a local properties file. The README explains how to set it up. Without it, `assembleRelease` produces an unsigned APK.

## Tests

- Unit tests (`app/src/test`): batch policy, memory policy, JPEG structure, metadata, telemetry.
- Host C++ tests (`app/src/test/cpp`): allocation scopes and a sanitizer audit of the transcoder.
- Instrumented tests (`app/src/androidTest`):
  - Room DAO, migrations and repository;
  - worker;
  - selection validation (400 URIs, four workers);
  - MozJPEG JNI (descriptors, cancellation, corrupt input, grayscale, CMYK, EXIF orientation);
  - metadata streaming;
  - output lifecycle;
  - an opt-in performance test.
- Macrobenchmarks (`:benchmark`): cold startup with 400 results and scrolling through 1,000 results.

## Open work

- Show the unsupported, inaccessible and over-cap counts that `HomeViewModel` already exposes. Only the folder over-cap notice is shown now.
- Retry only failures that are known to be transient.
- Copy grey ICC profiles. Today a grayscale JPEG with a grey ICC profile falls back to copying the original.
- Time video exports and look-ahead encodes in the per-item metrics.
- Run the instrumented and benchmark suites on several physical devices and keep the artifacts. Add tests for slow providers, full storage and low memory before setting regression thresholds.
- Stage sources locally if batches larger than 400 files are ever needed.
