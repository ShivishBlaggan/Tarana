# Tarana — Complete Application Documentation

> A full technical description of the Tarana Android music player: what it is, every component it ships,
> how the pieces fit together, how it is built, how it updates itself, and exactly what was changed
> to turn the original build into Tarana.
>
> Document version: 1.0 — covering app version **1.5.2 (171)**
> Package: `echo.music.iad1tya`

---

## 1. Identity

| Property | Value |
| --- | --- |
| Display name | **Tarana** |
| Package name | `echo.music.iad1tya` (kept for update compatibility) |
| Version name | `1.5.2` |
| Version code | `171` |
| Minimum Android | 8.0 Oreo (API 26) |
| Target Android | 16 (API 36) |
| Compiled against | API 37 (`compileSdkVersion="37"`) |
| APK size | 154,975,718 bytes ≈ 147.8 MiB |
| Signing | self-signed release key, RSA, SHA-256 cert `fef8e52a06b2800e85f1e92d332f7da2e94a5a37d110e1de0148262522a8ef57` |
| DEX files | `classes.dex`, `classes2.dex`, `classes3.dex`, `classes4.dex` (the last is the injected updater) |
| Native libs | `lib/` (per-ABI, extracted on install) |
| App language | Kotlin (compiled, R8-obfuscated), Compose UI |

The APK is a **rebuild of a decompiled release**: resources and smali were decoded with
apktool 3.0.3, patched, and recompiled. There is no source repository of the original app,
so all behaviour is understood from the decoded tree plus runtime observation.

---

## 2. Architecture at a glance

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          MainActivity (single activity)                   │
│  Compose UI  •  Material 3  •  14 selectable theme activities             │
│  Navigation graph → Home, Library, Search, Player, Lyrics, Settings …     │
└───────────────┬──────────────────────────────────────────────┬───────────┘
                │  MediaController (Media3 session)             │ state
                ▼                                               ▼
┌──────────────────────────────┐                  ┌──────────────────────────┐
│ playback.MusicService        │                  │ ViewModels + StateFlow   │
│  MediaSessionService         │◄── queue ───────►│  (Kotlin coroutines)     │
│  ExoPlayer (Media3)          │                  └──────────┬───────────────┘
│  ExoDownloadService (dataSync)│                            │
│  AudioExportService          │                             │
└───────────────┬──────────────┘                             │
                │                                            │
      ┌─────────▼─────────┐                       ┌──────────▼────────────┐
      │ Local media index  │                       │  Room databases       │
      │ MediaStore / files │                       │  DataStore prefs      │
      └────────────────────┘                       └───────────────────────┘
                │                                            │
                └──────────────►  Ktor / OkHttp  ◄───────────┘
                                  YouTube Music + artwork + lyrics + GitHub
