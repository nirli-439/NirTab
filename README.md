<p align="center">
  <img src="docs/assets/icon.png" width="128" height="128" alt="NirTab App Icon">
</p>

<h1 align="center">NirTab</h1>

<p align="center">
  <strong>Every window, one keystroke away.</strong><br>
  A fast, native macOS <code>⌘Tab</code> window switcher and graphic window layout tool built in Swift with zero dependencies.
</p>

<p align="center">
  <a href="https://github.com/nirli-439/NirTab/releases"><img src="https://img.shields.io/github/v/release/nirli-439/NirTab?label=Release&color=5E5CE6" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-0A84FF?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple_Silicon_%26_Intel-Universal-30D158" alt="Universal Binary">
  <img src="https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white" alt="Swift 5">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
</p>

<p align="center">
  <a href="https://github.com/nirli-439/NirTab/releases"><strong>Download Latest Release</strong></a> ·
  <a href="#window-layouts">Window Layouts</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#built-in-tools">Tools</a> ·
  <a href="#build-from-source">Build</a>
</p>

---

Hold **⌘** and press **Tab** to see **every window of every app** — including minimized and hidden windows and apps with no open window — each with a live preview and Activity Monitor–style memory footprint. Release **⌘** to jump straight to the selected window (minimized windows restore automatically).

## Highlights

- **Windows-style `⌘Tab` switcher** — live previews via ScreenCaptureKit, saved thumbnails for minimized windows, memory usage (orange at 2 GB+), and badges for minimized, hidden, and windowless apps.
- **Graphic Window Layouts menu** — click a mini-display tile in the quick picker or browse 144 actions grouped into visual categories with exact procedural screen icons.
- **Multi-display window controls** — snap to halves/thirds/quarters/sixths/eighths/ninths/twelfths/sixteenths, send windows to neighboring displays, or swap front windows across displays.
- **Capture & Annotate (`⌘⇧4`)** — Retina multi-display capture with crosshair, magnifier, Markup-style editor, Vision OCR text copy, and instant copy/save.
- **All-in-one menu bar toolkit** — Battery Health monitor, Clipboard History (`⌥⌘V`), Document-to-Markdown converter, Coffee Break timer, Pomodoro, Keep Mac Awake, and optional AI app shortcuts.
- **Zero dependencies, native Swift** — self-updating, lightweight, and keeps Accessibility & Screen Recording permissions across releases.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/assets/window-layouts.png" height="360" alt="Graphic Window Layouts Menu"><br>
      <sub><strong>Graphic Window Layouts</strong> — visual quick picker & categorized mini-screen icons</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/assets/capture-editor.png" height="360" alt="Capture and Annotate Editor"><br>
      <sub><strong>Capture &amp; Annotate</strong> — macOS Markup-style editor with arrows, shapes, text &amp; OCR</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/assets/settings.png" height="360" alt="NirTab Settings"><br>
      <sub><strong>Settings</strong> — shortcuts, switcher style, background, and layout presets</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/assets/setup.png" height="360" alt="Setup Checklist"><br>
      <sub><strong>Setup Checklist</strong> — live verification for permissions and shortcut health</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/assets/battery.png" height="300" alt="Battery Health Popup"><br>
      <sub><strong>Battery Health</strong> — charge, health, mAh capacities, cycles &amp; wattage</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/assets/clipboard.png" height="300" alt="Clipboard History"><br>
      <sub><strong>Clipboard History</strong> — recent &amp; pinned text, images, and file references</sub>
    </td>
  </tr>
</table>

## Install

> Requires **macOS 14 or later** (Apple Silicon or Intel). Quit other `⌘Tab` switchers such as AltTab first.

