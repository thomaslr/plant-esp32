# Changelog

All notable changes to the Plant ESP32 firmware and web dashboard will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.61] - 2026-12-07

### 🐛 Bug Fixes
- **Daily Watering Limit Display**: Fixed a startup race condition where `#pump-daily` briefly showed the fallback `93s` max until the next 60s poll or tab switch (`app.js`). Added `daily_max_sec` to `PumpView` in `/api/status` (`api.rs`, `web.rs`) and re-rendered pump status immediately whenever config is loaded or saved.

---

## [0.2.60] - 2026-11-26

### 🌐 Reliable Web UI Delivery & Distinct HTTP Activity LED
- **Demand-Based Wi-Fi Wake During HTTP Sessions**: Temporarily switches Wi-Fi power-save to `WIFI_PS_NONE` upon incoming HTTP activity (`notify_web_access()`) and automatically restores `WIFI_PS_MIN_MODEM` after 15 seconds of HTTP idle (`wifi.rs`, `led.rs`). Eliminates DTIM sleep latency spikes during multi-asset browser page loads while preserving idle power savings.
- **Hardened HTTP Socket & Caching**: Added `Content-Length`, firmware-versioned `ETag` (`304 Not Modified`) validation for static assets, and a 15-second `SO_SNDTIMEO` socket send timeout (`web.rs`), preventing `net::ERR_CONNECTION_RESET` mid-stream resets on 2.4 GHz packet retransmissions.
- **Distinct HTTP Access LED Pattern**: Replaced the HTTP access double-pulse (which closely resembled the 2-beat idle heartbeat) with a rapid 5-blip "network activity flutter" (`30ms ON / 35ms OFF × 5`, `250ms` pause) in `led.rs`.

---

## [0.2.59] - 2026-11-18

### 📉 Reduce Persistent Sensor History to 10 Records
- **Micro-Footprint NVS Flash Storage**: Reduced `MAX_HISTORY_CAPACITY` from 150 to 10 records (`570 B` total), cutting NVS partition occupancy to ~2.3% and minimizing copy-on-write sector wear (`reading.rs`, `api.rs`).
- **Minimal Heap Usage**: Dropped JSON serialization allocation from ~10.8 KB to <1 KB during sensor logging and web retrieval, giving maximum free heap headroom to TLS, HTTP, and Wi-Fi drivers.
- **Web Dashboard Synchronisation**: Updated telemetry history badge (`Capacity: 10 in Flash`) and log selection dropdown to 5 and 10 records (`index.html`, `app.js`).

---

## [0.2.58] - 2026-11-16

### 🪶 Free 20 KB Heap for GitHub HTTPS OTA Streaming
- **On-Demand OTA Check Thread**: Reduced the permanent `OtaCheckWorker` sleep loop stack from `16 KB` to `4 KB`, spawning the `16 KB` `OtaCheckOnce` TLS worker only during the brief boot/nightly check (`ota.rs`).
- **Trimmed OTA Download Buffers**: Reduced `OtaDownload` thread stack from `20 KB` to `16 KB` (`web.rs`) and `update_from_url()` RX/chunk buffers from `4096` to `2048` bytes (`ota.rs`), preventing `Dynamic Impl: alloc(1736 bytes) failed` (`-0x7F00`) during TLS record reads.

---

## [0.2.57] - 2026-11-16

### 🛡️ Pause Sensor NVS History Writes During OTA
- **Prevent Mid-OTA Heap Exhaustion**: Pause the periodic sensor reading and `save_history()` (10.8 KB allocation + NVS flash write) loop in `main.rs` while `ota::is_ota_in_progress()` is `true`, eliminating the `10800 bytes` OOM abort at ~700 KB during GitHub HTTPS OTA downloads.
- **Yield Watchdog & Speed Up RSA Verify**: Yield 1 ms every 8 chunks in `update_from_url()` so `IDLE0` feeds the task watchdog during flash writes, and tune `CONFIG_MBEDTLS_MPI_WINDOW_SIZE=4` in `sdkconfig.defaults` for faster 4096-bit RSA verification.

---

## [0.2.56] - 2026-11-16

### 🔒 GitHub HTTPS OTA TLS Heap Optimization
- **Fix 4096-bit RSA Verification Failure (`0x4290`) on GitHub CDN Redirects**: Enabled `CONFIG_MBEDTLS_DYNAMIC_BUFFER=y`, `CONFIG_MBEDTLS_DYNAMIC_FREE_CONFIG_DATA=y`, `CONFIG_MBEDTLS_DYNAMIC_FREE_CA_CERT=y`, `CONFIG_MBEDTLS_ASYMMETRIC_CONTENT_LEN=y` (`4096` TX buffer), and `CONFIG_MBEDTLS_MPI_WINDOW_SIZE=2` in `sdkconfig.defaults` to prevent `MBEDTLS_ERR_MPI_ALLOC_FAILED` during 4096-bit RSA verification of `release-assets.githubusercontent.com`.
- **Reduce OTA Thread Stack Footprint**: Trimmed `OtaCheckWorker` stack from `24 KB` to `16 KB` and `OtaDownload` stack from `32 KB` to `20 KB`, and reduced `update_from_url()` HTTP RX buffer from `8192` to `4096` bytes (`ota.rs`, `web.rs`).

---

## [0.2.55] - 2026-11-16

### ⚡ Non-Blocking Incremental OTA Flash Erase
- **Watchdog Timeout Prevention in OTA**: Switched `EspOta::initiate_update()` to `EspOta::initiate_update_with_known_size()` using the HTTP `Content-Length` header in `update_from_url()` and `flash_stream()`. This prevents ESP-IDF from executing a synchronous 10-second erase of the entire 1,984 KB partition at the start, preventing FreeRTOS Task Watchdog resets during OTA updates (`firmware-rust/plant-firmware/src/ota.rs`).