```

Key characteristics:

- **One activity, many composables.** `echo.music.iad1tya.MainActivity` hosts the whole Compose tree;
  the "theme" activities (§9) are thin subclasses that just swap the design language.
- **Playback lives in a service.** Media3 `MediaSessionService`, so playback survives UI death,
  exposes `MediaSession` to the lock screen, notifications, Bluetooth and Android Auto.
- **State is flow-based.** Compose reads `StateFlow`/snapshot state; ViewModels are Kotlin classes
  with coroutines (obfuscated to names like `jl.j`, `kk.r5`, `sj.i`).
- **Everything is R8-obfuscated.** Class names carry no meaning; behaviour is identified by
  string literals and call graphs.

---

## 3. DEX / code layout

| DEX | Decoded folder | Approx. size | Contents |
| --- | --- | --- | --- |
| `classes.dex` | `smali/` | ~102 MB of smali | Framework-adjacent code, media stack, widgets, DB, most libraries |
| `classes2.dex` | `smali_classes2/` | ~41 KB | Small support package |
| `classes3.dex` | `smali_classes3/` | ~89 MB of smali | App UI, ViewModels, playback services, listening-together, recognition |
| `classes4.dex` | *injected, not in tree* | ~12 KB | `tarana.Updater` — the in-app updater written for Tarana |

`classes4.dex` is added **after** apktool builds the APK (see §13), because it is compiled from
Java with `javac` + `d8` rather than hand-written smali.

---

## 4. Android manifest surface

### 4.1 Permissions

| Permission | Why the app asks |
| --- | --- |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Streaming, catalog search, lyrics, artwork, update check |
| `READ_MEDIA_AUDIO` (API 33+) / `READ_EXTERNAL_STORAGE` | Local library scan |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Playback service |
| `FOREGROUND_SERVICE_DATA_SYNC` | Downloads (`ExoDownloadService`) |
| `FOREGROUND_SERVICE_MICROPHONE`, `RECORD_AUDIO` | Audio recognition ("what's playing") |
| `POST_NOTIFICATIONS` | Playback notification, update notification |
| `WAKE_LOCK` | Keep playback alive |
| `BLUETOOTH*`, `MEDIA_BUTTON` (intent) | Headset / car controls |
| `RECEIVE_BOOT_COMPLETED` | Restore widgets/schedulers after reboot |
| `BIND_JOB_SERVICE`, `BIND_QUICK_SETTINGS_TILE`, `BIND_REMOTEVIEWS` | JobScheduler, QS tile, widgets |
| `WRITE_SETTINGS` | Ringtone / audio settings features |
| **`REQUEST_INSTALL_PACKAGES`** | **In-app self-update (§12) — this is what lets the app install its own APK** |
| `ACCESS_COARSE/FINE_LOCATION`, `ACCESS_ADSERVICES_*`, `DUMP` | Pulled in by bundled Google libraries (Cast, Firebase, ads-IDs) |

### 4.2 Activities (14)

`MainActivity` plus 13 theme variants, each a `MAIN`/`LAUNCHER` entry so the user can pick a look:

`MainActivity`, `MainActivityLegacy`, `MainActivityAlias`, `MainActivityMillie`,
`MainActivityNeonGlass`, `MainActivitySadie`, `MainActivityCraft`, `MainActivitySabrina`,
`MainActivitySabrina2`, `MainActivityBillieEilish`, `MainActivityEchoCat`, `MainActivityPookie`,
`MainActivitySky`, `MainActivityCrazyBlue`, `MainActivityCat`, `MainActivityStatic`,
plus `ui.screens.CrashActivity` (crash viewer) and `com.yalantis.ucrop.UCropActivity` (image crop).

### 4.3 Services (6)

| Service | Role |
| --- | --- |
| `playback.MusicService` | Media3 `MediaSessionService`; owns ExoPlayer and the queue |
| `playback.ExoDownloadService` | Foreground `dataSync` downloader for offline tracks |
| `playback.AudioExportService` | Renders/export audio (used by export & ringtone features) |
| `androidx.media3.exoplayer.scheduler.PlatformScheduler$PlatformSchedulerService` | Resumes downloads/playback jobs |
| `androidx.work.impl.foreground.SystemForegroundService` | WorkManager jobs (e.g. `NewEpisodesWorker`) |
| `com.google.android.gms.cast.framework.ReconnectionService` | Cast reconnection |

### 4.4 Receivers (8+)

`media3.session.MediaButtonReceiver`, `widget.MusicWidgetReceiver`,
`widget.TurntableWidgetReceiver`, `widget.PlaylistWidgetReceiver`,
`widget.EchoModernWidgetReceiver`, `widget.EchoSquareWidgetReceiver`,
`widget.EchoShowcaseWidgetReceiver`, `widget.EchoSlimWidgetReceiver`,
`widget.EchoVinylWidgetReceiver`, `widget.EchoVintageWidgetReceiver`,
`widget.EchoAdaptiveWidgetReceiver`, `listentogether.ListenTogetherActionReceiver`.

### 4.5 Content providers (5)

| Authority | Purpose |
| --- | --- |
| `echo.music.iad1tya.FileProvider` | `cache-path`, `external-path`, `external-cache-path` — shares files (artwork, exported audio, **downloaded update APK**) |
| `echo.music.iad1tya.artwork` | `AutomotiveArtworkProvider` — artwork for Android Auto |
| `echo.music.iad1tya.com.dpi.DensityScaler` | Runtime density override |
| `echo.music.iad1tya.androidx-startup` | AndroidX App Startup initialisers |
| `echo.music.iad1tya.firebaseinitprovider` | Firebase auto-init |

### 4.6 Deep links / intent filters

- **YouTube / YouTube Music**: `youtube.com`, `www.youtube.com`, `m.youtube.com`,
  `music.youtube.com`, `youtu.be` with `/watch`, `/playlist`, `/channel/`, `/c/`, `/browse/`,
  `/embed/` paths — pasting a YouTube link plays/imports it.
- **Legacy share host**: `share.echomusic.fun` (`/watch`, `/playlist`, `/channel/`) —
  **left pointing at the old domain; unused by the UI but still declared.**
- **Listen Together**: custom `listen` scheme/host.
- **Metro server**: `metroserverx.meowery.eu` (bundled JS tooling).
- `SEND` (share sheet), `VIEW`, `MUSIC_PLAYER`, `OPEN_DOCUMENT_TREE` (folder picker).

---

## 5. Feature inventory

### 5.1 Playback
- Gapless queue, shuffle, repeat-one/all, queue reordering, "play next"/"add to queue".
- Crossfade, skip-silence, playback speed with optional pitch lock (varispeed).
- Sleep timer, equalizer (bands + bass boost + virtualizer), audio focus handling,
  `MediaSession` metadata, headphones/Bluetooth controls, Android Auto metadata.
- Playback continues from a foreground service with a rich notification.

### 5.2 Library
- Local scan via MediaStore + folder browsing, filter rules for scan folders.
- Songs / artists / albums / genres / playlists / folders, "speed dial" pins, sorting.
- Playlist CRUD, import/export, image crop for playlist art (uCrop).
- Backup & restore of library + settings.

### 5.3 Online
- Catalog search and streaming through YouTube Music endpoints.
- Artwork fetching, animated canvas covers (`canvas.echomusic.fun` endpoint still configured).
- Synced + static lyrics, full-screen lyric mode, translation, "AI" lyric features.
- Music Flow (endless related tracks), radio/mixes, "Energize / Relax / Romance / Workout" moods.

### 5.4 Downloads
- Per-track/album/playlist download through `ExoDownloadService`, resumable, with progress.
- Offline playback falls back to the downloaded file automatically.

### 5.5 Tarana Wrap (year in review)
- Personal recap of top songs/artists/stats with a shareable card
  (`Echo_Wrapped_` asset prefix, share text/heading renamed — §11).
- Gated until ≥3 tracks are played; shows "More music needed / Keep Listening" otherwise.

### 5.6 AI Hub (on-device models)
`assets/` ships two ONNX models executed locally:

| Asset | Purpose |
| --- | --- |
| `beat_this_final0_q8.onnx` | Beat/downbeat tracking (tempo-synced visuals, BPM) |
| `vocals_umxhq_int8.onnx` | Vocal/instrumental separation (karaoke-style processing) |

Related assets: `player_configs.json` (player client configs), `player_dates.json`,
`po_token.html` + `solver/` (YouTube PO-token generation), `PublicSuffixDatabase.list`,
`cncity.txt` (city data for a mini feature), `dexopt/` (dex optimisation payload).

### 5.7 Listen Together
- Synchronised group playback: host/guest sessions, playback state broadcast,
  approval flow (`waiting_for_approval` strings), `ListenTogetherActionReceiver` for notification actions.
- Transport: WebSocket to the relay advertised in `app/server.json`
  (`EchoMusicApp/Echo-Music` → `wss://metroserverx.meowery.eu/ws`), **protobuf** frames
  (`MessageCodec`, format `PROTOBUF`, zlib when > 100 bytes and smaller). Message envelope:
  `Message { string type = 1; bytes payload = 2 }`; e.g. `join_room` payload
  `{1: room_code, 2: username}`. A JSON body on that socket is answered with
  `error / invalid_message`.
