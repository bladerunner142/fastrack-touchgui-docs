# Fastrack TouchGUI — Clean-Room BLE Driver & Protocol Notes

Clean-room Gadgetbridge BLE driver and protocol documentation for **Fastrack Smart (TouchGUI)** smartwatches (`FT_A9505` series, no cloud account or official app required).

- Gadgetbridge driver branch (clean-room AGPL-3.0-or-later): https://github.com/bladerunner142/Gadgetbridge-TouchGUI/tree/feat/fastrack-touchgui
- Protocol reference: [docs/touchgui_protocol.md](docs/touchgui_protocol.md)
- Read-only APK privacy & BLE audit: [docs/audit_report.md](docs/audit_report.md)

---

## Tested Watch & Firmware

| Property | Observed Value |
| --- | --- |
| Watch product code (`WearableProduct`) | **`FT_A9505`** (`WearableGroup.FASTRACK`, `WearableSDK.TG`) |
| Form factor / BT calling | `SHAPED` (non-round) · `btCalling = true` |
| Advertising name pattern | `^FT_A9505.*` *(tested unit: `FT_A9505_F5F1`)* |
| Advertised BLE service UUID | `023e27f0-0000-1000-8000-00805f9b34fb` (`0x023E` product ID + `0x27F0`) |
| Product ID (`02 01`) | `574` (`0x023E`) |
| Platform / Version code | `70` / `11` |
| Protocol version | `802` (`0x0322`) |
| Firmware string (`02 11`) | `6.5.11` |
| Bonding style | `BONDING_STYLE_NONE` (local challenge/response bind via `04 01`/`04 05`, or `0B 01`/`0B 05` when `productId == 1`) |
| Target MTU | `247` |
| Official companion analyzed (read-only) | `com.titan.fastrack.reflex` v`6.51.0.3491260` (`versionCode=304`) |

> **Compatibility scope:** Only **`FT_A9505`** (`^FT_A9505.*`) is matched and tested right now. Other `WearableSDK.TG` entries present in the companion app (`FT_38110`, `FT_38111`, `FT_38112`, `FT_38123`, `FT_38135`, `FT_38136`, `FT_38140`, `FT_38153`, `FT_38155`, `FT_38158`, `FT_A9500`–`FT_A9504`, `FT_A9506`–`FT_A9510`, `FT_A9512`) are **untested**; if you test one, verify its `02 01` product ID, `02 09` capabilities, and `08 xx` responses before widening the regex.

### Dual-Mode Bluetooth Note
The watch exposes **two separate Bluetooth interfaces** under the same name:
- **BLE GATT interface** *(use this one in Gadgetbridge)* — cached as `DEVICE_TYPE_DUAL` or `DEVICE_TYPE_LE`; advertises vendor-prefixed service UUID `023e27f0-0000-1000-8000-00805f9b34fb` (product ID `0x023E` + `0x27F0`).
- **Classic BR/EDR audio/calling interface** — no LE advertisement; `TouchGuiCoordinator` rejects `DEVICE_TYPE_CLASSIC` and Classic audio-only UUIDs (A2DP/HFP/AVRCP/HSP) to prevent duplicate entries in Device Discovery.

---

## GATT Layout

Base UUID: `0000XXXX-0000-1000-8000-00805f9b34fb`

| Service | Char | Properties | Role |
| --- | --- | --- | --- |
| `0x27F0` | `0x27F1` | WRITE, WRITE_NO_RESPONSE | V1 commands (`02 *` info, `03 *` settings/time, `04 *` bind, `05 01` calls) |
| `0x27F0` | `0x27F2` | NOTIFY | V1 responses, `02 F3` response, and V2 framed replies |
| `0x27F0` | `0x27F6` | WRITE, WRITE_NO_RESPONSE | Health sync (`08 *`), `02 F3`, and V2 framed commands (`0x33` + `DA AD DA AD` + CRC-16/CCITT-FALSE) |
| `0x27F0` | `0x27F7` | NOTIFY | Health sync stream responses (`08 *`, ended by `08 EE 00`) |
| `0x2760` | `0x2761` | WRITE, WRITE_NO_RESPONSE | Fallback / reserved |
| `0x2760` | `0x2762` | NOTIFY | Ignored by official SDK |
| `0x2760` | `0x2763` | WRITE, WRITE_NO_RESPONSE, NOTIFY | Sport / workout sync (`0x20 *`) |
| `0x2760` | `0x2764` | NOTIFY | Unused |

---

## Feature Status