---

## [0.2.54] - 2026-11-16

### 🔄 Dual-OTA Verification Test
- **Over-The-Air Switch Verification**: Test payload to verify alternating dual-slot OTA execution (`ota_0` -> `ota_1`).

---

## [0.2.53] - 2026-11-16

### 📊 Telemetry Chart Tooltip Fix
- **Chart Tooltip Positioning**: Fixed `.chart-tooltip` clipping above the top edge of `.chart-container` by changing its vertical transform from `-120%` to `0` (`data/style.css`) and clamping horizontal placement against `tooltip.offsetWidth` at `top: 10px` (`data/app.js`).

---

## [0.2.52] - 2026-11-16

- Sync header with TimeStation: remove clock badge, add live uptime badge and GitHub link

---

## [0.2.60] - 2026-11-26

### 🌐 Reliable Web UI Delivery & Distinct HTTP Activity LED
- **Demand-Based Wi-Fi Wake During HTTP Sessions**: Temporarily switches Wi-Fi power-save to `WIFI_PS_NONE` upon incoming HTTP activity (`notify_web_access()`) and automatically restores `WIFI_PS_MIN_MODEM` after 15 seconds of HTTP idle (`wifi.rs`, `led.rs`). Eliminates DTIM sleep latency spikes during multi-asset browser page loads while preserving idle power savings.
- **Hardened HTTP Socket & Caching**: Added `Content-Length`, firmware-versioned `ETag` (`304 Not Modified`) validation for static assets, and a 15-second `SO_SNDTIMEO` socket send timeout (`web.rs`), preventing `net::ERR_CONNECTION_RESET` mid-stream resets on 2.4 GHz packet retransmissions.
- **Distinct HTTP Access LED Pattern**: Replaced the HTTP access double-pulse (which closely resembled the 2-beat idle heartbeat) with a rapid 5-blip "network activity flutter" (`30ms ON / 35ms OFF × 5`, `250ms` pause) in `led.rs`.

---

## [0.2.59] - 2026-11-18

### 📉 Reduce Persistent Sensor History to 10 Records
- **Micro-Footprint NVS Flash Storage**: Reduced `MAX_HISTORY_CAPACITY` from 150 to 10 records (`570 B` total), cutting NVS partition occupancy to ~2.3% and minimizing copy-on-write sector wear (`reading.rs`, `api.rs`).
- **Minimal Heap Usage**: Dropped JSON serialization allocation from ~10.8 KB to <1 KB during sensor logging and web retrieval, giving maximum free heap headroom to TLS, HTTP, and Wi-Fi drivers.
- **Web Dashboard Synchronisation**: Updated telemetry history badge (`Capacity: 10 in Flash`) and log selection dropdown to 5 and 10 records (`index.html`, `app.js`).

---

## [0.2.58] - 2026-11-16

### 🪶 Free 20 KB Heap for GitHub HTTPS OTA Streaming
- **On-Demand OTA Check Thread**: Reduced the permanent `OtaCheckWorker` sleep loop stack from `16 KB` to `4 KB`, spawning the `16 KB` `OtaCheckOnce` TLS worker only during the brief boot/nightly check (`ota.rs`).
- **Trimmed OTA Download Buffers**: Reduced `OtaDownload` thread stack from `20 KB` to `16 KB` (`web.rs`) and `update_from_url()` RX/chunk buffers from `4096` to `2048` bytes (`ota.rs`), preventing `Dynamic Impl: alloc(1736 bytes) failed` (`-0x7F00`) during TLS record reads.

---

## [0.2.57] - 2026-11-16

### 🛡️ Pause Sensor NVS History Writes During OTA
- **Prevent Mid-OTA Heap Exhaustion**: Pause the periodic sensor reading and `save_history()` (10.8 KB allocation + NVS flash write) loop in `main.rs` while `ota::is_ota_in_progress()` is `true`, eliminating the `10800 bytes` OOM abort at ~700 KB during GitHub HTTPS OTA downloads.
- **Yield Watchdog & Speed Up RSA Verify**: Yield 1 ms every 8 chunks in `update_from_url()` so `IDLE0` feeds the task watchdog during flash writes, and tune `CONFIG_MBEDTLS_MPI_WINDOW_SIZE=4` in `sdkconfig.defaults` for faster 4096-bit RSA verification.

---

## [0.2.56] - 2026-11-16

### 🔒 GitHub HTTPS OTA TLS Heap Optimization
- **Fix 4096-bit RSA Verification Failure (`0x4290`) on GitHub CDN Redirects**: Enabled `CONFIG_MBEDTLS_DYNAMIC_BUFFER=y`, `CONFIG_MBEDTLS_DYNAMIC_FREE_CONFIG_DATA=y`, `CONFIG_MBEDTLS_DYNAMIC_FREE_CA_CERT=y`, `CONFIG_MBEDTLS_ASYMMETRIC_CONTENT_LEN=y` (`4096` TX buffer), and `CONFIG_MBEDTLS_MPI_WINDOW_SIZE=2` in `sdkconfig.defaults` to prevent `MBEDTLS_ERR_MPI_ALLOC_FAILED` during 4096-bit RSA verification of `release-assets.githubusercontent.com`.
- **Reduce OTA Thread Stack Footprint**: Trimmed `OtaCheckWorker` stack from `24 KB` to `16 KB` and `OtaDownload` stack from `32 KB` to `20 KB`, and reduced `update_from_url()` HTTP RX buffer from `8192` to `4096` bytes (`ota.rs`, `web.rs`).