- Invite links (1.5.3+): `echomusic://listen?code=CODE`, handled by the custom-scheme filter
  (`scheme=echomusic host=listen`). Earlier builds shared
  `https://metroserverx.meowery.eu/listen?code=CODE`; that host serves no `assetlinks.json`
  and returns 404 on `/listen`, so Android opened it in a browser and the app never saw it.
  The `https` filter for that host is still declared but unverifiable, so it does not route
  to the app.

### 5.8 Cast & remote
- Google Cast (`com.google.android.gms.cast`), media router, "cast to TV/speaker".
- Quick Settings tile (`quicksettings` package) to toggle playback.

### 5.9 Widgets (11)
Music (generic), Turntable, Playlist, and the "Echo*" family — Modern, Square, Showcase, Slim,
Vinyl, Vintage, Adaptive (with `AdaptiveQueueWidgetService`). Widget labels were renamed to
"Tarana …" during the rebrand.

### 5.10 Extras
- Spotify import (playlist import through the `spotify` package, plus its own UI strings).
- Audio recognition (`recognition`) for "identify this song".
- Extensions system: JavaScript executed by the bundled **Mozilla Rhino** engine
  (`org/mozilla/javascript`) to add third-party content plugins.
- Wikipedia summaries for artists (`utils.Wikipedia`).
- Crash viewer (`CrashActivity`) with log export.
- Podcast/episode support (`NewEpisodesWorker` background refresh).

