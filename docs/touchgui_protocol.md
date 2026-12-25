# TouchGUI BLE Protocol Specification (`fastrack.apk` v`6.51.0.3491260`)

> **Source:** Read-only static analysis of `fastrack.apk` (`com.titan.fastrack.reflex` v`6.51.0.3491260`, `versionCode=304`; decompiled source kept locally, not published).  
> **SDK:** TouchGUI SDK (`com.touchgui.sdk`, integrated under `fastrack.reflex.touchgui`).  
> **Note:** No APK or source files were modified. All byte layouts, opcodes, CRC parameters, and UUID routes below are taken directly from decompiled Java classes.

---

## 1. GATT Services & Characteristic Roles

`rbm.java` registers three primary service UUIDs (checked in order during notification setup in `en1.java:2499–2531`):

- `00000af0-0000-1000-8000-00805f9b34fb` *(legacy/IDO-style fallback)*
- `000027f0-0000-1000-8000-00805f9b34fb` *(primary TouchGUI command service)*
- `00002760-0000-1000-8000-00805f9b34fb` *(extended TouchGUI service — sport/raw/channel 3–4)*

All characteristics on those services with `PROPERTY_NOTIFY` (`0x10`) have notifications enabled via CCCD `00002902-0000-1000-8000-00805f9b34fb` (`rbm.f()`), followed by an MTU request (`requestMtu(247)` / `SocketForwardProtocol.LINK_MTU`, see `rbm.java:178`). All writes use **Write Without Response** (`characteristic.setWriteType(1)` in `n9m.java:144`).

### Channel-to-Characteristic Mapping (`n9m.java:102–138`)

| Internal Channel (`i`) | Service UUID | Write Characteristic | Fallback (if service is `0x0AF0`) | Used For |
|---:|---|---|---|---|
| `1` | `0x27F0` | `000027f6-0000-1000-8000-00805f9b34fb` | `0x0AF6` | **Health sync** (`0x08 *`), **V2 framed commands** (`0x33` prefix, e.g., app notifications `0x000B`), and **file/watchface/OTA transfer** (`0xD1 0x02`). Runs on dedicated queue `pof.f26220f`. |
| `2` | `0x27F0` | `000027f1-0000-1000-8000-00805f9b34fb` | `0x0AF1` | **V1 standard commands**: device info (`0x02 *`), bind/auth (`0x04 *` / `0x0B *`), time sync (`0x03 0x01`), call notifications (`0x05 0x01`), settings (`0x03 *`, `0x06 *`, `0x0A *`). Runs on queue `pof.f26221g`. |
| `3` | `0x2760` | `00002761-0000-1000-8000-00805f9b34fb` | *(none)* | Reserved/routed in `n9m.d(3)` with **no fallback** to `0x27F0`/`0x0AF0`. No concrete `gdk`/`bam`/`m9m` subclass in this build returned literal `3` from `c()`. |
| `4` | `0x2760` | `00002763-0000-1000-8000-00805f9b34fb` | *(none)* | **Extended/sport sync group `0x20`** (`aam(32,1,4)`, `tfm(32,2,4)`, `l(32,3,4)`, `w9m(32,4,4)`, `ggm(32,5,4)`) and **raw hex passthrough** (`ywf.java` via `jp.h(String)`). No fallback to `0x27F0`/`0x0AF0`. |
| — | `0x2760` | `00002762-0000-1000-8000-00805f9b34fb` | — | **Explicitly ignored** on incoming notify in `en1.java:1450`. |
| — | — | `00002764-0000-1000-8000-00805f9b34fb` | — | **Not referenced anywhere** in `fastrack_src/sources/`. |

> **Disambiguation:** Do not confuse `00002760-0000-1000-8000-00805f9b34fb` with unrelated 128-bit UUIDs sharing the `0x2760` prefix in the same APK: `00002760-08c2-11e1-9073-0e8ac72e1001` (AmbiqMicro OTA, `dvf.java`) and `00002760-08c2-11e1-9073-0e8ac72e2000` (Titan ECG / watch-face service).

### Incoming Notification Dispatch (`en1.java:1447–1700`)
- Drops packets from `0x2762`.
- Checks command key via `u53.F(value[0] == 0x33 ? 8 : 0, 2, value)` (2-byte LE value at offset `0` for V1, or offset `8` for V2 — wait: note in V2 `hcm.java`, the `uint16` opcode sits at bytes `[8..9]` of the raw BLE notification because `[0]=0x33`, `[1..4]=DA AD DA AD`, `[5]=0x01`, `[6..7]=len`, `[8..9]=cmdId`).
- Handles unsolicited watch events first (`0x07 0x01` / `0x0107`, `0x07 0x02` / `0x0207`, `0x07 0x03` / `0x0307`, `0x07 0x40` / `0x4007`, V2 `0x0016` quick-reply, and `0x30`/`0x31` voice packets), then forwards all remaining packets to both command queues (`pof.f26220f.k(value)` and `pof.f26221g.k(value)`).