---

## [0.2.55] - 2026-11-16

### ⚡ Non-Blocking Incremental OTA Flash Erase
- **Watchdog Timeout Prevention in OTA**: Switched `EspOta::initiate_update()` to `EspOta::initiate_update_with_known_size()` using the HTTP `Content-Length` header in `update_from_url()` and `flash_stream()`. This prevents ESP-IDF from executing a synchronous 10-second erase of the entire 1,984 KB partition at the start, preventing FreeRTOS Task Watchdog resets during OTA updates (`firmware-rust/plant-firmware/src/ota.rs`).

---

## [0.2.54] - 2026-11-16

### 🔄 Dual-OTA Verification Test
- **Over-The-Air Switch Verification**: Test payload to verify alternating dual-slot OTA execution (`ota_0` -> `ota_1`).

---

## [0.2.53] - 2026-11-16

### 📊 Telemetry Chart Tooltip Fix
- **Chart Tooltip Positioning**: Fixed `.chart-tooltip` clipping above the top edge of `.chart-container` by changing its vertical transform from `-120%` to `0` (`data/style.css`) and clamping horizontal placement against `tooltip.offsetWidth` at `top: 10px` (`data/app.js`).

---

## [0.2.52] - 2026-11-16

### ⏱️ Header Uptime Badge & GitHub Link
- **Live Header Uptime Badge**: Replaced the header NTP clock badge with a live `⏱️` system uptime badge (`#uptime-badge`) that ticks every second using `tabular-nums` formatting (`data/index.html`, `data/app.js`, `data/style.css`).
- **GitHub Header Button**: Added a compact pill link to the `plant-esp32` GitHub repository directly in the dashboard header.

---

## [0.2.51] - 2026-11-15

### 🔢 Telemetry Log Row Index Column
- **Web Dashboard Table Index**: Added a `#` index column (`1`..`N`, newest first) before the `Time` column in the Recent Telemetry Readings table (`data/index.html`, `data/app.js`) without modifying the binary NVS format or JSON API.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=34` and Service Worker cache to `plant-esp32-v23`.

---

## [0.2.50] - 2026-11-14

### 📈 Sensor History Extension to 150 Samples & NVS Out-of-Space Protection
- **Extended Ring Buffer to 150 Lines**: Increased historical sensor log capacity from 100 to 150 readings (~25 hours of history at 10-minute intervals) without requiring partition table changes.
- **NVS Out-of-Space Safeguards**: Added `MAX_HISTORY_BLOB_BYTES` (8,550 bytes) hard ceiling and `SensorReading::encode_history_bounded()` to truncate older entries before serialization. Implemented automatic recovery in `storage.save_history()` that deletes the old blob and trims samples if NVS copy-on-write returns `ESP_ERR_NVS_NOT_ENOUGH_SPACE`.
- **API & UI Synchronization**: Updated `/api/sensor-log?n=` clamping to support up to 150 readings, added `150 readings (max)` option to the dashboard log view selector, and bumped Service Worker cache to `plant-esp32-v22`.

---

## [0.2.49] - 2026-11-12

- Fix laggy web UI: single-write HTTP responses with TCP_NODELAY, error propagation, more sockets with LRU purge, and sensor reads no longer hold the AppState mutex (new hw_lock).

---

## [0.2.48] - 2026-11-11

### 📄 Open-Source Dual Licensing (GPLv3 + CERN-OHL-S v2) & Commercial Option
- **Software & Firmware Licensing (`GPL-3.0-only`)**: Added [`LICENSE-SOFTWARE`](LICENSE-SOFTWARE) covering `firmware-rust/`, `data/`, `installer/`, and `scripts/`, along with Cargo manifest metadata in `plant-core` and `plant-firmware`.
- **Hardware & Enclosure Licensing (`CERN-OHL-S-2.0`)**: Added [`LICENSE-HARDWARE`](LICENSE-HARDWARE) (CERN Open Hardware Licence v2 – Strongly Reciprocal) covering KiCad PCBs (`pcb/`) and 3D printable enclosures (`enclosure/`).
- **Commercial Licensing & Trademark Notice**: Added root [`LICENSE`](LICENSE) overview and updated `README.md` and embedded web dashboard footer with dual-license attribution and commercial licensing inquiry details.
- **PWA Asset Refresh**: Bumped Service Worker cache to `plant-esp32-v21`.

---

## [0.2.47] - 2026-11-11

### 🎯 Soil Moisture Dial Health Zones & Trigger Setpoint Indicator
- **Optimal Range Driven Dial Zones**: Decoupled the Soil Moisture dial health bands from `trigger_threshold`. The **RED** band strictly marks moisture below `optimal_min` (`0%` to `optimal_min`), **GREEN** marks the optimal band (`optimal_min` to `optimal_max`), and **BLUE** marks saturated soil (`optimal_max` to `100%`).
- **Auto-Watering Trigger Setpoint Marker (`▼`)**: Added `#marker-soil-trigger` to the Soil Moisture SVG dial (`renderSoilTriggerMarker`), plotting an amber radial notch across the track plus an outer inward-pointing triangle pointer (`▼`) with hover tooltip at the exact `trigger_threshold` percentage.
- **Status Badge & Hint Alignment**: Updated `updateTelemetryUI` status badge classification so RED danger alerts align with `< optimal_min` (`Dry - Water Needed` / `Dry - Below Optimal`) and `>= optimal_min && < trigger_threshold` reports `Watering Triggered` (`badge-warning`), alongside clearer Threshold settings hints.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=32` and Service Worker cache to `plant-esp32-v20`.

---

## [0.2.46] - 2026-11-11

### ⏱️ 1.0s Soil Probe Settling & 50Hz/60Hz AC Ripple Rejection
- **Extended 1000ms Analog Warm-Up**: Extended probe power-on settling delay from 150ms to 1000ms (1.0 second), guaranteeing complete dielectric saturation, filter capacitor plateauing, and full cable capacitance charging across all probe clones and soil types.
- **25ms Sub-Sample Spacing with AC Ripple Rejection**: Spaced 10 ADC conversions 25ms apart (spanning 225ms across multiple full 50Hz and 60Hz AC line cycles). Median outlier rejection eliminates electromagnetic hum from nearby grow lights and USB power adapters.
- **Responsive Sampling UI Indicator**: Updated sample button loading text to "Stabilizing & Sampling..." and refreshed calibration guide tooltips to reflect the 1.0s stabilization window.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=31` and Service Worker cache to `plant-esp32-v19`.