---

## 6. Data layer

| Store | Evidence | Contents |
| --- | --- | --- |
| Room databases | `smali/db/`, `smali/echo/music/iad1tya/db/` | Library entities, playlists, play history, downloads, Listen Together state |
| DataStore / SharedPreferences | `androidx/datastore`, `getSharedPreferences` in updater-notification code | Settings, theme, update notification flag (`update_notifications`, default `true`), last-seen version |
| App cache | `cacheDir` (FileProvider `cache-path`) | Artwork, temporary files, **downloaded update APK** (`Tarana-update.apk`) |
| External files | `getExternalFilesDir` (`external-path`) | Downloads, exports, backups |
| Assets | `assets/*` | ONNX models, player configs, PO-token page, suffix database |

---

## 7. Networking

- **Ktor client** (`io/ktor`) for the main API work, with `OkHttp` (`okhttp3`) underneath and for
  direct file transfers.
- **OkHttp-based streaming** of audio (Media3 `DefaultHttpDataSource`/ExoPlayer data sources).
- Endpoints observed in code:
  - `https://api.github.com/repos/ShivishBlaggan/Tarana/releases/latest` — update check (§12).
  - `https://github.com/ShivishBlaggan/Tarana/releases/download/…` — update APK (fallback URL built as
    `…/releases/download/<tag>/Tarana.apk`).
  - `https://canvas.echomusic.fun/canvas.json` — animated artwork (legacy domain, still configured).
  - `https://320kbps.echomusic.fun/` — an "audio quality setup guide" link in settings (legacy domain).
  - `https://share.echomusic.fun/watch?v=…`, `/playlist?list=…`, `/channel/…` — legacy share-link builders
    (used when copying a share link).
  - Google/Firebase endpoints (Cast, sessions, logging).
- YouTube Music requests are signed with generated PO tokens (`po_token.html` + JS solver).

> **Note on legacy domains:** several `*.echomusic.fun` URLs remain in the APK for share links and
> artwork. They are not part of the update flow any more, but they are still compiled in.

---

## 8. Playback internals

- `playback.MusicService` extends the Media3 `MediaSessionService`; the UI binds a `MediaController`.
- Queue logic lives in `playback/queues` (shuffle history, "up next", repeat handling).
- `ExoDownloadService` runs downloads in a foreground service with a `dataSync` type and
  `PlatformScheduler` so queued downloads resume later.
- `AudioExportService` performs offline render/export (used by the export and ringtone features).
- `MediaButtonReceiver` + `MediaSession` give lock-screen, Bluetooth, headset and Android Auto control.
- Verified at runtime on Android 15: `MediaSession` reports `PLAYING`, position advances, notification
  controls work, no ANRs from the app itself.

---

## 9. UI and theming

- Jetpack Compose + Material 3; dynamic colour on Android 12+, custom palettes otherwise.
- Light/dark follows system; several screens use gradient/blur backdrops derived from artwork.
- 14 launcher activities = 14 design languages (Legacy, Sadie, Millie, Neon Glass, Craft, Sabrina,
  Billie Eilish, Pookie, Sky, Crazy Blue, Cat, Static, Echo Cat…). All share the same feature set.
- `DensityScaler` provider lets the app override display density at runtime (compact layouts).
- Bottom navigation (Home / Search / Voice / Now playing / More), a settings bottom sheet
  (Account, AI Hub, Extensions, Tarana Wrap, Settings) and a full-screen player.

---

## 10. Bundled third-party components (observed in code)

`androidx.compose.*`, `androidx.media3.*` (ExoPlayer, session, scheduler, cast integration),
`androidx.media3.cast`, `androidx.mediarouter`, `androidx.work`, `androidx.room`, `androidx.datastore`,
`androidx.core` (FileProvider), `androidx.appcompat`, Kotlin stdlib + coroutines,
Ktor, OkHttp, Coil (image loading), Google Cast SDK, Firebase (init/logging), Google Play services
(ads-id, tasks), Mozilla Rhino, ONNX Runtime, uCrop, Protobuf/DataStore protobuf, slf4j.