---

## 2. Packet Framing & Checksum/CRC

TouchGUI uses **two** wire formats depending on the command class. All multi-byte integers are **little-endian**. Maximum single-write payload size is `min(mtu, 247) - 3` (`n9m.java:81`).

### Format A — V1 Direct Framing (`gdk.java`, `bam.java`, `m9m.java`, `y8m.java`)
Used for most control, info, bind, time, call, and health commands.

**Single-packet (`bam` / `gdk`):**
```text
[0]      cmdGroup   (uint8)
[1]      cmdId      (uint8)
[2..N]   payload    (0 or more bytes, little-endian)
```
- **No magic header, no length field, and no CRC/checksum.**
- Responses match solely on `resp[0] == cmdGroup && resp[1] == cmdId` (`gdk.b()`).
- **Multi-packet watch→phone streams (`m9m`):** continue until an end-of-stream frame where `resp[0] == cmdGroup && resp[1] == 0xEE` (`-18`, `m9m.java:32`).

**Multi-packet phone→watch (`y8m`, used for legacy call alerts):**
```text
[0]      cmdGroup       (uint8)
[1]      cmdId          (uint8)
[2]      totalPackets   (uint8)
[3]      packetIndex    (uint8, 1-based)
[4..M]   payloadChunk   (up to (MTU - 7) bytes)
```

### Format B — V2 Framed Packets (`hcm.java`)
Used for newer long/variable-length commands such as app notifications (`l2a`, opcode `0x000B`), always sent over **channel `1` (`0x27F6`)**.

**Inner frame (assembled before MTU chunking):**

| Offset | Size | Field | Value / Notes |
|---:|---:|---|---|
| `0` | 4 | Magic | `0xDA 0xAD 0xDA 0xAD` (`ByteBuffer.putInt(-1378177574)` LE) |
| `4` | 1 | Version | `0x01` |
| `5` | 2 | Length | `payloadLen + 11` (`uint16` LE — frame length excluding the trailing 2-byte CRC) |
| `7` | 2 | Opcode (`cmdId`) | `uint16` LE (e.g., `0x000B` = `0B 00` for app notification) |
| `9` | 2 | Sequence ID | `uint16` LE (`1..65534`, auto-incrementing via `AtomicInteger`) |
| `11` | `L` | Payload | Command-specific payload |
| `11+L` | 2 | **CRC-16** | `uint16` LE over inner frame bytes `[0 .. 11+L-1]` |

**Outer BLE packet chunking:**
Every GATT write chunk prepends a single framing byte `0x33` (`Mmi.AU_MMI_AV_STOP = 51`):
```text
[0]      0x33
[1..K]   next slice of inner frame (up to (maxWriteLen - 1) bytes)
```
On receive, `hcm.c()` strips byte `0` (`0x33`), starts buffering on `DA AD DA AD` matching `(version=1, opcode, seqId)`, checks CRC-16 over the reassembled bytes `[0..len-1]`, and returns error code **`10010`** (`"Long packet data verification failed"`, `o8i.java`) on CRC mismatch.

### CRC-16 Algorithm (`y3b.java:3882–3891`)
Mathematically verified to be **CRC-16/CCITT-FALSE**:
- **Width:** 16 bits
- **Polynomial:** `0x1021`
- **Init:** `0xFFFF`
- **RefIn / RefOut:** `false` / `false`
- **XorOut:** `0x0000`
- **Check vector:** `"123456789"` → **`0x29B1`** (matched `y3b.r` output `0x29b1`).

```python
def crc16_ccitt_false(data: bytes) -> int:
    crc = 0xFFFF
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if (crc & 0x8000) else (crc << 1) & 0xFFFF
    return crc
```

### Notification String Encoding (`u53.java:202–208`)
When capability flag `34146306` (`0x02090402`) is set on the watch, UTF-8 text fields in notifications (`f8b.n`, `l2a`) are transformed byte-by-byte with **bitwise NOT (`~b & 0xFF`)**.

---

## 3. Initial Handshake, Bind & Authentication Flow