---

## [0.2.45] - 2026-11-10

### 🧪 Canonical Analog Settling Time & Dynamic Dial Calibration
- **Unified Hardware Sampling & 150ms Settling Warm-Up**: Replaced the disparate 30ms fast read with a canonical 150ms analog settling period and 10-sample median filter (`read_soil_moisture_raw`). Calibration sampling and periodic background monitoring now use the identical physical sampling routine, completely eliminating voltage divergence between calibration and monitoring.
- **Dynamic Frontend Dial Calibration**: Updated dashboard telemetry pipeline to compute moisture percentage dynamically from `soil_raw` using currently active `dry_adc` and `wet_adc` calibration baselines, ensuring manual calibration adjustments immediately update the gauge dial without delay.
- **Instant Backend History Recalculation**: Updated `POST /api/config` and `/api/sensor/soil/sample` to immediately recompute `soil_percent` on the latest telemetry history entry, ensuring `/api/status` instantly reflects new calibration thresholds.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=30` and Service Worker cache to `plant-esp32-v18`.

---

## [0.2.44] - 2026-11-10

### 🎯 Clear & Unambiguous Calibration Action Buttons
- **Eliminated Confusing Parenthetical Live Voltage**: Removed dynamic live telemetry millivolts `(xxx mV)` from inside the "Sample Now" buttons. Buttons now display a clean, unambiguous `[ 📍 Sample Now ]` action label.
- **Removed Misleading Telemetry Overwrite**: Decoupled background sensor telemetry updates from calibration button DOM elements, preventing live soil moisture fluctuations from creating the illusion that calibrated baseline voltages were lost or modified.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=29` and Service Worker cache to `plant-esp32-v17`.

---

## [0.2.43] - 2026-11-10

### 🛡️ Enhanced Settings Flash Persistence & Calibration Precision
- **Direct NVS Calibration Auto-Save**: "Sample Now" calibration takes a 15-reading median sample and commits directly to hardware NVS flash (`soil_dry` / `soil_wet`) with zero dependency on full settings form submission.
- **Native 1-mV ADC Resolution (`step="1"`)**: Input elements accept full-precision ADC millivolts without triggering browser validation step mismatches.
- **Live Animated Pin Indicator**: Dynamic active sampling animation transitioning between glowing emerald green and golden yellow during sampling.
- **OTA Modal Alignment**: Synchronized target version placeholders and bumped PWA assets to `app.js?v=28` and `plant-esp32-v16`.

---

## [0.2.42] - 2026-11-10

### 💾 Bulletproof NVS Flash Persistence for Calibration & Settings
- **Immediate NVS Auto-Save on "Sample Now"**: Calibrating dry or wet baseline via `/api/sensor/soil/sample` now accepts `{ "target": "dry" | "wet" }` and commits the calibrated ADC baseline immediately to ESP32 Flash NVS upon hardware sampling completion. Users no longer need to click a separate "Save Settings" button to persist calibration baselines.
- **Dedicated Dual-Layer NVS Hardware Calibration Keys**: Added dedicated integer NVS keys (`soil_dry` and `soil_wet`) in the `plant_cfg` partition alongside `config_json`, ensuring calibration baselines are completely immune to JSON syntax variations or schema migrations across reboots and firmware updates.
- **Non-Destructive Read Recovery**: Upgraded `NvsConfigStorage::load()` with partial `ConfigPatch` recovery and removed destructive default overwriting on transient read warnings. Flash memory is only modified when valid configuration is explicitly committed.
- **PWA Asset Refresh**: Bumped web script asset to `app.js?v=27` and Service Worker cache to `plant-esp32-v15`.

---

## [0.2.41] - 2026-11-10

### 🛠️ Calibration Input Precision & Form Validation Fix
- **Native 1-mV Precision (`step="1"`)**: Updated dry and wet probe calibration input fields in the web dashboard from artificial `step="10"` increments to native `step="1"`, removing the browser constraint validation failure that blocked saving values like `928 mV`.
- **Defensive Step-Snapping & Range-Clamping**: Updated `sampleSoilProbe()` in `app.js` to automatically conform sampled readings to the input element's exact `step`, `min`, and `max` constraints before population, ensuring sampled calibration voltages can never trigger HTML5 form submission rejection.
- **PWA Asset Invalidation**: Bumped web script asset to `app.js?v=26` and Service Worker cache to `plant-esp32-v14`.

---

## [0.2.40] - 2026-11-10