Versions are not discoverable from the obfuscated tree and are therefore not listed.

---

## 11. What Tarana changed (rebrand + product changes)

### 11.1 Branding — "Echo Music" / "MuhMeiMusic" → **Tarana**

| Area | File(s) | Change |
| --- | --- | --- |
| Launcher/app label | `res/values/strings.xml` (`app_name`) | `Tarana` |
| Home header | same `app_name` binding | renders `Tarana` |
| Widget names | `strings.xml` `widget_*_name`, `widget_echo_music` | `Tarana Modern (4×2)`, `Tarana Vinyl Disc`, … |
| "Listen on…", "Play on…", Spotify-import blurb | `strings.xml` | Tarana |
| In-app brand literals | smali (`jl/i3`, `discord d0/j0`, etc.) | `Tarana` |
| Wrapped screen/share | `kk/u0`, `wk/q0`, `wk/r0`, `jl/r2`, `kh/s` | "Tarana Wrap", "Share Tarana Wrap" |

Deliberately **not** changed: the YouTube Music payload field
`"submission_client":"Echo Music"` (protocol data, never shown to users).

### 11.2 About page removed

- `jl/c.smali` — the About sheet content lambda now returns immediately
  (`sget-object v8, Lzl/y;->a` + `return-object v8`).
- `jl/i3.smali` — the Settings row for About is skipped with `goto :skip_about_row`.
- `wk/k4.smali` — the sheet row removed; the settings-search index entry neutralised.
- Result: Settings ends at "Supported Links"; no developer/support links anywhere.

### 11.3 Update flow rewritten (see §12)

The original "Update" actions opened `https://echomusic.fun` in a browser. Every update surface now
runs Tarana's own downloader + installer.

### 11.4 Version reporting fixed

The app carried the version in **six** places; the update screens and the comparison used
hardcoded constants that were stuck at `1.4.6`/`1.5.0` while the package was newer, which made the app
claim an update was available even after installing the latest build. All six are now bumped by
`release.sh` on every release (§13).

---

## 12. In-app updater — design and implementation

### 12.1 Why it exists

The original build's "Update" button fired `ACTION_VIEW` at the vendor website. The requirement was:
check GitHub for the newest release, download it and install it **inside the app**, with no browser,
no redirects, no third-party download page.

### 12.2 Components

| Piece | Location | Role |
| --- | --- | --- |
| `tarana.Updater` | `classes4.dex` (source: `updater-src/tarana/Updater.java`) | Static entry `open(Context)`; spawns a worker thread |
| Worker | `tarana.Updater$1` | Performs check → download → install, with toasts on the UI thread |
| Call sites | `pj/c.smali` case 18 (update dialog "Update"), `kk/e9.smali` (update button lambdas), `ag/r.smali` case 6 (update settings card) | Now call `Ltarana/Updater;->open(Landroid/content/Context;)V` instead of opening a URL |

### 12.3 Algorithm

1. **Read installed version** — `PackageManager.getPackageInfo(pkg, 0).versionName`.
2. **Fetch latest release** — `GET https://api.github.com/repos/ShivishBlaggan/Tarana/releases/latest`
   with `User-Agent: Tarana-Updater` and `Accept: application/vnd.github+json`.
   Manual redirect handling (up to 6 hops), 20 s connect / 60 s read timeouts.
3. **Parse minimally** — regex on `"tag_name":"…"` and the first `"browser_download_url":"…apk"`.
   No JSON library needed; tolerant of GitHub adding fields.
4. **Compare versions** — strip a leading `v`, split on `.`/`-`, numeric compare component by
   component. `latest <= installed` → toast *"Tarana is up to date (vX.Y.Z)"* and stop.
