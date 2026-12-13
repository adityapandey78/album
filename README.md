# Album

A fast, offline gallery app for Android, built with Kotlin and Jetpack Compose.

People, places, things, search, clean up and an encrypted safe, all worked out on the phone. Your photos never leave it: the app's only network calls are the update check and an optional one-time model download, both from this repo's Releases and both started by you.

[![Latest release](https://img.shields.io/github/v/release/adityapandey78/album?label=release)](https://github.com/adityapandey78/album/releases/latest)
![Android 13+](https://img.shields.io/badge/Android-13%2B-3ddc84)
![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7f52ff)

**Version history:** see [CHANGELOG.md](CHANGELOG.md).

## Contents

- [What it does](#what-it-does)
- [Install](#install)
- [Developer view](#developer-view): stack, architecture, interesting problems, build and test
- [FDE view](#fde-view): deploying, updating, supporting and troubleshooting it on real phones
- [Credits and licences](#credits-and-licences)

## What it does

| Area | Highlights |
|---|---|
| Library | Timeline with pinch zoom (3 to 7 columns, then months), Grid, Justified or Mosaic layouts, fast scroller with date bubble, drag and swipe to select, calendar and Jump to a date |
| Viewer | Deep zoom on 50 MP photos, video with Media3, motion photos, RAW (DNG), panoramas and 360 photos, lossless rotate, text selection, QR codes and links, document straightening, slideshow |
| Organise | Albums, album groups, collections (one photo in many albums, no copies), favourites, 30-day trash with Undo, edit date, time and place, Share as ZIP, share without location |
| Smart | People and pets (on-device face recognition), places (offline reverse geocoding and an offline world map), things (labels), text in photos, and optional describe-it search ("dog on a beach") |
| For you | Memories, On this day, trips and year recaps, home-screen widgets |
| Clean up | Exact copies and near copies (PDQ hash), similar shots with a best-shot pick, blurry, too dark or bright, old screenshots, WhatsApp, big videos, storage page |
| Privacy | Private safe (AES-256-GCM, fingerprint or screen lock), ID cards bucket, privacy PIN, hidden people and albums, app disguise (Calculator, Notes, Clock, ...) |
| Backup | Incremental local backup to an SD card, USB drive or folder; never deletes on the drive |
| Look | Light, Dark (true black) or Dim, six accents, three looks, five fonts, a Design lab to try bar, message and transition styles |

## Install

Get the latest APK from **[Releases](https://github.com/adityapandey78/album/releases/latest)**: open it on the phone, tap the `.apk`, and allow "Install unknown apps" when asked.

After that, update from inside the app: **Settings → About → Updates → Check for updates**. Album downloads and checks the new version itself, then Android asks you to confirm.

Needs Android 13 or newer on a 64-bit ARM phone (`arm64-v8a`, which is nearly every phone sold since 2019).

---

## Developer view

### At a glance

| | |
|---|---|
| Language and UI | Kotlin, Jetpack Compose, Material 3 (custom design system on top) |
| Min / target SDK | 33 (Android 13) / 37 (Android 17) |
| Build | Gradle 9.8, AGP 9.4, KSP, R8 with resource shrinking, Baseline Profile |
| Storage | MediaStore for photos and videos; 9 Room databases for what Album works out or the user adds |
| Background work | WorkManager, promoted to a foreground job (`mediaProcessing`) for long passes |
| Images and video | Coil 3 (grid), Telephoto (tiled deep zoom), Media3 ExoPlayer |
| On-device ML | ML Kit (labels, text, faces, barcodes), LiteRT running YuNet, EdgeFace-S and Perception Encoder |
| Size | ~37,600 lines of Kotlin in 90 files; 58 JVM test classes, 10 on-device test classes |

### Architecture

One activity, no fragments, no ViewModels, no DI framework. `MainActivity` holds three tabs (Library, Collections, For you) and a saveable back stack of `Route`s (a sealed class) with predictive back. Screens are Compose functions that read process-wide state exposed as Flows.

```mermaid
flowchart LR
    MS[(MediaStore<br/>photos and videos)] -->|query + change observer| Media[Media.kt<br/>process-wide list]
    Media --> UI[Compose screens<br/>Timeline, Viewer, Collections, For you]
    Media --> Work[WorkManager passes<br/>SmartIndex, Faces, Embeddings, Cleanup]
    Work -->|ML Kit, LiteRT, PDQ, GeoNames| DBs[(Room DBs<br/>index, faces, people, pets,<br/>embeddings, cleanup)]
    DBs --> UI
    UI --> User[(User data DBs<br/>collections, backup, safe)]
    UI -->|MediaStore requests| MS
    Safe[Safe.kt<br/>encrypted files] --- Keystore[Android Keystore]
```

Rules the code follows:

- **MediaStore is the source of truth.** Album never keeps its own copy of the photo list; it re-queries on every MediaStore change. Moves, copies, trash and delete go through MediaStore requests, so Android's own confirmations and trash apply.
- **Derived data and user data live apart.** Index databases (labels, places, faces, vectors, clean-up measurements) can be rebuilt, so bumping a version constant (`INDEX_VERSION`, `FACE_INDEX_VERSION`, `CLEANUP_VERSION`, ...) re-scans the library instead of migrating. User data (collections, names, groups, edited dates, the safe) has its own databases with checked-in schemas (`app/schemas/`), no destructive migrations and no pruning.
- **Engines are plain Kotlin.** Search, clustering, PDQ, the geocoder, trips, the ZIP writer and the safe's file format take plain values, so they are unit tested on the JVM without Android.
- **Heavy work is resumable.** Indexing passes only pick up photos that are new, changed or analysed by an older version, so a pass killed by Android, a reboot or low battery carries on where it stopped.

### Interesting problems and how they were solved

- **Lossless rotate.** Rotating a JPEG patches only the 2-byte EXIF orientation value in place (read, verify, write, fsync) instead of re-saving the photo. Formats where that isn't safe (PNG's checksummed chunks, HEIC, WhatsApp JPEGs) get a rotated copy and the original stays untouched. See `Rotate.kt`.
- **Private safe file format.** Each file is AES-256-GCM in 64 KB chunks using the STREAM construction (the one Tink's streaming AEAD uses): a per-file key from HMAC-SHA256 of a random salt, a nonce of prefix + chunk index + last-chunk flag, so chunks can't be reordered, dropped or truncated. A 4 GB video streams through 64 KB of memory and a seek decrypts only the chunk it lands in. The safe key is wrapped by an Android Keystore key that needs fingerprint or screen lock on every use. See `Safe.kt`.
- **Privacy PIN that can't be brute forced off the phone.** The PIN goes through PBKDF2 (100,000 iterations) and then an HMAC whose key never leaves the Keystore, so every guess has to go through the phone's secure hardware. After a few wrong guesses each one waits longer (up to an hour), timed on the boot clock as well as the wall clock so changing the date doesn't skip the wait. See `PrivacyLock.kt`.
- **People without mixing up family.** YuNet finds faces and landmarks, EdgeFace-S turns each into an embedding, both on LiteRT on one CPU thread. Clustering thresholds were calibrated on real photos (`FaceEvalTest`, `tools/face_eval.py`: different people never above 0.39 cosine in 7,266 pairs) and use average linkage so one look-alike pair can't chain two people together. Precision comes first: unsure matches become "Same person?" questions. See `Clustering.kt`, `Faces.kt`.
- **Search.** A query is split into the longest phrases something recognises (a place, a month, a person, an album, a label). Filters narrow the results; every signal that can rank (label confidence, describe-it similarity, words found in the photo) is merged with reciprocal rank fusion (k = 60) into "Top matches". See `Search.kt`.
- **Duplicate detection.** Meta's PDQ perceptual hash, ported from the Java reference and tested to match it bit for bit, hashed in all 8 rotations so turned copies still match. Similar shots also need to be close in time, and groups have a maximum span so bursts don't chain. See `Pdq.kt`, `Cleanup.kt`.
- **Offline places.** GeoNames places of 500+ people, bucketed into a 1-degree grid so a lookup only measures a few hundred candidates. Photos without GPS borrow the place of a nearby GPS photo from the same day. See `Places.kt`, `tools/geonames.py`.
- **Surviving native decoder crashes.** Before decoding a photo for analysis, its id is written to prefs. If a native crash kills the process, the next pass finds the id and skips that photo instead of crashing forever. See `SmartIndex.kt`, `Embeddings.kt`.
- **Smooth 120/144 Hz scrolling.** A Baseline Profile pre-compiles the grid, viewer and startup paths; the grid uses MediaStore thumbnails with a Coil memory cache; gestures distinguish a resting thumb from a pinch. Frame timing is measured with Macrobenchmark (below).

### Project layout

```
app/src/main/java/com/aditya/album/   all app code, one flat package, one file per feature
app/src/test/                         JVM unit tests (engines, formats, parsers)
app/src/androidTest/                  on-device tests (Room DBs, gestures, safe stress test, face eval)
app/src/main/assets/                  bundled models (faces), GeoNames data, map data
app/schemas/                          Room schemas, kept in git for migrations
benchmark/                            Macrobenchmark scroll tests and the Baseline Profile generator
tools/                                Python scripts that build data and models (see below)
licenses/                             third-party licences, also shipped inside the APK
releases/                             every released APK
```

`tools/`: `geonames.py` (place data), `natural_earth.py` (offline map), `yunet_to_tflite.py` and `edgeface_to_tflite.py` (face models), `describe_convert.py` (describe-it model), `fonts.py`, `icons.py`, `app_icon.py` (launcher icons per accent and per disguise), `seed_library.py` and `scroll_jank.sh` (performance), `face_eval.py` and `face_reference.py` (face accuracy).

### Build

Needs Android Studio (for its SDK and bundled Java).

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

```bash
./gradlew :app:assembleRelease
```

Release signing reads `ALBUM_STORE_FILE` and `ALBUM_STORE_PASSWORD` from `~/.gradle/gradle.properties`. Without them the release APK is built unsigned (not installable) rather than silently signed with another key.

### Test

```bash
./gradlew :app:testDebugUnitTest
```

```bash
./gradlew :app:connectedDebugAndroidTest
```

The on-device tests need a phone or emulator running Android 17; they use espresso-core 3.7.0 because the version Compose pulls in breaks there.

### Performance

Scrolling needs a long timeline to measure, so seed the phone or emulator first (3,000 photos over two years, needs Pillow):

```bash
python3 tools/seed_library.py
```

Quick check, no build needed: open Album on Photos, then this flings the grid and drags the fast scroller with adb and prints Android's own frame stats (`dumpsys gfxinfo`). At 144 Hz a frame has 6.9 ms.

```bash
tools/scroll_jank.sh
```

Full benchmark: frame timing (P50/P90/P99, overrun, janky frames) for flinging, a first fling while MediaProvider still has to make thumbnails, and the fast scroller, on a release-like build. Results and a Perfetto trace per run land in `benchmark/build/outputs/connected_android_test_additional_output/`. Debug and release-signed builds can't be installed over each other, so uninstall Album first. The cold-thumbnail run deletes MediaProvider's thumbnail cache, which Android rebuilds by itself.

```bash
./gradlew :benchmark:connectedBenchmarkReleaseAndroidTest -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true
```

After changing startup, the grid or the viewer, regenerate the Baseline Profile and commit `app/src/release/generated/baselineProfiles/`:

```bash
./gradlew :app:generateBaselineProfile
```

On an emulator, compare before and after on the same setup only. Run it headless (`emulator -avd <AVD_NAME> -port 5560 -no-window`; `-port 5560` keeps it off 5554/5555, which a local Docker container may use), since macOS slows down a hidden emulator window, and give it 4 cores and the host GPU (`hw.cpu.ncore=4`, `-gpu host`).

---

## FDE view

How Album gets onto phones, stays updated, and gets supported when something goes wrong.

### Deployment model

| | |
|---|---|
| Channel | Sideloaded APK from GitHub Releases; not on Google Play |
| Devices | Android 13+ (minSdk 33), `arm64-v8a` only (each extra ABI would add ~11 MB of ML Kit native code) |
| Download size | ~48 MB APK (models, place data and map bundled) |
| Optional download | Describe-it search model (~97 MB), fetched once from the `models-v1` release when the user turns it on, checked by size and SHA-256 |
| Backend | None. No accounts, no servers, no analytics |

### Network surface

Everything Album does with photos happens on the phone. There are exactly two outbound calls, both to `github.com/adityapandey78/album`, both started by a tap:

1. **Update check** (Settings → About → Updates): reads the latest release and downloads its APK.
2. **Describe-it model** (Settings → Smart → Describe-it search): downloads the model files from the `models-v1` release.

ML Kit's telemetry is stripped by R8 in release builds (`proguard-rules.pro`, pinned to the exact ML Kit versions), so this guarantee holds for the APKs in Releases, not for debug builds.

### Permissions and why

| Permission | Why |
|---|---|
| `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_VISUAL_USER_SELECTED` | Show the library; partial access is handled |
| `ACCESS_MEDIA_LOCATION` | Read GPS from EXIF for Places and the map |
| `MANAGE_MEDIA` | Optional. With it, moves and deletes use Album's own confirmation; without it, Android shows its dialog each time |
| `USE_BIOMETRIC` | Fingerprint for the Private safe, ID cards and privacy PIN |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROCESSING`, `FOREGROUND_SERVICE_DATA_SYNC` | Keep organising and backup running after the user leaves the app |
| `POST_NOTIFICATIONS` | The "Organising your photos" progress notification and the optional On this day notification |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Only the two calls above |
| `REQUEST_INSTALL_PACKAGES` | The in-app updater hands the APK to Android's installer |

### Updates and signing

- The updater streams the APK straight into Android's `PackageInstaller` (no temp file), checks its size and SHA-256 against the release, then Android shows its own "Update this app?" screen. If installing in the app fails, it falls back to opening the download in the browser. See `Updater.kt`.
- Every release from 0.2.0 on is signed with one permanent key. Android refuses any APK signed with another key, so a tampered APK can't update Album. **Losing the key means every user has to uninstall to get updates**, so it lives outside the repo and is backed up.
- Play Protect may warn about an app from an unknown developer that can install apps. The user can still install.

### Release runbook

1. Bump `versionCode` and `versionName` in `app/build.gradle.kts` (patch-style: 1.1.4, 1.1.5, ...).
2. Run the unit tests, build with `./gradlew :app:assembleRelease`, and install over the previous version on a phone to confirm the update path.
3. Copy the APK to `releases/album-v<version>.apk` and add an entry to [CHANGELOG.md](CHANGELOG.md).
4. Publish GitHub Release `v<version>` with the APK attached. Use release assets, not raw-file links: those stall at 100% in phone Chrome.
5. Keep `models-v1` from ever being marked "latest": the in-app updater reads the latest release.
6. Compare the uploaded asset's SHA-256 (GitHub shows it) with the local file.

### Support and troubleshooting

**Diagnostics.** Settings → About → Diagnostics lists crash, ANR and native-crash reports kept on the phone, each with the last 50 user actions as breadcrumbs. Android's own records of ANRs, native crashes and low-memory kills are copied in on the next launch. *Export to Downloads* zips them into the phone's Downloads folder for the user to send. Nothing is uploaded. See `CrashLog.kt`.

| Symptom | Cause and fix |
|---|---|
| "App not installed" when updating | APK signed with a different key (0.1.0, or a debug build). Uninstall Album, then install the release APK. The Private safe is wiped by uninstalling: move items out first |
| Play Protect warning on install | Expected for a sideloaded app that can install updates. Tap *Install anyway* |
| People, Places or search incomplete on first run | Organising is still going. The progress card and the "Organising your photos" notification show how far. It pauses on low battery and resumes by itself |
| Organising never finishes on a large library | Check the notification permission and battery restrictions for Album; without the foreground job, Android gives background work only short slices |
| ID cards won't open after removing the screen lock | Android erases screen-lock-bound keys when the lock is removed. If a privacy PIN was set, the PIN opens its copy of the key; otherwise ID cards can't be opened |
| Album disappeared from the home screen | Disguise is on: it's under the chosen app name (Calculator, Notes, ...). Open it with the privacy PIN, then Settings → Privacy |
| A photo crashed the app while organising | It is skipped on the next pass automatically; the crash is in Diagnostics |

### Where data lives

| Data | Location | Survives uninstall? |
|---|---|---|
| Photos and videos | Their normal folders, via MediaStore; Album never re-encodes an original | Yes |
| Index (labels, places, faces, vectors, clean up) | App storage, Room | No, rebuilt on reinstall |
| User data (collections, names, groups, edited dates) | App storage, Room; excluded from device transfer | No |
| Private safe and ID cards | App storage, encrypted; keys in the Android Keystore | **No**: the Manage space screen warns about this |
| Backup | The SD card, USB drive or folder the user picked; only ever added to | Yes |
| Crash logs | App storage, size-capped | No |

### Known limits

- **Not for commercial use while EdgeFace-S ships.** Its licence is CC BY-NC-SA 4.0, so Album stays free with no ads. Swapping the face model would lift this.
- **Place areas are estimated** from population (Mumbai about 25 km, a town of 5,000 about 0.6 km), tuned on Indian cities. Real boundaries would need polygon data.
- **64-bit ARM only.** x86 emulators and 32-bit phones aren't supported.
- **A Google Play build would need changes:** no self-updater or `REQUEST_INSTALL_PACKAGES`, an AAB, declarations for `MANAGE_MEDIA` and the foreground services, a Data safety form and privacy policy, and a review of the disguise feature against Play's policies.

---

## Credits and licences

- Fonts: Bricolage Grotesque, Figtree, Geist Mono, and the Inter, Nunito and Lora font choices from Google Fonts (built by `tools/fonts.py`), under the SIL Open Font License, see `licenses/`.
- Place names: [GeoNames](https://www.geonames.org) under CC BY 4.0, see `licenses/geonames-CC-BY-4.0.txt`.
- Faces: YuNet from [OpenCV Zoo](https://github.com/opencv/opencv_zoo) (MIT, see `licenses/yunet-MIT.txt`) and EdgeFace-S by the [Idiap Research Institute](https://huggingface.co/Idiap/EdgeFace-S-GAMMA) under CC BY-NC-SA 4.0 (see `licenses/edgeface-CC-BY-NC-SA-4.0.txt`).
- Describe-it search: Meta's [Perception Encoder](https://github.com/facebookresearch/perception_models) PE-Core-S16-384 under Apache 2.0 (see `licenses/perception-encoder-Apache-2.0.txt`), converted by `tools/describe_convert.py`. Its tokenizer vocabulary is OpenAI CLIP's, MIT (see `licenses/clip-bpe-vocabulary-MIT.txt`).
- Clean up: PDQ from Meta's [ThreatExchange](https://github.com/facebook/ThreatExchange/tree/main/pdq) under the BSD licence, see `licenses/pdq-BSD.txt`.
- Licence texts also ship inside the app: Settings → About → Open-source licences.