### 🟢🟡 Flashing Live Sampling Indicator & UI Refinements
- **Animated Dual-Phase Sampling Indicator**: Enhanced "Sample Now" calibration buttons with active status feedback during hardware sampling. The pin icon dynamically transforms from resting red (`📍`) to an active beacon rapidly flashing between glowing emerald green (`#22c55e`) and golden yellow (`#facc15`).
- **GPU-Accelerated Smooth Animations**: Powered indicator color rotation via CSS keyframe GPU compositing (`cal-pin-flash`), ensuring 60 FPS transitions without layout jitter or text movement while the browser awaits the 15-reading hardware sample.
- **PWA Cache Invalidation**: Bumped web dashboard assets to `style.css?v=8`, `app.js?v=25`, and service worker cache to `plant-esp32-v13`.

---

## [0.2.39] - 2026-11-10

### 🪴 Live Multi-Sample Calibration & Gardener's Field Calibration Guide
- **Live 15-Reading Hardware Sampling (`/api/sensor/soil/sample`)**: Added dedicated on-demand multi-sample calibration endpoint and firmware engine (`sample_soil_moisture_calibration()`). Rather than using stale historical readings, clicking "Sample Now" powers the probe, settles the analog rail for 60ms, captures 15 ADC readings spaced 35ms apart (spanning ~525ms to reject 50Hz/60Hz AC noise), and applies a median filter to record a rock-solid baseline.
- **"Sample Now" Calibration Action**: Renamed calibration buttons from "Use Current" to "Sample Now" with interactive `⏳ Sampling (15 readings)...` loading state and direct vertical placement below input fields for clean mobile and desktop alignment.
- **Gardener's Quick Guide Info Circle**: Added interactive `ⓘ` info circle and popover in the Soil Moisture header and field labels with a concise 3-step guide (Dry, Wet, Save) specifically tailored for potted plants and field capacity.
- **Saturated Soil Baseline Recommendation**: Updated calibration documentation and field hints to guide users toward thoroughly saturated potting soil (rather than pure water) to ensure the 100% dial mark accurately matches the potting mix's true physical water holding capacity.

---

## [0.2.38] - 2026-11-10

### 💡 Hardware Recovery Feedback & LED Telemetry Disambiguation
- **Hardware Recovery Visual Confirmation**: Refined onboard status LED signaling for hardware factory reset via the `BOOT` button (GPIO 9). Holding the button now illuminates the LED solid while held to give immediate tactile feedback, followed by 5 rapid confirmation blips upon reaching 5 seconds before clearing Wi-Fi credentials and rebooting.
- **Pattern Disambiguation**: Resolved visual overlap between the remote OTA firmware flash strobe (continuous 10 Hz) and physical hardware recovery, ensuring every status LED signal is distinct to the naked eye.
- **Sub-50ms Responsive Interruption**: Sliced LED supervisor pattern pauses into responsive 50ms intervals so button presses and priority state changes take effect instantaneously.
- **Signal Guide Synchronization**: Updated the web UI Status LED Signal Guide card, `README.md`, `QUICKSTART.md`, and `PROJECT.md` to document the new hold-and-confirm recovery sequence.

---

## [0.2.37] - 2026-11-09

