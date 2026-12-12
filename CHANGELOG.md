# Changelog

Release notes for each Inkpulse version, newest first. Added by the release script.

## 0.1.9 - 2026-12-12

- Taskbar fullscreen avoidance & layer control: anchored the taskbar pill directly on the Windows taskbar Z-order band and added a 3-mode "Window layer" setting ("Follow taskbar", "Lower in fullscreen", "Always on top") so the pill automatically hides and yields clicks during fullscreen games/videos or auto-hidden taskbars

## 0.1.8 - 2026-12-11

- Zero-prompt administrator auto-start: added "Run as administrator" in Settings › General (aligned with Inkway's TUN elevation), automatically registering a `RunLevelHighest` Windows Task Scheduler logon task so motherboard fans, CPU SMU temperatures/power and ETW FPS work immediately at sign-in without a UAC prompt
- Seamless elevation handover & updates: pre-window `--takeover` elevation handover on manual launch, zero-prompt window activation across UAC when already running in the tray, and preserved administrator elevation across silent in-app updates

## 0.1.7 - 2026-12-11

- Tray & taskbar hover cards: removed redundant "Right-click for the menu" and "Click to open · right-click to choose what shows" hint lines so hover tooltips and cards display clean telemetry readings only

## 0.1.6 - 2026-12-11

- Tray & taskbar right-click popups: aligned tray menu typography (`15 px Bold` items, `18 px` icons, `26 px` display headline, `14 px` mono chips, tilted quit-confirm card) 1:1 with Inkway, and unified both the tray popup and taskbar control right-click chooser to sit `18 DIP` above the taskbar (`ShadowY = 10`)
- Smooth telemetry refresh & fan animation: replaced XAML `Storyboard.SpeedRatio` with a monotonic forward phase integrator (`FanSpinner`) that smoothly eases RPM transitions and preserves rotation angles across rebuilds so fans never jump backward, buffered transient 1–3 tick Super I/O dropouts to prevent false page rebuilds, and locked `MinWidth` on big numbers, throughput headers and process tables to eliminate digit-change jitter
- Split left/right independent scrollbars: replaced single whole-page scrolling with independent left and right pane scrollbars (preserving scroll positions across setting toggles and card zoom transitions) on Processes, Overlay, Taskbar, Alerts and All Sensors
- All Sensors browser redesign: rebuilt All Sensors into a fast two-pane browser with a persistent left filter & hardware directory sidebar (instant search, Key metrics vs All details mode collapsing 40+ per-core/thread sub-rows by default with 1-click per-group expand, Taskbar/Overlay pinned filters, and live group readings) paired with high-contrast sensor cards on the right

## 0.1.5 - 2026-12-11

- Overlay drag & lock companion: replaced the embedded top drag bar with a smart-positioned floating companion window ("Hold overlay to drag" hint + 1-click Lock button) that adapts to screen quadrant and overlay aspect ratio, enforced strict screen-edge clamping so the overlay never moves off-screen, and enabled flush `Y = 0` top-edge placement and bottom-right corner drag-resizing
- Precision desktop positioning: added a "Flush to screen edge" (`0 px` margin) toggle alongside the 6 preset spots, 1-click Horizontal Center / Vertical Center and single-axis edge-snap buttons, an interactive Desktop Position Mini-Map showing live pixel distances to all 4 screen edges, and manual `X` / `Y` target coordinate inputs
- Custom overlay layout & style studio: added independent readout font size (`9–28 px`), custom width & height (`Auto` or exact DIPs), spacing & padding controls, 1-click sharp (`0 px`) vs rounded corner presets, adjustable border thickness (`0.5–6.0 px`), interactive ColorPicker flyouts for background/border/value/label/accent colors, pointer drag-and-drop list sorting, and a 2D multi-row Custom Layout Studio
- Settings: moved the "Check GitHub for new releases" auto-update toggle from General into the About Inkpulse card

## 0.1.4 - 2026-12-11

- In-game overlay mode: added a native DirectX 11 and DirectX 12 (`D3D11On12`) graphics hook (`InkpulseOverlay64/32.dll` + `WH_GETMESSAGE` helpers) that streams the live HUD via lock-free shared memory inside fullscreen and exclusive-fullscreen games, with QPC FPS / 1% Low / frame-time telemetry fallback, seamless desktop handoff, an opt-in game `.exe` whitelist with 1-click running-window detection, and an Anti-Cheat Guard that automatically skips protected competitive titles
- Customizable HUD overlay: added 5 visual skins (Ink sticker, Frosted glass, Cyber neon, Light paper, Minimal HUD), 5 layouts (Grouped list, Multi-column grid, Dashboard + live graph, Horizontal bar, Hero focus), continuous 65%–175% scaling, `#1, #2…` element slot ordering, fixed-width zero-jitter metric slots, and an unlocked Drag Position Mode with 1-click Lock and persistent desktop coordinate restoration
- UI, typography & localization alignment: aligned Simplified Chinese, Traditional Chinese, Japanese, and English terminology (`Auto`, `Solid`, `Glass`, `Live`, `Accent color`), surface/border contrast, CJK font fallback and title weights, and searchable custom dropdown menus 1:1 with Inkway
- Tray & taskbar popups: increased Glass-mode surface opacity on the tray right-click menu, quit confirmation sticker, and taskbar hover/right-click popups so text stays crisp over bright desktop wallpapers

## 0.1.3 - 2026-12-11

- Localization: added full multi-language UI translations (Follow system, English, Simplified Chinese, Traditional Chinese, and Japanese) across all pages, sensors, tray menu, taskbar pill/popups, and OSD overlay with instant live switching in Settings › General
- Overlay: fixed right/bottom content clipping at Large (1.25×) scale and in One-line mode, restored the 3×2 screen-corner position grid, and reduced corner position switching latency to under 15 ms
- Tray menu: floated the "Quit Inkpulse?" confirmation card as an opaque sticker directly above the stationary Quit row without clipping or shifting menu height
- CPU & motherboard sensors: added AMD Zen 4/5 SMU (`VDDCR`, `Core Power`, `TDC`, `EDC`, CPU sub-hardware) and Gigabyte AM5 ITE Super I/O `VIN0` fallback support so `Vcore` reads accurately when running as administrator with PawnIO

## 0.1.2 - 2026-12-11

- Switches: aligned `InkSwitch` (52×30 track, 20×20 concentric knob) and `InkTraySwitch` (48×28 track, 18×18 concentric knob) with right-aligned checked margins and a crisp 1.5 px light-theme off-knob outline so checked switch knobs are never clipped on the right
- Taskbar popups: moved the taskbar pill's hover summary card and right-click "Choose what to show" picker into dedicated frameless `HWND_TOPMOST` tool windows with an opaque `Sticker` card, scrollable sensor list, and active topmost watchdogs so they always stay above foreground apps, the taskbar, the OSD overlay, and other always-on-top controls

## 0.1.1 - 2026-12-11

- Theme & accent colours: switching the accent colour now updates the entire app immediately in place across Solid and Glass materials in both Dark and Light themes, including the title and status bar edges, Home and CPU cards, sparklines and thread tiles, Fans & board team tags, sliders, search highlights, pin buttons, the taskbar pill and right-click chooser, the tray icon, and the window icon
- Processes: added a full live process manager page (from Home › Who's busy, Ctrl K, or the tray menu) with instant search, grouped expandable apps or flat PID view, live CPU/GPU/RAM/Disk/Network sorting, WMI-free executable path and command-line inspection, safe End process / End process tree termination with critical-process protection, Priority classes, EcoQoS Efficiency mode, and topology-aware CPU core affinity
- Taskbar control & status bar: locked per-sensor slot widths with worst-case monospace templates so the taskbar pill and bottom status chips never jitter horizontally when digit counts change

## 0.1.0 - 2026-12-11

- First public release of Inkpulse: live Windows hardware and system monitoring for CPU, GPU, memory, NVMe/SATA drives, motherboard fans and voltages, physical network adapters, power/battery, and busiest processes
- Bundled universal WHQL-signed PawnIO sensor driver (v2.2.0): optionally installed in the setup wizard or with one click inside Settings › About and Fans & board to unlock ring-0 CPU SMU temperatures/power and motherboard Super I/O fan headers without winget
- Smart fan and board detection: Home, Fans & board, and sensor pickers automatically show only detected fans, valid board temperatures, and readable voltage rails
- Customisable Home board: pick which cards appear on Home from the bottom status bar ("Cards") or Settings › General, with automatic fluid reflow
- Taskbar control: 36 px taskbar pill aligned 1:1 with Inkway, sharing non-overlapping slots with Inkway and supporting drag-to-reorder, heat colouring, hover summary cards, and right-click pin editing
- Game overlay, alerts and CSV recording: always-on-top OSD (Ctrl Shift O) with ETW FPS and frame-time tracking, configurable alert rules with notifications and pill flashes, and marker-enabled CSV logging
- Solid and Glass materials across Dark and Light themes, with five accent presets and clean hover animations
- In-app self-updater: automatically checks 0xnoahzhu/inkpulse-release (latest.json), verifies size and SHA-256, and installs updates silently