5. **Download** — stream to `cacheDir/Tarana-update.apk` in 64 KiB chunks; empty file ⇒ error.
6. **Install** — if `canRequestPackageInstalls()` is false, open
   `ACTION_MANAGE_UNKNOWN_APP_SOURCES` for the package and toast the user; otherwise resolve a
   content URI through `androidx.core.content.FileProvider` (reflection tries `getUriForFile`
   then the obfuscated `d`, because this build's R8 renamed the helper) with authority
   `echo.music.iad1tya.FileProvider`, then fire
   `ACTION_VIEW` + MIME `application/vnd.android.package-archive`
   with `FLAG_GRANT_READ_URI_PERMISSION | FLAG_ACTIVITY_NEW_TASK`.
7. **Errors** — any `Throwable` becomes a toast: `"Update failed: <message>"`; the app never crashes.

### 12.4 Repository contract

- Release must be **published** (not draft, not prerelease) and tagged `vX.Y.Z`.
- The **APK asset** may be named anything ending in `.apk`; conventionally `Tarana.apk`.
- The **release body** is what the app shows as "Changelog".
- `releases/latest` is what the app reads, so exactly one release should be "latest".

### 12.5 Security / trust model

- HTTPS only; GitHub release URL from the authenticated API response.
- The APK keeps the same signing key ⇒ Android only installs it over an identically-signed app.
- Installation always requires the user to confirm in the system installer (Android forbids
  silent self-install), so the flow is "download silently, install with one tap".

### 12.6 Verified end-to-end

1. Temporary release `v1.5.2` published on the repo.
2. Installed app `1.5.1` opened → in-app dialog *"Version v1.5.2 is available"* with changelog.
3. Tapped **Update** → toasts, then `bytes=154975718` logged, system installer opened
   (`com.android.packageinstaller/…InstallStaging`), **no browser activity started**.
4. Confirmed *"Do you want to update this app?"* → Update → `InstallSuccess`.
5. `dumpsys package` afterwards: `versionCode=171 versionName=1.5.2`, 0 fatal exceptions.

---

## 13. Build pipeline

### 13.1 Toolchain

| Tool | Version / path |
| --- | --- |
| JDK | `tools/jdk-21.0.13.0.2+1` (`java.exe`, `javac.exe`, `jar.exe`) |
| apktool | `tools/apktool.jar` 3.0.3 |
| Android build-tools | 36.1.0 (`zipalign`, `apksigner`, `aapt`, `d8`) |
| Platform jar | `platforms/android-36/android.jar` |
| Keystore | `muhmei.keystore` (alias `muhmei`) |
| Emulator | AVD `muhmei35`, Android 15 x86_64 |

### 13.2 Steps (`release.sh <version> <code> [--publish]`)

```bash
# 1. bump all six version locations
#    AndroidManifest.xml  apktool.yml  ol/j.smali  jl/i3.smali  jl/f6.smali  sj/b.smali

# 2. compile the updater and package it as classes4.dex
javac -source 8 -target 8 -bootclasspath android.jar -d updater-out/classes updater-src/tarana/Updater.java
java -cp d8.jar com.android.tools.r8.D8 --min-api 26 --lib android.jar --output updater-out/dex …class files
cp updater-out/dex/classes.dex updater-out/classes4.dex

# 3. build resources + smali
java -jar tools/apktool.jar b apk-work/echo -o apk-work/tarana-unsigned.apk

# 4. inject the 4th dex (jar because Git Bash has no zip)
(cd updater-out && jar uf ../apk-work/tarana-unsigned.apk classes4.dex)

# 5. align + sign
zipalign -f -p 4 tarana-unsigned.apk tarana-aligned.apk
apksigner sign --ks muhmei.keystore --out Tarana.apk tarana-aligned.apk
```

### 13.3 Traps found the hard way (documented so they are not repeated)

1. **apktool needs a relative project path** and `MSYS_NO_PATHCONV=1`; an absolute `/d/...` path is
   mangled into `\d\...`.
2. **Versions must live in `AndroidManifest.xml`.** apktool injects `apktool.yml` versions only when it
   recompiles resources; if the sources "have not changed" it reuses a cached manifest and the APK keeps
   the *old* version. Editing the manifest attributes forces the recompile.
3. **`--force-all` does not exist in apktool 3** — passing it makes apktool print usage and skip the build
   (silently, if output is redirected to a log).
4. **`zip` is not available in Git Bash on this machine**; use `jar uf` — and run it from the directory
   holding the file so the entry lands at the archive root (`classes4.dex`, not `dir/classes4.dex`).
5. **Same-version reinstall** works with `adb install -r`; a **downgrade** needs `-d` or an uninstall,
   otherwise the install fails with an empty message.
6. **`rg`/`grep` over ~200 MB of smali is slow**; scope to `smali_classes3`/`smali` and run long searches
   in the background.

---

## 14. Release checklist

1. `bash release.sh <versionName> <versionCode>` → builds `Tarana.apk`, prints size + SHA-256.
2. Install and smoke-test: launch, play a track, open Settings → update screen.
3. `bash release.sh <version> <code> --publish` **or** manually:
   `gh release create vX.Y.Z Tarana.apk --repo ShivishBlaggan/Tarana --title "Tarana X.Y.Z" --notes-file RELEASE_NOTES.md --latest`
4. Confirm `gh api repos/ShivishBlaggan/Tarana/releases/latest` shows the new tag and asset digest.
5. Update `README.md` (version/size/SHA) and `RELEASE_NOTES.md`, commit, push.
6. Never publish drafts/prereleases if the update should roll out (the app ignores them).

---

## 15. Verification performed (Android 15 emulator, x86_64)

| Check | Result |
| --- | --- |
| Install / launch / no crash | ✅ `versionName=1.5.2`, 0 `FATAL EXCEPTION` across sessions |
| Launcher label + home header | ✅ "Tarana" |
| Settings sheet | ✅ Account, AI Hub, Extensions, **Tarana Wrap**, Settings; **no About** |
| Wrapped entry | ✅ labelled "Tarana Wrap" |
| Update screen copy | ✅ "Updates are downloaded straight from this project on GitHub. No ads, no redirects, no tracking." |
| Version shown vs installed | ✅ matches after the six-constant fix |
| Update check against GitHub | ✅ pulls the live release tag + changelog |
| **Full self-update** | ✅ 1.5.1 → download (154,975,718 B) → system installer → 1.5.2, no browser |
| Playback | ✅ MediaSession `PLAYING`, position advances |
| Release assets | ✅ `v1.5.2` latest, asset `Tarana.apk`, digest verified |

Not verified: physical devices, Android Auto head unit, Cast receivers, offline library scan of a real
music collection, Spotify import against a live account.

---

## 16. Known issues / notes

- **Server-supplied wrapped text.** The "More music needed" screen contains the sentence
  *"unlock your personalized Echo Wrapped story"*. That string is **not present anywhere in the APK**
  (not in `res/`, not in smali, not in assets), so it is delivered remotely or composed at runtime from
  content that is not in the binary. It cannot be renamed by patching this build.
- **Legacy domains remain** in share-link builders and artwork endpoints (`*.echomusic.fun`). They are
  cosmetic/protocol leftovers; the update path no longer touches them.
- **Obfuscation** makes future patches expensive: identify code by strings and call graphs, keep
  `*.pre_*` backups before editing (all edits in this project did).
- **Emulator flakiness**: the AVD's SystemUI ANRs and the device occasionally drops off `adb`;
  `uiautomator dump` sometimes returns an empty tree for Compose screens. Screenshots are the reliable
  oracle.
- **Signature**: builds must stay signed with the same key, or existing installs cannot be updated
  in place (they must be uninstalled first).

---

## 17. Repository layout

```
D:\comeback\
├─ Tarana.apk                      ← signed release build (1.5.2 / 171)
├─ MuhMeiMusic.apk                 ← previous release build (1.4.7, kept for reference)
├─ release.sh                      ← build + publish helper (§13)
├─ muhmei.keystore                 ← signing key
├─ updater-src/tarana/Updater.java ← in-app updater source (§12)
├─ updater-out/                    ← javac classes, classes4.dex
├─ apk-work/echo/                  ← decoded APK tree (resources, smali*, assets, AndroidManifest)
│   ├─ AndroidManifest.xml
│   ├─ res/values/strings.xml      ← all user-visible strings
│   ├─ smali/ smali_classes2/ smali_classes3/
│   └─ assets/                     ← ONNX models, player configs, PO token page
└─ MuhMeiMusic-repo/               ← git repo published as ShivishBlaggan/Tarana
    ├─ README.md
    ├─ RELEASE_NOTES.md
    ├─ LICENSE
    └─ screenshots/
```

---

## 18. Glossary

| Term | Meaning here |
| --- | --- |
| **smali** | Human-readable form of Dalvik bytecode produced by baksmali |
| **dex injection** | Adding a compiled `classesN.dex` to an already-built APK (`classes4.dex`) |
| **FileProvider** | AndroidX component that hands a `content://` URI to another app safely; needed to hand an APK to the installer on Android 7+ |
| **R8** | The shrinker/obfuscator that renamed this app's classes and even library helpers (e.g. `FileProvider.d`) |
| **MediaSessionService** | Media3 service base class that publishes playback state to the system |
| **PO token** | Proof-of-origin token YouTube requires for some clients; generated locally by bundled JS |

---

*Prepared for the Tarana project. Maintained by Shivish — an open source project, made with open source.*