### 🚀 Zero-Fuss Factory Installation, Hardware Recovery & UX Suite
- **Merged Factory Binary (`plant-firmware-factory.bin`)**: GitHub Actions CI now automatically packages and attaches a merged binary containing the ESP32-C3 bootloader, Dual-OTA partition table (`ota_0` and `ota_1`), and application code for zero-offset (`0x0`) first-time USB/browser flashing.
- **Hardware Recovery (`BOOT` Button GPIO 9)**: Added a background button supervisor thread allowing users to hold the onboard `BOOT` button for 5 seconds to clear stored Wi-Fi credentials and reboot directly into captive portal provisioning mode without needing a USB cable or terminal.
- **Standalone Quick Start Guide & Setup QR Codes**: Created a dedicated [`QUICKSTART.md`](QUICKSTART.md) featuring side-by-side pre-generated Wi-Fi and setup portal SVG QR codes to eliminate cellular data routing conflicts on modern iOS and Android smartphones.
- **1-Click Soil Moisture Live Calibration**: Added `[📍 Use Current (XXXX mV)]` buttons in Settings that stream real-time raw probe ADC readings and populate Dry and Wet calibration baselines with a single tap.
- **Configuration Backup & Restore**: Added one-click JSON export and import in the web dashboard, enabling users to download and restore complete gauge thresholds, tank dimensions, and safety configs.
- **Status LED Diagnostic Reference**: Integrated an Onboard LED Signal Guide into the web interface and documentation explaining all visual supervisor telemetry and fault patterns.
- **ESP Web Tools 1-Click Web Installer**: Added official [`esp-web-tools`](https://esphome.github.io/esp-web-tools/) manifest and browser installer in `installer/` for zero-install flashing via Chrome or Edge.
- **Home Assistant Ready-to-Use Integration**: Documented native REST sensor and service configuration in `README.md` for seamless smart home telemetry and automated watering.

---

## [0.2.36] - 2026-11-09

### 🌿 Categorical Horticultural Light Bands & Daily Light Integral (DLI)
- **Categorical Horticultural Light Bands**: Redesigned the ambient light meter to reflect standard horticultural plant lighting tiers: Deep Shade (<250 lx), Low Light (250–1,000 lx), Medium Light (1,000–2,500 lx), Bright Indirect (2,500–5,000 lx), and Direct Sun (>5,000 lx).
- **Non-Linear Gauge Dial**: Replaced linear lux scaling with normalized piecewise band sectors so indoor light readings (such as 108 lx) accurately position within the Deep Shade arc rather than pegging against the zero stop.
- **Daily Light Integral (DLI)**: Added persistent calculation and display of yesterday's total cumulative light in mol/m²/day (`LUX_TO_PPFD_SUNLIGHT` trapezoidal numerical integration) with horticultural quality ratings.
- **Firmware Integration**: `/api/status` now reports `dli_yesterday` directly from historical telemetry readings in flash memory, updating every day at local midnight.

---

## [0.2.35] - 2026-11-09

### 🤖 Autonomous Boot & Post-Midnight OTA Firmware Checking
- **Autonomous Boot Check**: ESP32 firmware now checks GitHub Releases for new firmware ~60 seconds after boot once Wi-Fi and SNTP stabilize.
- **Nightly Post-Midnight Check**: Internal background worker checks GitHub automatically once per day at 02:00 AM local time (using NTP and configured GMT offset).
- **Firmware Status Reporting**: `/api/ota/status` exposes `update_available`, `latest_firmware_version`, and `last_check_unix` directly from the hardware, instantly informing connected browsers without requiring extra client-side queries.
- **Safety**: Autonomous checks only query and flag available updates—they never flash or reboot without explicit user confirmation.

---

## [0.2.34] - 2026-11-09

### ⚡ Service Worker Cache Fix & Instant UI Updates
- **Network-First PWA Strategy**: Replaced stale-while-revalidate caching in `sw.js` with network-first for navigation and script assets, ensuring browser immediately loads updated UI without serving stale cached versions.
- **Auto-Controller Refresh**: Added `controllerchange` listener to automatically reload the page when a new service worker version is activated.
- **Cache Invalidation**: Bumped service worker cache to `plant-esp32-v9` and asset query to `v=21`.

---

## [0.2.33] - 2026-11-09

### 🚀 Daily OTA Checks, Release Review & Update Status Field
- **Pre-Install Release Review**: The update button now reports release notes and changelog details in an interactive modal for the user to review before asking to apply.
- **Update Availability Field**: Added a dedicated field next to the update button that notifies the user when an update is available (`✨ Update Available: vX.Y.Z`) or confirms up-to-date status.
- **Automated Daily Checks**: The system checks GitHub Releases automatically once per day (tracking last check timestamp in localStorage) with background polling and hourly verification.
- **Header Update Pill**: Added an optional update indicator pill next to the version badge in the dashboard header when a new release is available.

---

## [0.2.32] - 2026-11-09

### 🕒 Simplified Real-Time Clock & Background Resync
- **Clean Clock Badge**: Streamlined the live header clock display (`YYYY-MM-DD HH:MM:SS`) by removing drift statistics from the UI.
- **Background Periodic Resync**: Device time syncs from the ESP32 during standard 60-second status updates, with client-side 1-second ticking between polls.
- **Hardware Diagnostics Streamlining**: Diagnostics panel displays clean Device Time and hourly NTP synchronization status without drift overhead.

---

## [0.2.31] - 2026-11-09

### 🕒 Real-Time Clock & Time Drift Tracking, Robust NTP Resync
- **Live Clock in Web Header**: Added live date, time, and drift badge next to the version badge (`YYYY-MM-DD HH:MM:SS (±0.0s)`). Ticks every second on the client machine with zero server request polling.
- **Time Drift Monitoring**: Automatically calculates and tracks drift between the ESP32 hardware RTC and browser device, updating on periodic status fetches.
- **Hourly NTP Resync & Auto-Retry**: Configured lwIP SNTP with explicit hourly resync (`sntp_set_sync_interval(3600000)` = 24 times/day) and added automatic probe retry if un-synchronized at boot.
- **Hardware Diagnostics Time Rows**: Added Device Time, NTP Status, and Time Drift to the Hardware Diagnostics panel.

---

## [0.2.30] - 2026-11-09

### 💾 Persistent Flash Logging & Dedicated Environmental Table Columns
- **Persistent Flash Telemetry**: Sensor readings now persist across reboots and firmware updates via NVS flash storage (`plant_log` partition blob). Historical readings are reloaded into the FIFO ring buffer on boot.
- **Dedicated Log Table Columns**: Replaced cramped sub-labels with dedicated table columns for **Air Temp**, **Humidity**, and **Light** in the Sensor Log view.
- **Updated Capacity Badge**: Log count badge now displays `X / 100 in Flash`.

---

## [0.2.29] - 2026-11-09

### 🌿 Environmental Sensor Settings & Dashboard Stability
- **Settings Tab Relocation**: Relocated the **Optional Environmental Sensors** card (SHT30, BH1750, and LDR) directly into the **⚙️ Settings** tab under System Controls with direct persistence to flash.
- **Client Script Syntax Fix**: Resolved duplicate token block in `app.js` chart drawing routine that prevented JavaScript execution and UI initialization.
- **Cache Invalidation**: Bumped service worker cache and asset bundle to ensure immediate browser pickup.

---

## [0.2.28] - 2026-11-08

### 🌿 SHT30, BH1750, and LDR Environmental Sensors
- **Hardware I2C Driver**: Configured master bus on GPIO 5 (SCL) and GPIO 6 (SDA) supporting SHT30 (Air Temperature °C & Humidity % with CRC-8 verification) and BH1750 (Ambient Light in Lux).
- **LDR Light Sensor**: Analog light measurement on GPIO 1 ADC1 Channel 1 with 10k divider (0–100% illuminance).
- **Settings Toggles**: Added toggles under **Settings -> Optional Environmental Sensors** for SHT30, BH1750, and LDR with persistence to NVS flash.
- **Dynamic Dials & Telemetry Graph**: Added modular circular dials that automatically display when enabled, series toggle buttons on the interactive telemetry chart, and environmental columns in the recent log history.

---

## [0.2.27] - 2026-11-08

### 🏷️ App Display Name Rename
- **Rename PWA App to "Plants"**: Changed web app manifest `name` and `short_name`, as well as Apple mobile web app title meta tag from `PlantESP32` / `Plant Monitor & Waterer` to simply `Plants`.

---

## [0.2.26] - 2026-11-08

### 📱 Android & WebAPK PWA Parity Fixes
- **Manifest ID & Crossorigin Credentials**: Added `"id": "/"` to [`manifest.json`](file:///Users/robertlongbottom/dev/plant-esp32/data/manifest.json) and `crossorigin="use-credentials"` to the manifest link in [`index.html`](file:///Users/robertlongbottom/dev/plant-esp32/data/index.html) to support HTTP Basic Auth behind reverse proxies.
- **Dedicated Maskable Icons**: Separated standard (`"any"`) and adaptive (`"maskable"`) icon declarations for both 192x192 and 512x512 icons matching the proven `plant-p2` configuration.
- **Service Worker Stale-While-Revalidate App Shell**: Upgraded [`sw.js`](file:///Users/robertlongbottom/dev/plant-esp32/data/sw.js) with immediate static app shell pre-caching and stale-while-revalidate fetching, satisfying Chrome Android WebAPK offline installability requirements while strictly excluding `/api/` telemetry routes.

---

## [0.2.20] - 2026-11-08

### 🩹 Web Server Socket Limit Tuning
- **Max Open Sockets Adjustment**: Set `max_open_sockets: 6` in `ServerConfig`. In ESP-IDF, lwIP limits total system sockets to 10 (with 3 consumed internally by HTTP control loops). Setting `max_open_sockets: 6` prevents the `ESP_ERR_INVALID_ARG (258)` bind failure while still providing 50% more socket concurrency than the default 4.

---

## [0.2.19] - 2026-11-08

### 💓 Double-Flash Heartbeat & Web Server Socket Capacity
- **Double-Flash Heartbeat Pattern**: Replaced the single LED blip every 10 seconds with a distinct "thump-thump" double-flash heartbeat pattern (80ms ON / 120ms OFF / 80ms ON / ~9.7s sleep) to intuitively signal that the system is fully healthy and operational.
- **Increased Web Server Socket Capacity**: Increased ESP-IDF `max_open_sockets` from 4 to 8. This ensures modern browsers loading multiple assets simultaneously (`index.html`, `app.js`, `style.css`, `favicon.svg`, `/api/status`, `/api/config`) never exhaust the connection pool or stall.
- **Balanced Default Wi-Fi Power**: Increased default RF transmit power from +13.0 dBm (52) to +17.0 dBm (68, ~50mW) to eliminate packet loss and weak signal dropouts across living room walls while still maintaining lower chip temperatures than the +19.5 dBm maximum.

---

## [0.2.18] - 2026-11-08

### 🩹 Web Server Response Header Hotfix
- **Remove Conflicting `Content-Length` Header**: Removed manually specified `Content-Length` header from `send_file` and `send_json`. In ESP-IDF, setting a manual `Content-Length` header conflicts with `into_response()` and `write_all()` (which use ESP-IDF chunked transfer encoding), causing large responses (like `index.html` and full `config.json`) to abort.
- **Retain Clean `Connection: close`**: Retained `("Connection", "close")` to reliably instruct browsers not to hold open idle TCP sessions.

---

## [0.2.17] - 2026-11-08

### 📶 Wi-Fi Radio Power Controls & Web Server Keep-Alive Hardening
- **Wi-Fi Radio Settings Card**: Added configurable Wi-Fi settings in the Web UI Settings tab, committed directly to NVS flash:
  - **RF Transmit Power Selector**: Choose between +11 dBm (lowest heat / same room, ~13mW), +13 dBm (balanced / recommended, ~20mW), +15 dBm, +17 dBm, and +19.5 dBm (max power, ~100mW).
  - **Modem Sleep Toggle**: Configurable DTIM power saving (`WIFI_PS_MIN_MODEM`) or zero-sleep (`WIFI_PS_NONE`) for rock-solid zero-latency mesh connectivity.
  - **20 MHz Bandwidth Lock (HT20)**: Option to lock the 2.4 GHz station to 20 MHz bandwidth to halve baseband synthesis overhead and lower thermals without affecting any other devices on the network.
- **Dynamic Radio Configuration**: Updates from the Settings page apply immediately to the Wi-Fi PHY without requiring a reboot.
- **Web Server TCP Socket Exhaustion Fix**: Added explicit `Connection: close` and `Content-Length` headers to all static file and JSON responses. Prevents browser HTTP/1.1 keep-alive from exhausting the ESP32's limited socket pool (which previously caused UI timeouts and perceived disconnects).

---

## [0.2.16] - 2026-11-07

### 📈 Dynamic Y-Axis Auto-Scale for Telemetry Chart
- **Dynamic Auto-Scale Toggle**: Added an interactive `📐 Auto-Scale` toggle button on the Telemetry Trends card header to toggle between Fixed and Dynamic Auto-Scale modes, persisted in `localStorage`.
- **Intelligent Multi-Sensor Scaling**:
  - **Single Sensor / Matching Units (e.g. Chip Temp °C, or Supply & Battery V)**: Auto-scales Y-axis ticks and grid lines directly to the actual min-max range with 12% padding, showing real unit labels (e.g., `45.8°C`, `46.5°C`, `47.2°C`) instead of flatlines on a generic 0–100% axis.
  - **Mixed Sensor Combinations (e.g. Soil % + Temp °C + Water cm)**: Dynamically scales each active sensor curve independently to fill the vertical canvas space, allowing simultaneous visualization and correlation of micro-trends across all metrics, with an informative scale badge.
  - **Fixed Mode Refinement**: Even in Fixed mode, when a single unit is selected, displays true physical unit ticks (`20–80°C`, `0–30 cm`, `0–6V`) rather than a percentage.

---

## [0.2.15] - 2026-11-07

### ❄️ Power & Thermal Optimization
- **Re-enable Wi-Fi Modem Sleep**: Enabled `WIFI_PS_MIN_MODEM` once connected in Station mode to allow the RF receiver and PLL to sleep between DTIM beacons, reducing continuous power draw and cooling silicon operating temperatures from ~65°C back towards ~44°C.
- **Robust Connection Handshake**: Retained zero-sleep (`WIFI_PS_NONE`) during association and DHCP negotiation to prevent packet drops and router timeouts during initial connection.

---

## [0.2.14] - 2026-11-07

### ⏱️ Telemetry Timestamps & SNTP Epoch
- **Table Timestamps**: Replaced raw relative seconds (`+4840s`) in the telemetry log table with formatted local time (`14:48:30`) and relative elapsed badges (`10m ago`).
- **Interactive Chart & Tooltip**: Telemetry trends X-axis and hover tooltips now display local time timestamps instead of raw seconds.
- **SNTP Epoch Storage**: Sensor readings record true UNIX epoch timestamps when NTP is synchronized, falling back seamlessly to boot uptime.

---

## [0.2.13] - 2026-11-07

### 🏷️ UI & Title Branding Update
- **Dashboard Title**: Renamed application header and browser title from `Plant Monitor P2` to `Plant Monitor & Waterer`.
- **Wireless OTA Verification**: End-to-end testing of dual-partition OTA deployment.

---

## [0.2.12] - 2026-11-07

### 🔄 Dual-OTA Hardware Partitioning & Validation
- **Partition Verification**: Verified dual-OTA hardware partition layout (`ota_0` and `ota_1`, 1984 KB per slot) initialized in flash.
- **OTA Diagnostic Reporting**: Improved `get_ota_status()` fallback logic to accurately distinguish between active OTA standby slots and unpartitioned flash.
- **Diagnostic UI Feedback**: Updated web dashboard settings panel to clearly report partition status.

---

## [0.2.11] - 2026-11-07

### 📶 Wi-Fi Mesh Stability Enhancements (ESPEasy Best Practices)
- **Zero-Sleep Wi-Fi (`WIFI_PS_NONE`)**: Disabled modem sleep 24/7. Prevents mesh routers (e.g. TP-Link Deco) from dropping unicast frames directed to sleeping stations.
- **Connection Settling Delay**: Added a 750ms settling pause after WPA2 association before DHCP lease negotiation to avoid router handshake timing bugs.
- **Periodic Gratuitous Heartbeat (Task 5)**: Broadcasts keep-alive frames every 30s to keep the station active in router ARP and bridge port tables so the device never drops off the network.
- **Live Signal Strength (RSSI)**: Network watchdog queries the hardware driver directly to display real-time Wi-Fi signal strength in dBm on the dashboard.
- **Self-Healing Watchdog**: Automatically initiates a clean reboot if Wi-Fi connection is continuously lost for >4 minutes.

### 🌐 Dashboard UI & Changelog
- **Clickable Links in OTA Modal**: Markdown links in GitHub release notes are now rendered as clickable links (`target="_blank"`), and release highlights display as clean bulleted lists.
- **Automated Release Summaries**: Release workflow automatically extracts curated highlights from `CHANGELOG.md`.

---

## [0.2.10] - 2026-11-07

### 🛡️ Safety & Bug Fixes
- **Daily Watered Overflow Fix**: Replaced raw unsigned subtraction with clamped `elapsed_millis` across all pump safety timers. Prevents an unsigned wrap when scheduling watering requests, which previously caused the daily counter to jump to 4,294,966s and lock out watering.
- **Supervisor Timestamp Race**: Sampled `now_ms` inside the `SafetySupervisor` mutex lock to ensure the supervisor never evaluates against an out-of-order timestamp.
- **Real-Time Clock (NTP) Sync**: Fixed `local_hour()` and `local_day()` to use `SystemTime::now()` rather than boot uptime. Ensures local hour checks and automatic midnight quota resets operate accurately.
- **SNTP Service Persistence**: Kept `EspSntp` active in memory across the station connection lifecycle.
- **Wi-Fi Handshake & Power Boost**: Set `WIFI_PS_NONE` during association and configured RF transmit power to maximum (+19.5 dBm / 78) to eliminate packet loss with mesh access points (TP-Link Deco).

### ✨ Features
- **Night Quiet Hours Indicator**: Added a real-time status display in the dashboard *Watering & Safety Supervisor* panel showing whether night protection is *Active*, *Inactive*, or *Disabled* along with the active time window.
- **Configurable Quiet Hours**: Added settings controls in Section 5 to configure the quiet hours start/end times (0–23) and toggle protection on or off.

---

## [0.2.9] - 2026-11-06

### ✨ Features
- **Last Watered Summary**: Added human-readable relative time and duration (e.g. `15m ago (5s)`) to the dashboard and API.
- **Dual OTA Flash Partitions**: Expanded OTA partition slots to 1984 KB for reliable in-field updates.
- **Size Optimizations**: Enabled LTO and size optimization flags with automated CI OTA partition guardrails.

---

## [0.2.8] - 2026-11-05

### 🚀 Initial Rust Firmware Release
- Complete memory-safe port of Arduino/C++ firmware to ESP-IDF Rust.
- Multi-task FreeRTOS architecture with prioritized Safety Supervisor (20 Hz), Sensor Acquisition (0.1 Hz), and Visual LED Supervisor.
- Embedded HTTP REST API and WebSocket live telemetry.
- Non-blocking circular RAM ring buffer storing the 100 most recent sensor readings.
