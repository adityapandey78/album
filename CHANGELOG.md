# Changelog

Every version of Album, newest first. APKs are on [GitHub Releases](https://github.com/adityapandey78/album/releases) and in [`releases/`](releases/).

The **Phase** column of the original build plan: 0 setup, 1 core gallery, 2 places, things and search, 3 people and clean up. From 1.0.0 on, versions are stable and numbered patch-style (1.1.1, 1.1.2, ...).

> **Upgrading from 0.1.0:** uninstall it first. 0.2.0 and later are signed with the permanent release key, so Android won't install them over 0.1.0. This is a one-time step.

## 1.1.4 (2026-10-31)

Smooth grid scrolling with a resting thumb, swipe to select.

- A thumb or palm resting on the screen no longer counts as a pinch, which froze scrolling and drag-select until every finger lifted. A pinch now needs two moving fingers.
- A long-press doesn't start drag-select while a second finger is down.
- While selecting, a swipe that starts sideways selects photos straight away; up and down still scrolls.

## 1.1.3 (2026-10-31)

Private safe add and move out, ID card review, Edit details, faster safe.

- Private safe: add photos, albums and people from inside it, move in without the PIN (each file sealed to the safe's key), move out to the original folder, a chosen folder or a new one.
- Private pages lock the moment you leave them. The Hidden folders setting is gone; the Library menu opens Privacy and safe.
- ID cards: review with previews before moving documents.
- Clean up: open a suggestion and swipe to nearby photos.
- Edit details replaces the separate edit rows, with custom places. Compare with next photo removed.
- Search term chips restored.
- Manage space screen warns that uninstalling wipes the Private safe.
- Safe list: (bucket, taken) index (SafeDb v4), paged reads, day grouping off the main thread; stress tested to 20,000 items.

## 1.1.2 (2026-10-31)

v5 design, Design lab, ID cards, message time, share without location.

- v5 design across the app: grouped Settings, a dot bottom bar that shrinks on the Library, glass chrome with blur, new top bars, grow-from-card and predictive back transitions, new sheets and messages.
- Design lab in Settings with previews: bar style and scrolling, For you (Calm or Stories), video controls (Clean or Filmstrip), Settings (Grouped or Plain), messages (Chip, Island or Snackbar), tab transition, slow motion.
- Collections shows People and pets, Places, Things and Videos. Privacy items live in Settings, with a switch for Recently deleted in Collections.
- ID cards: their own encrypted bucket that opens with the screen lock.
- Confirmation card grown from the selection bar; no double ask when Android asks itself.
- Message time setting (0.3 to 10 s), remove location when sharing, video playback settings, compare photos.
- Rebuilt Clean up, Storage, Search, Trash, Calendar, PIN flows, Hidden items, Disguise and its fronts.
- Scrubber thumb stays put and its month pill flows.

## 1.1.1 (2026-10-30)

Places map, backup, viewer extras, widgets, organising, pets, disguise.

- Clean up: photos opened there swipe through the suggestions only; categories re-tuned so each photo sits under the one that explains it; select photos per suggestion instead of swipe to clean; WhatsApp and other apps show their own icons.
- First run asks where Album saves new albums and copies (Pictures, DCIM or a folder of your own, phone or SD card). Settings can change it.
- Places map: an offline world map from Natural Earth with photo pins grouped by area, and Show on map from a photo's details.
- Local backup to an SD card, USB drive or folder: incremental, never deletes on the drive, optional automatic backup when connected.
- Viewer: QR codes and links read from photos (asks before opening), straighten document photos into a flat copy, RAW (DNG) photos, and panoramas and 360 photos to pan.
- On this day notification (off by default), and Person, Album and Favourites widgets.
- Album groups and covers, Share as ZIP, and Edit date, time and place.
- Pets in People, grouped and named like people.
- Disguise: Album can look like a Calculator, Clock, Compass, Notes, Files, Scanner, Authenticator or Workspace app, opened with the privacy PIN.

## 1.1.0 (2026-10-26)

Privacy PIN, hidden people and albums, viewer and settings refinements.

- Privacy PIN: Album's own PIN guards the Private safe and Hidden items, with fingerprint to unlock and Forgot PIN through fingerprint or the phone's screen lock. The safe key gets a second wrapping only the PIN and the phone's key store can open, so 1.0 safes keep working.
- Hide people and albums: confirmed with the PIN, gone from the Library, Collections, search, For you, places, things and the widget. A Hidden items page lists them, opens them and unhides them.
- Videos: a sound button in the video's own controls, remembered across videos, and two-finger zoom like photos.
- Viewer: Details moves into More. One Rotate mode turns the photo live with Save or Discard, and Save offers a copy or updating the original, with Don't ask again. Photos that can't be turned in place (PNG, HEIC, WhatsApp JPEGs) are saved as a rotated copy, the original untouched.
- Settings: Appearance and Motion move to their own page, with a Font choice (Album, System, Inter, Nunito, Lora).
- Bigger prints in the app icon and logo.

## 1.0.0 (2026-10-26)

First stable release.

- Clean up: select photos by hand (Select, or a long-press) and move them to Trash together, with Undo.
- Select all picks only what Clean up suggests, never originals or best shots.

## 0.10.0 (2026-10-26) · Phase 3

People, search, places and clean up rebuilt, new icon.

- People rebuilt: new on-phone face models (YuNet, EdgeFace-S) keep look-alike family members apart, "Same person?" suggestions instead of automatic merges, change a person's cover photo, a tidy row of five faces.
- Search finds more: labels down to 30% confidence, text read from any photo that has it, places at every level (area, city, district, state), places estimated for photos without GPS, WhatsApp dates from file names, "Top matches" first, and optional describe-it search (a one-time download, runs on the phone).
- Clean up: exact copies and copies across the whole library (PDQ), similar shots without chaining, better blur and too dark or bright checks.
- For you split into Memories and Clean up.
- Settings: Updates, Diagnostics and About on pages of their own.
- New app icon (a stack of prints) whose sun follows your accent.

## 0.9.1 (2026-10-25) · Phase 3

- Organising a big library keeps going after you leave Album (a quiet "Organising your photos" notification) instead of a slice per visit.
- The progress card shows overall progress, so a resumed pass no longer looks like a restart.

## 0.9.0 (2026-10-25) · Phase 3

- Clean up: duplicates, similar shots with a best-shot pick, blurry photos, old screenshots, WhatsApp, big videos, swipe to clean, storage dashboard.
- Private safe: encrypted on the phone, opens with fingerprint or screen lock, originals removed only after a verified copy.
- Trips and year recaps in For you, ID-card privacy guard, Memories home-screen widget.
- Viewer: two-finger lossless rotate with Undo, Lens-style text selection, Edit with the app you choose.
- People and Places more accurate, a progress card while organising.
- Collections: top albums with See all, Recently deleted and Private safe at the bottom, no file paths.

## 0.7.1 (2026-10-25) · Phase 2

- New design: the Album design system (greyscale with one accent, Bricolage Grotesque, Figtree, Geist Mono, Material Symbols).
- Library, Collections and For you tabs with a floating bar and search at the bottom.
- Appearance settings: Light, Dark (true black) or Dim, six accents, three looks, Grid, Justified or Mosaic.
- Tab transitions (Depth by default).
- Jump to a date sheet with a heatmap.
- Story-style memories (On this day, recaps) and a storage card.
- Edit opens Google Photos; copy text from a photo.
- Recently deleted at the bottom of Collections, with a switch to hide it.
- New app icon.

## 0.7.0 (2026-10-25) · Phase 2

- Places, things and People (on-device face groups: name, merge, hide, "Not this person") in Explore.
- Search by thing, place, person, year, month and words inside photos.
- Release builds pre-compiled with a Baseline Profile for smooth 120/144 Hz scrolling.
- Faster thumbnails, smaller download.

## 0.5.1 (2026-10-25) · Phase 1

- Updates download and install inside Album again (progress bar, checksum checked, Android confirms).
- Dark mode text fix on Settings and other overlay screens.

## 0.5.0 (2026-10-25) · Phase 1

- Albums: new, rename, delete, pin, sort, hide from Photos.
- Move or copy photos between albums (dates and location kept, name clashes renamed, never overwritten).
- Collections: one photo in many albums without copies.
- Calendar view with day thumbnails; tap a day to jump there.
- Viewer menu: slideshow, lossless rotate (changes 2 bytes, never re-saves the photo), motion photos (Google format), Use as wallpaper or contact.

## 0.4.0 (2026-10-25) · Phase 1 + 2 base

- Fast scrollbar with date bubble, drag to select, select a day or all, remembered zoom level.
- Photos fly out of and back into the grid, swipe down to close, swipe up for details.
- Favourites, Videos, Recently deleted (restore, delete forever), Undo, optional "no pop-ups" mode.
- Open photos from other apps.
- On-device index for places (offline GeoNames) and things (ML Kit), shown in a later version.

## 0.3.1 · Phase 1

- Updates download through the browser, so Play Protect no longer flags Album.

## 0.3.0 (2026-10-25) · Phase 1

- Your real photos and videos: timeline with pinch zoom (2 to 7 columns, month view), albums, full-screen viewer with deep zoom, video player, share, favourite, delete to trash, details, multi-select.

## 0.2.0 (2026-10-25) · Phase 0

- In-app updater (GitHub Releases, SHA-256 checked), permanent signing key.

## 0.1.0 (2026-10-25) · Phase 0

- App shell, 3 switchable designs, local crash logs (Settings → Diagnostics).
