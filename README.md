# Album

A fast, offline gallery app for Android, built with Kotlin and Jetpack Compose.

People, places, things, search, clean up and an encrypted safe, all worked out on the phone. Your photos never leave it: the app's only network calls are the update check and an optional one-time model download, both from this repo's Releases and both started by you.

[![Latest release](https://img.shields.io/github/v/release/adityapandey78/album?label=release)](https://github.com/adityapandey78/album/releases/latest)
![Android 13+](https://img.shields.io/badge/Android-13%2B-3ddc84)
![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7f52ff)
[![Live prototype](https://img.shields.io/badge/prototype-live-d7f94a)](https://album-prototype.vercel.app/)

**Try it in your browser:** [album-prototype.vercel.app](https://album-prototype.vercel.app/), a clickable prototype of every screen (source in [`prototype/`](prototype/index.html)). Change bar styles, themes and more from Settings → Design lab inside it. **Version history:** [CHANGELOG.md](CHANGELOG.md).

![Album: Library, For you, Search, Browse and Clean up](docs/screenshots/hero.png)

## Contents

- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Install](#install)
- [PM view](#pm-view): the problem, who it's for, principles, every feature, decisions and roadmap
- [Developer view](#developer-view): stack, architecture, interesting problems, build and test
- [FDE view](#fde-view): deploying, updating, supporting and troubleshooting it on real phones
- [Contact](#contact)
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

## Screenshots

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/library.png" width="200" alt="Library"><br>**Library** | <img src="docs/screenshots/viewer.png" width="200" alt="Viewer"><br>**Viewer** | <img src="docs/screenshots/for-you.png" width="200" alt="For you"><br>**For you** | <img src="docs/screenshots/collections.png" width="200" alt="Collections"><br>**Collections** |
| <img src="docs/screenshots/search.png" width="200" alt="Search"><br>**Describe-it search** | <img src="docs/screenshots/browse-dark.png" width="200" alt="Browse in dark mode"><br>**People, places, things** | <img src="docs/screenshots/clean-up.png" width="200" alt="Clean up"><br>**Clean up** | <img src="docs/screenshots/private-safe.png" width="200" alt="Private safe PIN"><br>**Private safe** |
| <img src="docs/screenshots/selecting.png" width="200" alt="Selecting photos"><br>**Select** | <img src="docs/screenshots/confirm-delete.png" width="200" alt="Delete confirmation"><br>**One-hand confirm** | <img src="docs/screenshots/for-you-dark.png" width="200" alt="For you in dark mode"><br>**True-black dark mode** | <img src="docs/screenshots/settings.png" width="200" alt="Settings"><br>**Settings** |

<sub>Screens are rendered from Album's [interactive design prototype](https://album-prototype.vercel.app/), the spec the app is built to. The photos in them are illustrated stand-ins, not real photos.</sub>

## Install

Get the latest APK from **[Releases](https://github.com/adityapandey78/album/releases/latest)**: open it on the phone, tap the `.apk`, and allow "Install unknown apps" when asked.

After that, update from inside the app: **Settings → About → Updates → Check for updates**. Album downloads and checks the new version itself, then Android asks you to confirm.

Needs Android 13 or newer on a 64-bit ARM phone (`arm64-v8a`, which is nearly every phone sold since 2019).

---

## PM view

### The problem

Phones hold thousands of photos, and the galleries on them make you pick one of two trade-offs:

- **Cloud galleries** are smart (faces, search, memories), but they work by uploading your library and want an account.
- **Offline galleries** keep everything on the phone, but they're folder browsers: no people, no search by what's in a photo, no clean up.

Album's bet: a modern phone is fast enough to do the smart parts itself. The result is a gallery with the polish of a phone maker's own app and the intelligence of a cloud one, without a single photo leaving the phone and at ₹0 running cost.

### Who it's for

| User | What they need | What Album gives them |
|---|---|---|
| **The private user** | Smart features without handing their library to a cloud | People, places, things and search, all on the phone; no account, no analytics |
| **The overflowing phone** | Free up space without losing anything important | Clean up that suggests, never deletes on its own, keeps the original and the best shot, and has a 30-day Undo |
| **The shared phone** | Keep some photos away from people who borrow the phone | Private safe, hidden people and albums, a privacy PIN, ID cards kept apart, and an app disguise |
| **The Indian WhatsApp-heavy library** | Make sense of forwards, screenshots and documents | WhatsApp detection and dates from file names, text search in screenshots and receipts, ID photo protection, Indian place names down to the area |

### Product principles

1. **Nothing leaves the phone.** Every feature has to work offline, on free on-device models. The network is used only when the user taps Update or turns on describe-it search.
2. **Fast is a feature.** The bar: open in under half a second, scroll at 120/144 Hz, never show a spinner for your own photos.
3. **Never lose a photo.** Trash with Undo everywhere, originals never re-encoded, the safe deletes originals only after a verified copy, backup only ever adds.
4. **Precision over recall for anything smart.** A wrong suggestion costs trust; a missed one costs nothing. So People asks "Same person?" instead of merging, and Clean up's Select all never picks an original or a best shot.
5. **One hand, calm screens.** Main actions sit at the bottom within thumb reach. Each screen has one primary action; details live one tap deeper.

### Every feature

<details>
<summary><b>Library and viewer</b></summary>

- Timeline grouped by day with place names, pinch to change columns (3, 4, 5, 7, then months)
- Grid, Justified and Mosaic layouts; remembered zoom level
- Fast scroller with a date bubble; Jump to a date sheet with a heatmap; calendar view
- Select by long-press, drag across, swipe sideways, a whole day or everything
- Viewer: grow-from-cell open, swipe down to close, swipe up for details, deep zoom on 50 MP photos
- Videos with a sound button and two-finger zoom; motion photos; RAW (DNG); panoramas and 360 photos
- Lossless rotate (2-byte EXIF change) or a rotated copy, your choice
- Copy text from a photo; read QR codes and links (asks before opening); straighten document photos
- Slideshow, Use as wallpaper or contact, Edit with the app you choose
- Opens photos from other apps
</details>

<details>
<summary><b>Organise</b></summary>

- Albums: new, rename, delete, pin, sort, change cover, hide from the Library
- Album groups (a trip with Day 1 to 4 albums inside), shown as a folder card
- Collections: one photo in many albums without copies
- Move or copy between albums, keeping dates and location, never overwriting
- Favourites, Videos, Recently deleted (30 days, restore, delete forever), Undo on every action
- Edit details: date, time and place, including custom places
- Share as ZIP, share without location
- First-run choice of where new albums and copies go (Pictures, DCIM, own folder, phone or SD card)
</details>

<details>
<summary><b>Smart features (all on the phone)</b></summary>

- People and pets: grouped by face, named, merged, hidden, "Not this person", "Same person?" review, cover photo
- Places: offline place names at every level (area, city, district, state), places estimated for photos without GPS, an offline world map with pins
- Things: labels like beaches, food, dogs and documents
- Search by thing, place, person, album, year, month, words in photos and file names, with "Top matches" first
- Describe-it search: type "sunset at the beach" and find it, after a one-time optional download
- WhatsApp photos recognised and dated from their file names
</details>

<details>
<summary><b>For you</b></summary>

- On this day, trips, month and year recaps, story-style memories
- On this day notification (off by default)
- Home-screen widgets: Memories, Person, Album, Favourites
- Suggestions: Clean up, Protect ID photos, Storage
</details>

<details>
<summary><b>Clean up and storage</b></summary>

- Exact copies, near copies across the whole library, similar shots with a best-shot pick
- Blurry, too dark or too bright, old screenshots, WhatsApp, big videos
- Each set keeps an Original or Best shot; Select all suggested; Trash with confirm and Undo
- Storage page with what takes space and what you can free
</details>

<details>
<summary><b>Privacy</b></summary>

- Private safe: encrypted on the phone, opens with fingerprint or screen lock, add photos, albums and people from inside, move out to any folder
- ID cards: a separate encrypted bucket for ID documents, opened with the screen lock, with a review step before moving
- Privacy PIN (4 to 8 digits) with fingerprint, growing waits after wrong guesses, Forgot PIN through the screen lock
- Hide people and albums from everywhere; a Hidden items page behind the PIN
- Disguise: Album can look like a Calculator, Clock, Compass, Notes, Files, Scanner, Authenticator or Workspace app, opened with the PIN
- Private pages lock the moment you leave them
</details>

<details>
<summary><b>Backup, updates and settings</b></summary>

- Local backup to an SD card, USB drive or folder: incremental, never deletes on the drive, optional automatic backup when connected
- In-app updates from GitHub Releases, checked by SHA-256
- Appearance: Light, Dark (true black) or Dim, six accents (one taken from your wallpaper), three looks, five fonts; the app icon follows the accent
- Design lab: try bottom bar styles, video controls, For you layouts, message styles and tab transitions live
- Message time, video playback, deleting and motion settings; haptics; an option to remove animations
- Diagnostics: crash logs that stay on the phone, exported on request
</details>

### Decisions and trade-offs

| Decision | Why | Cost accepted |
|---|---|---|
| Sideload from GitHub with an in-app updater, Google Play later | Ship many small releases fast and get feedback from real use | Users must allow unknown apps once; Play Protect may warn |
| Describe-it search is an optional 97 MB download, not bundled | Keeps the APK at ~48 MB for everyone, not just people who want it | A one-time download and a network call, only when asked |
| "Same person?" questions instead of automatic merges | Mixing two people is far more painful to undo than answering a question | A few more taps for the user |
| Clean up only suggests, and keeps originals and best shots | Deleting the wrong photo breaks trust in the whole app | Users review before anything moves to Trash |
| Editing opens another app for now | A good editor is a product of its own; the gallery came first | One more app hop for edits |
| A Design lab inside Settings | Try competing UI ideas on a real phone instead of arguing about them in mockups | Extra settings to maintain until choices settle |
| Face model licensed for non-commercial use | The most accurate small model available for telling family members apart | Album has to stay free, with no ads, while it ships |

### How it was built

- **Design first.** A design system (colours, type, icons, motion) and an interactive prototype of every screen came before the code; the app was then checked screen by screen against it.
- **Phased plan.** Phase 0 setup → 1 core gallery → 2 places, things and search → 3 people and clean up → 1.0 stable → 1.1.x privacy, backup and polish. 18 releases in one week (25 to 31 October 2026), each with release notes in [CHANGELOG.md](CHANGELOG.md).
- **Measured, not guessed.** Smart features are tuned on labelled evaluation sets (face pairs, clean-up cases, describe-it queries) and scrolling on frame-timing benchmarks, before shipping.

### What "good" means

| Area | Target | How it's checked |
|---|---|---|
| Speed | Open in under 0.5 s; no dropped frames at 120/144 Hz | Macrobenchmark frame timing (P50/P90/P99) and `dumpsys gfxinfo` on a seeded 3,000-photo library |
| People | Never mix two people | Face evaluation set: across 7,266 different-person pairs none scored above 0.39 similarity, and match thresholds sit above that |
| Clean up | No wrong suggestions | Clean-up evaluation set of copies, crops, bursts, night shots, documents and blur |
| Search | Relevant results first | Describe-it floor study: 28 hand-labelled queries over 70 photos |
| Reliability | No crash loops | Crash, ANR and native-crash logs in Diagnostics; bad photos skipped automatically |

### Roadmap

- **Google Play release:** a Play build without the self-updater, an app bundle, the Data safety form and a privacy policy.
- **Every screen size:** layouts for foldables and tablets.
- **Built-in editor:** crop, adjust and markup without leaving Album.
- **Reliability hardening** ahead of a wider audience.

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
prototype/                            the interactive design prototype, a single static web page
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

### Prototype

`prototype/index.html` is one self-contained page (React and fonts load from public CDNs), so any static host serves it. It's live at [album-prototype.vercel.app](https://album-prototype.vercel.app/). On Vercel: import the repo, set **Root Directory** to `prototype`, **Framework Preset** to Other, leave the build command empty, and deploy. Locally:

```bash
python3 -m http.server 4180 --directory prototype
```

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

## Contact

Built by **Aditya Pandey**. Questions, feedback or bug reports are welcome:

- LinkedIn: [adityapandey78](https://www.linkedin.com/in/adityapandey78)
- Email: [adityapandey.2402@gmail.com](mailto:adityapandey.2402@gmail.com)
- Bugs and ideas: [open an issue](https://github.com/adityapandey78/album/issues)

The same links are in the app under Settings → About.

## Credits and licences

- Fonts: Bricolage Grotesque, Figtree, Geist Mono, and the Inter, Nunito and Lora font choices from Google Fonts (built by `tools/fonts.py`), under the SIL Open Font License, see `licenses/`.
- Place names: [GeoNames](https://www.geonames.org) under CC BY 4.0, see `licenses/geonames-CC-BY-4.0.txt`.
- Faces: YuNet from [OpenCV Zoo](https://github.com/opencv/opencv_zoo) (MIT, see `licenses/yunet-MIT.txt`) and EdgeFace-S by the [Idiap Research Institute](https://huggingface.co/Idiap/EdgeFace-S-GAMMA) under CC BY-NC-SA 4.0 (see `licenses/edgeface-CC-BY-NC-SA-4.0.txt`).
- Describe-it search: Meta's [Perception Encoder](https://github.com/facebookresearch/perception_models) PE-Core-S16-384 under Apache 2.0 (see `licenses/perception-encoder-Apache-2.0.txt`), converted by `tools/describe_convert.py`. Its tokenizer vocabulary is OpenAI CLIP's, MIT (see `licenses/clip-bpe-vocabulary-MIT.txt`).
- Clean up: PDQ from Meta's [ThreatExchange](https://github.com/facebook/ThreatExchange/tree/main/pdq) under the BSD licence, see `licenses/pdq-BSD.txt`.
- Licence texts also ship inside the app: Settings → About → Open-source licences.