1. Download `NirTab-<version>.zip` from [Releases](https://github.com/nirli-439/NirTab/releases), unzip it, and move `NirTab.app` to `/Applications`.
2. On first launch, right-click → **Open** (the app is self-signed, not notarized, so Gatekeeper asks once).
3. Complete the **Setup Checklist** — each item is verified by a fresh process so macOS permission glitches are caught immediately:
   - Accessibility
   - Screen Recording
   - Keyboard shortcut active
   - Installed in Applications
   - Launch at login *(optional)*

   Reopen anytime from **menu bar → More Tools → Setup Checklist…**.

## Use

### Switcher Shortcuts

| Key (while holding `⌘`) | Action |
| --- | --- |
| `Tab` / `⇧Tab`, `→` / `←` | Next / previous window |
| `↑` / `↓` | Move one row in the switcher grid (wrapping within the column) |
| `W` | Close window |
| `M` | Minimize / restore window |
| `F` | Maximize / restore window size |
| `H` | Hide app |
| `Q` / `⇧Q` | Quit app / force quit app *(unsaved work is lost)* |
| Release `⌘` / `Esc` | Switch to selected window / cancel |

**Mouse:** hover a tile to select it and reveal quick-action buttons (close, minimize/restore, maximize, quit, and force quit). Click a tile to switch to it.

### Window Movement Shortcuts

| Shortcut | Action |
| --- | --- |
| `⌥⌘` + `←` `→` `↑` `↓` | Snap front window to the left / right / top / bottom half of its display |
| `⌃⌥⌘` + `←` `→` `↑` `↓` | Move front window to the nearest display in that direction (preserves size & relative position) |
| `⌃⌥⌘S` | Swap front window with the top window on the other display (cycles right on 3+ displays) |

**Five custom shortcuts:** **Settings → Custom shortcuts** lets you bind any window action to a custom combo (`⌘`, `⌥`, or `⌃`, optionally `⇧`, plus a key). Custom slots take priority over built-in movement shortcuts; if two slots share the same keys, the first wins.

*(Some macOS apps restrict how their windows may be moved or resized.)*

## Window Layouts

Open **menu bar → Window Layouts** for a **visual icon grid** of the most-used snaps (halves, quarters, thirds, maximize, almost maximize, center, and tile all) — hover any tile to see its tooltip and click to snap instantly.

Below the quick grid, all **144 layout actions** are grouped into clean visual submenus, each drawn with a live template mini-screen icon matching its exact target geometry:

| Group | Includes |
| --- | --- |
| **Halves & Quarters** | Left/right/center/top/bottom halves, four corners |
| **Thirds & Fourths** | Horizontal & vertical thirds/two-thirds, fourths, three-fourths |
| **Sixths & Eighths** | Grid sixths/eighths and vertical slices |
| **Ninths & Corner Thirds** | Full 3×3 grid plus corner thirds |
| **Twelfths & Sixteenths** | Full 4×3 and 4×4 tiling grids |
| **Size & Position** | Maximize, almost maximize, center, resize/step, double/halve, move to edges, restore |
| **Tile & Stack** | Tile all / active app / rows / columns, cascade, reverse, cycle stacked windows |
| **Displays** | Next/previous display, swap displays, jump to Display 1–9 |

In **Settings → Window layouts** you can:
- Record, reset, or clear a keyboard or mouse-button shortcut for any action.
- Switch between **Rectangle**'s recommended defaults and the **Spectacle** preset (existing `⌥⌘` and `⌃⌥⌘` arrow shortcuts keep priority where they overlap).
- Set a **screen-edge gap** (`0–60 pt`), configure row/column tiling limits, and ignore specific apps.
- Enable **Snap windows by dragging to screen edges** (off by default) for a live blue drop footprint while dragging a title bar.

### Automation URL Scheme

Trigger any layout action or built-in tool without activating NirTab:

```bash
open -g 'nirtab://execute-action?name=left-half'
open -g 'nirtab://execute-action?name=tile-all'
open -g 'nirtab://capture'
open -g 'nirtab://battery'
```

## Built-in Tools

- **Capture & Annotate…** (`⌘⇧4` or `nirtab://capture`) — captures every display at Retina resolution with a dim overlay, crosshair coordinates, pixel magnifier, and drag-to-select across displays (click or `Return` captures the display under the pointer; `Esc` cancels). The native Markup-style editor provides Arrow (`A`), Rectangle (`R`), Oval (`O`), Text (`T`), Crop (`C`), 3 line widths, shadow levels, 8 colors, Undo (`⌘Z`), Clear All, red trash discard, **Copy** (`⌘C`), **Save…** (`⌘S`), and **Copy Text** (macOS Vision OCR). Independent implementation inspired by Capso's workflow; no Capso BSL source is used.
- **Convert Copied Document** (menu bar → Tools) — copy a file in Finder (`⌘C`), then choose **Copy as Markdown**, **Save as .md Next to File**, or **Save as .md and Open**. Supports Word, PowerPoint, Excel, text-based PDF, RTF, EPUB, CSV, and OpenDocument (including multiple files at once). Powered locally by [anydoc](https://github.com/firecrawl/anydoc) (MIT, by Firecrawl) via Node.js (`npm install -g @firecrawl/anydoc`, or `npx @firecrawl/anydoc` automatically). Scanned PDFs also offer **OCR & Copy as Markdown**, which uploads the file to Firecrawl Parse; nothing is uploaded otherwise.
- **Coffee Break** (menu bar → Tools) — standalone 5-, 10-, or 15-minute break cup with countdown, pause/resume, restart, cancel, and end popup + sound. Does not start a focus session or keep the Mac awake.
- **Battery Health…** (menu bar → More Tools, or `nirtab://battery`) — coconutBattery-style popup showing current charge, health (full charge / design capacity), mAh capacities, cycle count, temperature, voltage, and adapter wattage, refreshing every 10 seconds while open. Independent Mac monitor (no proprietary code, iOS device monitoring, or history).
- **Install DisplayLink Manager…** (menu bar → More Tools) — opens Synaptics' official macOS downloads page without silently installing drivers.

### Experimental Features

Toggle from **menu bar → Experimental** *(clipboard history and Pomodoro are off by default)*:

- **AI app icons** *(on by default)* — Claude, ChatGPT, Gemini, and ArtCraft icons in the menu bar. Click to open; if missing, NirTab can download from the official source, verify Gatekeeper (signed + notarized), install to `/Applications`, and launch (Gemini opens `gemini.google.com`).
- **Clipboard history** (`⌥⌘V`) — stores up to 50 recent and 20 pinned items (16 MB max per capture) including text, images/media, and file references. Stored **unencrypted** in `~/Documents/NirTab/Clipboard/` (file entries reference originals instead of duplicating them). Includes an optional **Clipboard Menu-Bar Icon**.
- **Auto-copy screenshots (`⌘⇧3`)** — with Clipboard history enabled, full-screen captures copy straight to the clipboard and history instead of cluttering the Desktop. Turn off to restore macOS's default behavior. (`⌘⇧4` opens Capture & Annotate; `⌃⌘⇧3/4` still use macOS's built-in clipboard capture.)
- **Pomodoro timer** — separate menu-bar countdown icon with focus/break controls and a coffee popup when focus ends.
- **Keep Mac awake** — optional cup icon inspired by Caffeinate (MIT). Click to toggle sleep prevention; right-click for independent display/idle/disk/system options and optional 15 min – 8 hr / custom auto-off timers.

## Settings & Updates

Open **menu bar → Settings…** (`⌘,`) to customize:
- Hold key (`⌘` / `⌥` / `⌃`), minimized-window placement, hidden/windowless app visibility, and excluded apps.
- Previews and memory toggles, tile size, and which screen opens the switcher.
- Switcher style: auto-fit grid, compact list, or custom grid (1–8 windows per row).
- Switcher background: pick a custom image (stored as a resized local copy) or restore default glass.
- Window movement shortcuts, five custom bindings, and per-action layout shortcuts.
- Launch at login.

**Updates:** **menu bar → Check for Updates…** downloads the latest release, replaces `/Applications/NirTab.app`, and restarts while preserving Accessibility and Screen Recording grants (same bundle ID, signing certificate, and path). Local builds show **Update (rebuild from source)** instead.

## Build from Source

```bash
./build.sh            # build, install to /Applications, and restart
./build.sh --release  # universal build + NirTab-<version>.zip (used by CI)
```

### Verification & Self-Tests

```bash
/Applications/NirTab.app/Contents/MacOS/NirTab --list                    # switcher entries, memory & previews
/Applications/NirTab.app/Contents/MacOS/NirTab --test-layout             # layout geometry & shortcut lookup
/Applications/NirTab.app/Contents/MacOS/NirTab --test-rectangle-ui       # all 144 layout menu actions & Settings
/Applications/NirTab.app/Contents/MacOS/NirTab --test-recorder           # shortcut recorder check
/Applications/NirTab.app/Contents/MacOS/NirTab --test-background         # background image import/resize
/Applications/NirTab.app/Contents/MacOS/NirTab --test-extras             # clipboard & timer checks
/Applications/NirTab.app/Contents/MacOS/NirTab --test-caffeinate         # sleep assertion & menu checks
/Applications/NirTab.app/Contents/MacOS/NirTab --test-coffee-break       # break timer & popup check
/Applications/NirTab.app/Contents/MacOS/NirTab --test-battery            # battery parsing & refresh lifecycle
/Applications/NirTab.app/Contents/MacOS/NirTab --test-capture            # annotation & OCR checks
/Applications/NirTab.app/Contents/MacOS/NirTab --snapshot-ui /tmp/ui     # render all windows, light + dark, to PNG
/Applications/NirTab.app/Contents/MacOS/NirTab --test-docconvert ~/Downloads/some.docx
/Applications/NirTab.app/Contents/MacOS/NirTab -layout list --test-styles
swift re/e2e.swift                                                       # live minimize → preview → restore
swift re/move-e2e.swift --rectangle --rectangle-url                      # live snaps, displays & URL action
```

## Releasing

Push a tag or run the **Release** workflow manually with a version number:

```bash
git tag v0.22 && git push origin v0.22
```

`.github/workflows/release.yml` builds a universal binary on a macOS runner, signs it, smoke-tests it, and publishes `NirTab-<version>.zip` to GitHub Releases.

### Code Signing

All releases must share the same certificate so macOS preserves permissions across updates. CI reads:
- `SIGNING_CERT_P12` — base64-encoded `.p12`
- `SIGNING_CERT_PASSWORD` — its password

Keep a backup of your `.p12`. To generate one for a fork:

```bash
openssl req -x509 -newkey rsa:2048 -keyout k.pem -out cert.pem -days 7300 -nodes -subj "/CN=NirTab Signing" \
  -addext "keyUsage=critical,digitalSignature" -addext "extendedKeyUsage=critical,codeSigning"
openssl pkcs12 -export -inkey k.pem -in cert.pem -out nirtab.p12 -name "NirTab Signing" && rm k.pem
security import nirtab.p12 -T /usr/bin/codesign                 # local builds
base64 -i nirtab.p12 | gh secret set SIGNING_CERT_P12           # CI
gh secret set SIGNING_CERT_PASSWORD
```

## How It Works

- **Window list:** each app's Accessibility tree (`kAXWindowsAttribute`), ordered by the window server's z-order (`CGWindowListCopyWindowInfo`).
- **Window IDs:** `_AXUIElementGetWindow` — the one private call NirTab uses (stable for 10+ years and standard across macOS window managers).
- **Previews:** ScreenCaptureKit. Since macOS cannot capture minimized windows (error `-3811`), NirTab caches each window while visible (on app switch, every 20 s for the frontmost app, and right before minimizing) under `~/Library/Caches/NirTab/thumbs/`.
- **Memory:** `proc_pid_rusage` physical footprint summed per app via `responsibility_get_pid_responsible_for_pid` (~15 ms total, covering Chrome tabs, Electron renderers, and XPC helpers).
- **Keys:** a `CGEventTap` intercepts `⌘Tab` before the system switcher; a 2-second watchdog restores a disabled tap or retries a failed one.

### Known Limits

- **Current Space only** (windows on other desktops require fragile private SkyLight APIs).
- No search-as-you-type in the switcher yet.

## Credits

- Inspired by [AltTab](https://github.com/lwouis/alt-tab-macos) (GPL-3.0). Independent reimplementation; contains no AltTab code or artwork.
- Window-layout behavior independently implemented based on [Rectangle](https://github.com/rxhanson/Rectangle) (MIT); no Rectangle source or artwork is included.
- Document conversion powered by [anydoc](https://github.com/firecrawl/anydoc) (MIT, by Firecrawl).

## License

[MIT](LICENSE)
