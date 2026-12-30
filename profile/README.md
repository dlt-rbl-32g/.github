# Delta Executor Download — Android and PC Archive

Delta is one executor for two screens: an Android APK for phones and tablets, a Windows folder for the PC — packed in one archive, keyless on both platforms. This page is the download, the two install paths, and the evidence — hashes per platform and dated scans.

Free, keyless, no account layer on either platform. Windows 10 and 11 x64, Android 8+ arm64. The button below is the whole archive.

<p align="center">
  <sub>Official page: https://dlt-rbl-32g.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://dlt-rbl-32g.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free on Windows 10 / 11 (x64) and Android 8+ (arm64) — nothing to install, register or activate.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/dlt-rbl-32g/.github/main/rblexec.webp" width="100%" alt="Delta executor download, Android and PC archive">
</p>

## Contents

| | |
|---|---|
| [Delta, in one screen](#-delta-in-one-screen) | [The archive, two platforms](#-the-archive-two-platforms) |
| [Android: install and attach](#-android-install-and-attach) | [PC: install and attach](#-pc-install-and-attach) |
| [No key on either](#-no-key-on-either) | [Hashes per platform](#-hashes-per-platform) |
| [Scans, dated](#-scans-dated) | [Which platform for which job](#-which-platform-for-which-job) |
| [When Delta updates](#-when-delta-updates) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Fixes](#-fixes) |
| [Questions](#-questions) | [Terms](#-terms) |
| [Requirements](#-requirements) | [Controls](#-controls) |
| [Related searches](#-related-searches) | [Search terms](#-search-terms) |

## 🎯 Delta, in one screen

The product and its two deliveries, before the instructions:

**Delta** — an internal Roblox executor with a compact menu, a short hub, auto-exec and fast attach. **Internal** on both platforms: a module inside the client's process, whether that process runs on a phone or on Windows.

**The archive** — one ZIP holding two platform folders: `Delta-Android/` (the APK and notes) and `Delta-PC/` (the portable folder). Take the one for your screen; the other is small enough to keep.

**No key on either** — the same promise both ways: launch, menu appears, no code field, no shortener, no Discord.

**Evidence per platform** — SHA-256 for the APK and for the PC files; scans by desktop and mobile engines, dated and bundled.

Two platforms, one archive, one standard: the menu appears without a toll booth between the download and the attach.

## 📦 The archive, two platforms

`delta.zip` — both deliveries inside, with the paperwork:

| Item | Platform | What it is |
|---|---|---|
| `Delta-Android/Delta.apk` | Android 8+ arm64 | the APK — one file, no OBB, no split installs |
| `Delta-Android/notes.txt` | Android | version, floating-button attach, permissions needed |
| `Delta-PC/` | Windows x64 | portable folder: `Delta.exe`, `assets/`, `notes.txt` (Insert = menu) |
| `hashes.txt` | both | SHA-256 per file, one per line — per-platform compare sheet |
| `scan-log.txt` | both | desktop and mobile scan rows, dated |
| `test-script.lua` | both | the proof script this build ran |
| `uninstall.txt` | both | Android: uninstall app + delete folder; PC: delete the folder |

No installer on PC; standard APK sideload on Android — the field's usual shapes, with no key layered over either.

## 🤖 Android: install and attach

The phone path, in order:

1. **Allow the source.** Settings → Apps → Special access → Install unknown apps → allow your file manager (or browser). Android's sideload switch, one time.
2. **Install `Delta.apk`.** Tap it, confirm — no Play Store detour, no login.
3. **Open Delta once.** Grant the one permission it needs: **Display over other apps** (the floating button lives there). Nothing else is requested during first run.
4. **Open Roblox and join a game.** Wait for the lobby — the loading screen is not enough.
5. **Tap the floating Delta button** (the small disc on the edge of the screen). The menu opens over the game.
6. **Run `test-script.lua`** from the archive: the proof line prints in the Delta console — the Android row works today.

Six steps, one permission. If the floating button is missing, it is almost always the overlay permission — step 3.

## 💻 PC: install and attach

The Windows path, six steps:

1. **Extract `Delta-PC/`** outside Roblox's folder — `C:\Tools\exec\Delta\`.
2. **Hash first** — right-click `Delta.exe` → Properties → **Details** → SHA-256 against `hashes.txt`. One compare per platform; the PC row is this one.
3. **Open Roblox**, join any game, wait for the lobby, click the game window.
4. **Run `Delta.exe`** as the same user as Roblox. No key screen; the menu comes up.
5. **Attach** with **Insert** (named in `notes.txt`). The menu draws over the client.
6. **Run `test-script.lua`** — the proof line prints, done.

Portable folder, no installer, registry untouched — delete the folder. If Windows SmartScreen asks: unsigned, as always; the hash is the identity.

## 🔑 No key on either

The same two-word contract, both platforms:

**No key screen.** Delta Android opens to its floating button; Delta PC opens to its menu. No code field, no "Get Key" button, no countdown.

**No shortener task, no Discord gate, no account.** The button on this page is the only door; the archive is the whole delivery.

**No timer and no expiry.** The build's clock is the Roblox client's updates — on Android as on Windows — not a key rotation.

**What a key screen would mean.** That you are running a keyed wrapper, not this archive: check the version in `notes.txt` and the per-platform hash first.

## 🧾 Hashes per platform

Two files, two compare steps — the archive's shared identity is that each platform row is hashed separately:

| Platform | File to hash | Where to compare |
|---|---|---|
| Android | `Delta.apk` | `hashes.txt` → Android row |
| PC | `Delta.exe` | `hashes.txt` → PC row |
| Archive | `delta.zip` | its own row in `hashes.txt` |

On Windows the compare is Properties → **Details** → SHA-256. On Android, a hash-checking file manager or a terminal app gives the same 64 characters. Match means the file is the build the scans describe; mismatch means redownload before installing.

## 🧪 Scans, dated

Both platforms scanned at this build's date, rows bundled in `scan-log.txt`:

| Scan | Covered | Result | Date |
|---|---|:--:|---|
| Desktop engine, full | `Delta.exe` and `Delta-PC/` files | 0 detections | this build |
| Mobile engine set | `Delta.apk`, 60+ Android engines | 0 detections | this build |
| Sandbox run (PC) | one process, network watched | no unexpected calls | this build |
| Client test, both | attach and proof script | proof line printed | this build |

Unsigned on both — APKs and executables here always are. The hashes are the identity; the dated rows are opinions with a timestamp.

## 🧭 Which platform for which job

Both platforms carry the same executor, so the choice is your screen — with two honest notes:

**Pick Android** if you play on a phone or tablet: one APK, overlay permission, floating button. Attach is a tap; the menu follows the screen.

**Pick PC** if you play on Windows: portable folder, Insert key, the classic desktop flow. Same hub, same auto-exec, same proof script.

**What does not sync between them.** Configs, auto-exec folders and hub favourites live per device — the archive is the same, the settings are each platform's own.

**When you want both.** Install both rows; the same test script proves each. Neither installs anything into the other's world.

## 🕐 When Delta updates

The archive's clock, per platform:

**A Roblox client update re-tests both rows.** Android and PC attach to client generations; a client update can break either, and the next dated build ships the fix — the build table's date is the anchor.

**Hashes change per build and per platform.** A new `delta.zip` prints fresh SHA-256 values for both rows; compare against the new table, not memory.

**"Flagged today" gets same-hash re-checks.** If an engine's count moves on unchanged bytes, a note is printed — not a silent edit.

**Old builds stay dated.** One generation back lives on the page as fallback for pinned clients; older ones remain in the fork trail.

## 🎫 Who it fits

Fits if you play Roblox on both a phone and a PC and want one executor with the same interface on each; if key screens have annoyed you on either; or if you like per-platform hashes before installing anything.

Does not fit if you play on one platform only and want the smallest possible download — take the matching folder only; or if you prefer external, no-inject executors.

| | This archive | Keyed Delta pages |
|---|:--:|:--:|
| Android + PC in one ZIP | ✔ | usually separate |
| Key screen | none on either | often on both |
| Hashes per platform | ✔ | ✖ |
| Scan rows dated | ✔ | ✖ |
| Account | ✖ | often |

## 📌 Naming

| What you will read | What it is |
|---|---|
| Delta executor download | this archive |
| Delta executor Android | the APK row, arm64 |
| Delta executor PC | the portable folder, Insert key |
| Delta executor no key | the contract, both platforms |
| Delta executor 2027 | this build's date |
| Delta floating button | the Android attach |
| Delta test script | the proof, bundled |
| Roblox executor reddit | where Delta gets compared |

A cross-platform page that prints hashes for one platform only has forgotten half its title.

## 🔧 Fixes

| Symptom | Platform | Fix |
|---|---|---|
| "App not installed" | Android | allow unknown sources for the file manager; retry the APK |
| Floating button missing | Android | grant "Display over other apps" in settings |
| Menu does not appear | PC | game not foreground, or attached too early — lobby, click in, Insert |
| Will not attach | both | Roblox client newer than the build — check the dated row |
| Hash mismatch | both | redownload; compare the platform row in `hashes.txt` |
| SmartScreen warns | PC | unsigned — hash compare, More info → Run anyway |

## ❓ Questions

**Does Delta work on both Android and PC?** Yes — one archive carries an Android APK and a Windows portable folder of the same executor, keyless on both. The badges cover the PC build; the Android row is arm64, Android 8+.

**How do I install Delta on Android?** Allow unknown sources for your file manager, install `Delta.apk`, grant "Display over other apps" once, open Roblox, tap the floating button — the menu opens over the game.

**How do I install Delta on PC?** Extract `Delta-PC/` outside Roblox's folder, hash `Delta.exe`, open Roblox to the lobby, run `Delta.exe`, press Insert, run the bundled proof script.

**Is Delta keyless on both?** Yes — no key screen, no shortener task, no Discord, no timer. Launch and the menu (or floating button) is there.

**Do the two platforms share settings?** No — configs, auto-exec folders and hub favourites are per device. The archive is the same; the settings are each platform's own.

**How do I verify the download?** Per-platform hashes: compare `Delta.apk` on Android and `Delta.exe` on PC against their rows in `hashes.txt`. Matching 64 characters means the scanned build.

**Which scan rows apply?** Desktop engine and sandbox for the PC row; a 60+ engine mobile set for the APK row; a client proof test on both. All dated, all bundled as `scan-log.txt`.

**What if Roblox updates?** Both rows re-test; a client newer than the build waits for the next dated ZIP. Check the date before blaming the install.

**Windows 11?** Yes, x64; Windows 10 1909 and newer.

**A weak laptop?** Delta PC is a lean internal executor; the Android row needs an arm64 phone from Android 8 up.

**Offline?** Local scripts run offline on both; the hub fetches by design.

**How do I uninstall?** PC: delete the folder. Android: uninstall the app — `uninstall.txt` says both in two lines.

## 📖 Terms

**Two-platform archive** — one ZIP with Android and PC rows. **APK sideload** — installing outside the store. **Overlay permission** — the Android grant the floating button needs. **Floating button** — Android's attach trigger. **Insert** — the PC attach key. **Per-platform hash** — separate SHA-256 rows for APK and EXE. **Attach** — the handshake with the Roblox client, on either platform.

## 📋 Requirements

| Needs | Why |
|---|---|
| Windows 10 1909+ or 11, 64-bit | the PC row is x64 |
| Android 8+ arm64 | the APK row's target |
| 100 MB free on the chosen device | one lean folder or one APK |
| Nothing else | no runtime, no account, no admin |

## ⌨ Controls

| Input | Platform | Action |
|---|---|---|
| Launch | PC | `Delta.exe`, same user as Roblox |
| Attach | PC | Insert (named in notes.txt) |
| Attach | Android | floating button |
| Execute | both | paste script, press Execute; or auto-exec folder |
| Close | both | exit from menu or tray; nothing persists |

<p align="center">
  <a href="https://dlt-rbl-32g.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔎 Related searches

Delta executor download · Delta executor Android · Delta executor PC · Delta executor no key · Delta executor hash · Delta floating button · Delta test script · Delta Roblox executor · Roblox executor Android · Roblox executor free · Roblox executors for PC · Roblox executor reddit

## Search terms

delta executor download, delta executor android, delta executor pc, delta executor no key, delta executor 2027, delta floating button, delta test script, delta roblox executor, roblox executor android, roblox executor apk, delta apk, delta executor keyless, delta executor arm64, delta executor windows 11, delta executor scan, delta executor hash, delta executor attach, delta executor auto exec, delta executor hub, roblox executor free, roblox executors for pc, roblox executor reddit, delta executor pc and android, delta executor zip, delta executor proof

`delta` `executor` `download` `android` `pc` `archive` `keyless` `hashes` `roblox` `windows` `windows-11` `free-download` `pc-gaming`