| Feature | Opcodes / Channel | Status |
| --- | --- | --- |
| Handshake, capabilities & BT MAC | `02 01`, `02 09`, `02 04` (`0x27F1`/`0x27F2`) | Verified live |
| Time sync | `03 01` (`0x27F1`/`0x27F2`) | Verified live |
| Battery %, voltage (mV), status, last charge | `02 05` (`0x27F1`/`0x27F2`) | Verified live |
| User profile read / init when unset | `02 B1` / `03 10` (`0x27F1`/`0x27F2`) | Verified live (`02 B1` non-zero) |
| Auto-HR config (widens to `00:00–23:59`) | `02 B5` / `03 25` (`0x27F1`/`0x27F2`) | Verified live & persists across reconnects |
| Steps, distance, calories, active minutes | `08 03` (`0x27F6`/`0x27F7`) | Verified live & persisted (`VeryFitStepsSample`) |
| Heart rate history | `02 F3` → `08 07` (`0x27F6`/`0x27F7`) | Verified live & persisted (`89` rows, `00:40`–`19:56`) |
| Sleep stages (Awake / Light / Deep / REM) | `08 04` / `08 06` (`0x27F6`/`0x27F7`) | Verified live & persisted (`45` rows: night sleep + nap) |
| App notifications / incoming calls / music | V2 `0x000B` / `05 01` / V2 `0x000A` | Implemented & unit-tested (grant Android Notification, Phone & Call log permissions) |
| Stress (V2) / SpO2 / HRV / Workouts / OTA / Watchfaces | V2 `0x0004`, `0x20 *`, `0xD1 0x02` | Not yet implemented (`0x0004` Stress observed in `btsnoop`) |
| Find watch / auto-sleep toggle | — | Not present in official APK |

---

## Known Watch & Firmware Quirks

- **`08 01` returns all zeros** even when today's HR, steps, and stress exist — sync queries `02 F3` → `08 07 01` → `08 03 01` → `08 04 01` directly (matching the official app's captured `btsnoop_hci.log` order), then probes alternate channels (`08 05`/`08 06`/`08 08`).
- **`02 F3` is cross-characteristic:** written on `0x27F6`, response arrives on `0x27F2` (and has no `08 EE` trailer).
- **`02 12` is Auto-SpO2 config, not user profile:** user profile read is `02 B1` (write `03 10`).
- **Official app auto-HR cutoff at `11:59 AM`:** Fastrack's default `03 25` sets `stopHour=11, stopMinute=59` (`0B 3B`). The Gadgetbridge driver widens it to `00:00–23:59` (`17 3B`), which persists on the watch and unlocked afternoon HR readings.
- **Trailing stale bytes on `08 07` final packet:** always clamp parsing to `4 + payloadLen`.
- **Vendor-prefixed advertising UUID:** BLE advertisements carry `023e27f0-0000-1000-8000-00805f9b34fb` rather than `000027f0-...`.

---

## Build, Test & Install (Gadgetbridge)

The offline default flavor in this Gadgetbridge checkout is **`mainline`** (`INTERNET_ACCESS = false`; there is no `nointernet` flavor).

```bash
# Run TouchGUI unit tests and build the debug APK
./gradlew -p Gadgetbridge testMainlineDebugUnitTest --tests '*TouchGui*' assembleMainlineDebug

# Install onto a connected Android phone
adb install -r Gadgetbridge/app/build/outputs/apk/mainline/debug/app-mainline-debug.apk
```

After installing:
1. Grant **Notification access**, **Phone**, **Call logs**, and **Contacts** permissions if you want alerts and caller names forwarded.
2. Note Gadgetbridge's **screen-on notification** setting when testing alerts with the phone unlocked.
3. For debugging, filter logcat with `adb logcat | grep -i TouchGui`.

---

## Repository Layout & What to Publish

```text
.
├── README.md                  # This file
├── .gitignore                 # Blocks private_local/, Gadgetbridge/, APKs, logs, keys
├── docs/
│   ├── touchgui_protocol.md   # Clean-room TouchGUI BLE GATT & framing specification
│   └── audit_report.md        # Read-only APK privacy/telemetry/BLE audit report
├── Gadgetbridge/              # Separate git repo (push from your own fork; ignored here)
└── private_local/             # NEVER upload (gitignored)
    ├── apks/                  # Original APKs (copyrighted third-party binaries)
    ├── decompiled/            # Decompiled vendor source (fastrack_src/)
    └── captures/              # Android bugreports & btsnoop HCI logs (contain private data)
```

### Files Modified/Added Inside `Gadgetbridge/` (8 files total)
- Modified:
  - `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/model/DeviceType.java`
  - `app/src/main/res/values/strings.xml`
- Added:
  - `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/devices/touchgui/TouchGuiCoordinator.java`
  - `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/devices/touchgui/TouchGuiActivitySampleProvider.java`
  - `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/service/devices/touchgui/TouchGuiProtocol.java`
  - `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/service/devices/touchgui/TouchGuiDeviceSupport.java`
  - `app/src/test/java/nodomain/freeyourgadget/gadgetbridge/devices/touchgui/TouchGuiCoordinatorTest.java`
  - `app/src/test/java/nodomain/freeyourgadget/gadgetbridge/service/devices/touchgui/TouchGuiProtocolTest.java`

### License & Privacy
- Gadgetbridge is licensed under **AGPL-3.0-or-later**; keep the AGPL headers on all TouchGUI Java files.
- Do **not** publish anything in `private_local/` or commit built APKs to git.
- Optionally replace the example broadcast suffix `FT_A9505_F5F1` in comments/tests with `FT_A9505_XXXX` before opening a public PR.