Triggered immediately after GATT service discovery, CCCD notification enable, and MTU exchange (`b2l.java:216–222` → `oij.java:990–1020` → `ix9.java` → `su4.java:482` → `pof.b()` → `fastrack/reflex/touchgui/a.java:43–73` → `i88.java:633–674`):

1. **Get Device Info** (`jp.m()`, ch `2` / `0x27F1`):
   - **TX:** `02 01`
   - **RX (`i8i.java`):** `[0..1]=02 01`, `[2..3]=id (u16)`, `[4]=versionCode`, `[5]=runMode`, `[6]=batteryStatus`, `[7]=energy`, `[8]=pairFlag (1 = already paired)`, `[9]=rebootFlag`, `[10]=hasDetailVersion`, `[11]=bindConfirm`, `[12]=platform`, `[13]=resFlag`, optional `[14..15]=protocolVersion (u16)`, `[16]=btStatus`, optional detailed version `[17..22]`.
2. **Get Feature Capabilities** (`oij.java:1015–1019`, ch `2` / `0x27F1`):
   - If `protocolVersion < 777` (`0x0309`): **TX:** `02 02` (`k(2,2,2,0)`)
   - Else (`protocolVersion >= 777`): **TX:** `02 09` (`k(2,9,2,7)`)
   - Also optional voice/config read: `02 07` (`k(2,7,2,6)`) if feature `33686848` is set, and SN read: `02 06` (`k(5)`) if feature `34146818` is set or `productId != 0`.
3. **Bind Step 1 (if `pairFlag != 1`)** (`jp.f()`, ch `2` / `0x27F1`):
   - **TX (if `productId == 1`):** `0B 01 F3 00 00 00` (`k(11, 1, 2, 14)`)
   - **TX (all other watches):** `04 01 F3 00 00 00` (`aam(4, 1, 2, 1)`)
   - **RX (`v7i.java`, `k.java:180–187`, `aam.java:67–74`):**
     - `[0..1]` echo (`04 01` or `0B 01`)
     - `[2]` `result` (`0` = success)
     - `[3]` `len` (`0` = no challenge; `>0` = length of `randomData`, typically `12`)
     - `[4]` reserved byte
     - `[5 .. 5+len-1]` `randomData` (challenge bytes)
4. **Bind Step 2 — Challenge Response (only if `randomData != null`)** (`i88.java:658–674`, ch `2` / `0x27F1`):
   - **TX (if `productId == 1`):** `0B 05 0C 01 <12-byte response> 00 00 00 00`
   - **TX (all other watches):** `04 05 0C 01 <12-byte response> 00 00 00 00`
   - **Transform (`y3b.q(byte[])`, lines `3861–3880`):**
     Given 12-byte challenge `r[0..11]`:
     - `out[0..5]` = `((r[6..11] & ~r[0..5]) | (r[0..5] & r[6..11]))` → simplifies algebraically to **`r[6..11]`**
     - `out[6..11]` = **`r[0..5] ^ r[6..11]`**
5. **Post-bind:** Sends **Get Watch MAC** (`jp.l()` → **`02 04`** on ch `2` / `0x27F1`).

### Is Login / User ID Required for BLE Binding?
- **On the BLE wire: NO.** The bind/challenge-response (`04 01` / `04 05`, or `0B 01` / `0B 05`) uses **zero user ID, zero phone number, and zero account token** — it is purely local between phone and watch.
- **Note on separate TouchGUI SDK online check:** After `onReady`, `pof.b()` (`pof.java:121–128` → `qa6.java:484–560`) sends an SDK activation/authorization POST to `https://touchlink-aws.touchgui.com/oyv_fit/sdk/s` with JSON `{"mac":"...","sn":"...","productId":...,"channelKey":"TT"}` (using a custom hostname verifier `n49.java:25`). That populates `pof.z` (the SDK's local auth flag checked by `n9m.d()` before sending commands: `if (z != 0 && z != 1) throw TGException.authFail()`). It does **not** use a user account ID or alter any BLE bind bytes.

---

## 4. Core Commands — Exact Byte Payloads

### 4.1 Read Battery Level (`jp.k()`, `b9i.java`, `t7i.java`)
- **Characteristic:** `0x27F1` (channel `2`, fallback `0x0AF1`)
- **TX:**
  ```text
  02 05
  ```
- **RX (`k.java:139–158` → `t7i.java`):**

| Offset | Size | Field |
|---:|---:|---|
| `0..1` | 2 | `02 05` |
| `2` | 1 | `type` |
| `3..4` | 2 | `voltage` (`uint16` LE) |
| `5` | 1 | `status` (charging state) |
| `6` | 1 | **`level`** (battery %, `0–100`) |
| `7..12` | 6 | Last charging timestamp: `year (u16 LE), month, day, hour, minute, second` (all zeros if unavailable) |
| `13` | 1 | optional trailing byte (skipped if present) |

*(Note: `02 01` Device Info also returns `batteryStatus` at `[6]` and `energy` at `[7]`.)*

### 4.2 Sync Current Date/Time (`jp.w()`, `k.java` case `16`)
- **Characteristic:** `0x27F1` (channel `2`, fallback `0x0AF1`), priority `1`
- **TX (16 bytes total):**

| Offset | Size | Field | Value / Encoding |
|---:|---:|---|---|
| `0..1` | 2 | Header | `03 01` |
| `2..3` | 2 | `year` | `uint16` LE (e.g., `2026` → `EA 07`) |
| `4` | 1 | `month` | `1–12` |
| `5` | 1 | `day` | `1–31` |
| `6` | 1 | `hour` | `0–23` |
| `7` | 1 | `minute` | `0–59` |
| `8` | 1 | `second` | `0–59` |
| `9` | 1 | `weekday` | `0=Mon .. 6=Sun` (`(Calendar.DAY_OF_WEEK - 2) mod 7`) |
| `10..13` | 4 | Reserved | `00 00 00 00` |
| `14..15` | 2 | `tzOffsetMinutes` | `int16` LE (`rawOffset / 60000`) if `protocolVersion >> 8 == 3` or `productId == 506`, else `00 00`. *(If `protocolVersion < 787` (`0x0313`) and `offset <= 0`, adds `1440`.)* |

**Example (`2026-12-25 13:17:00`, Fri = `4`, UTC+05:30 = `+330` min = `0x014A`):**
```text
03 01 EA 07 0C 19 0D 11 00 04 00 00 00 00 4A 01
```

### 4.3 Send Call Notification (`y9i.java`, `f8b.java:1856–1884`)
- **Characteristic:** `0x27F1` (channel `2`, fallback `0x0AF1`), priority `1`
- **Framing:** Single V1 packet (`bam`) if watch capability `34147088` is set; otherwise chunked V1 multi-packet (`y8m`, inserting `[totalPackets, packetIndex]` at bytes `[2..3]`).
- **Payload (after `05 01` or `05 01 <total> <idx>`):**

| Offset | Size | Field |
|---:|---:|---|
| `0` | 1 | `numberLen` (UTF-8 byte length, capped at 64 chars) |
| `1` | 1 | `nameLen` (UTF-8 byte length, capped at 64 chars) |
| `2..` | `numberLen` | `number` UTF-8 bytes *(bitwise-inverted `~b` if cap `34146306` set)* |
| `..` | `nameLen` | `name` UTF-8 bytes *(bitwise-inverted `~b` if cap `34146306` set)* |

**Example (single-packet, non-inverted, number=`"1234"`, name=`"Bob"`):**
```text
05 01 04 03 31 32 33 34 42 6F 62
```

### 4.4 Send App Notification (`z9i.java`, `l2a.java`)
- **Characteristic:** `0x27F6` (**channel `1`**, fallback `0x0AF6`), **V2 framed (`0x33` + `DA AD DA AD` + CRC-16)**, opcode **`0x000B`** (`0B 00`), priority `1`.
- **Inner Payload (passed as `e()` to `hcm`):**

| Offset | Size | Field |
|---:|---:|---|
| `0..1` | 2 | `00 00` (reserved) |
| `2` | 1 | `hasAppName` (`1` or `0`) |
| `3` | 1 | `hasTitle` (`1` or `0`) |
| `4` | 1 | `hasContent` (`1` or `0`) |
| `5` | 1 | `appType` / icon ID (note: if `protocolVersion < 768` and `id >= 48` or `26 <= id <= 31`, remapped to `128` / `0x80`) |
| `6` | 1 | `00` (reserved) |
| *(opt)* | `5 + len` | If `hasAppName==1`: `00`, `len (u32 LE)`, `appName UTF-8 bytes` |
| *(opt)* | `5 + len` | If `hasTitle==1`: `00`, `len (u32 LE)`, `title UTF-8 bytes` |
| *(opt)* | `5 + len` | If `hasContent==1`: `00`, `len (u32 LE)`, `content UTF-8 bytes` *(total inner payload capped via `749 - length`)* |

*(If watch capability `34146306` is set, each string's UTF-8 bytes are bitwise-inverted `~b` via `u53.G`.)*  
- **Response (`l2a.d()`):** V2 reply containing status byte at inner offset `11` (`bArr[11] & 0xFF`).

### 4.5 Health Data Sync — Step Count, Heart Rate & Sleep (`g9i.java`, `wdm.java`, `ycc.java`, `til.java`, `qtl.java`, `ibi.java`)
All group `0x08` commands run on **channel `1` (`0x27F6`, fallback `0x0AF6`)** using V1 `m9m` multi-packet streaming (watch terminates each stream with **`08 EE`**).

| Step | TX Bytes | Parser / Model | Meaning |
|---|---|---|---|
| 1. Start / Query counts | `08 01` (`k(8,1,1,10)`) | `ibi.java` | Returns `[0..1]=08 01`, `[2..3]=?`, `[4]=stepDay`, `[5]=sleepDay`, `[6]=heartRateDay`, `[7]=bpDay`. |
| 2a. Read **Steps** | `08 03 01` *(or `08 05 01`)*; ack/clear: `08 03 02` / `08 05 02` | `qtl.java` → `xai.java` (`TGStepData`) | Packet seq `1`: date (`y(u16), m, d`), `minuteOffset (u16)`, `perMinute`, `itemCount`, `packetCount`. Packet seq `2`: `totalSteps (u32)`, `totalCal (u32)`, `totalDistance (u32)`, `totalActiveTime (u32)`. Seq ≥ `3`: 5-byte packed step/cal/dist/stand records (`wai`). Ends with `08 EE`. |
| 2b. Read **Sleep** | `08 04 01` *(or `08 06 01`)*; ack/clear: `08 04 02` / `08 06 02` | `snl.java` → `pai.java` | Sleep sessions & stages (`snl.e()` sends `[b2, b3, 1]`). Ends with `08 EE`. |
| 2c. Read **Heart Rate** | `08 07 01` *(or `08 08 01`)*; ack/clear: `08 07 02` / `08 08 02` | `til.java` → `i9i.java` (`HeartRateData`) | Packet seq `1`: date (`y(u16), m, d`), `minuteOffset (u16)`, `silentHr`, `itemsCount (u16)`, `packetsCount`. Packet seq `2`: HR zone thresholds & minutes (burn fat, aerobic, limit, warm-up, anaerobic). Seq ≥ `3`: pairs of `(deltaMinutes, bpm)` (`h9i`). Ends with `08 EE`. |
| 3. Finish sync | `08 02` (`bam(8,2,1)`) | `wdm.java:324` | Ends health sync session. |

*(In `ycc.java`, `08 03`, `08 04`, and `08 07` are the default initial reads (`z = false`); `08 05`, `08 06`, and `08 08` are the alternate `z = true` variants.)*

---

## 5. Additional Useful TouchGUI Command IDs Observed

| Group / Cmd | Channel | Class / Role |
|---|---|---|
| `02 01` | `2` (`0x27F1`) | Get device info (`i8i`) |
| `02 02` / `02 09` | `2` (`0x27F1`) | Get feature capability bitmask (`sfm`) |
| `02 04` | `2` (`0x27F1`) | Get watch BT MAC address (`k` case `4`) |
| `02 05` | `2` (`0x27F1`) | Get battery info (`t7i`) |
| `02 06` | `2` (`0x27F1`) | Get serial number string (`k` case `5`) |
| `02 07` | `2` (`0x27F1`) | Extra device config (`k` case `6`) |
| `03 01` | `2` (`0x27F1`) | Set date/time & timezone |
| `03 09` | `2` (`0x27F1`) | Set basic info / user profile (`jp.s`) |
| `03 11` (`0x11`) | `2` (`0x27F1`) | Set sedentary config (`jp.t`) |
| `04 01` / `04 05` | `2` (`0x27F1`) | Bind watch / challenge response (`productId != 1`) |
| `0B 01` / `0B 05` | `2` (`0x27F1`) | Bind watch / challenge response (`productId == 1`) |
| `05 01` | `2` (`0x27F1`) | Incoming call notification |
| V2 `0x000B` (`0x33`) | `1` (`0x27F6`) | App notification (app name, title, content, icon ID) |
| `08 01` / `08 02` | `1` (`0x27F6`) | Start / end health sync |
| `08 03` / `08 05` | `1` (`0x27F6`) | Read step data |
| `08 04` / `08 06` | `1` (`0x27F6`) | Read sleep data |
| `08 07` / `08 08` | `1` (`0x27F6`) | Read heart rate data |
| `20 01`–`20 05` | `4` (`0x2763`) | Sport / workout record sync (`aam`, `tfm`, `l`, `w9m`, `ggm`) |
| `30 xx` / `31 xx` | notify | Watch voice assistant / audio stream events (`en1.java`) |
