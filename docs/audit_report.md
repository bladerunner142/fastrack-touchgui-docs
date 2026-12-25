# Fastrack Smart APK — Static Privacy, Telemetry & BLE Audit Report

> **Target:** `Fastrack Smart.apk` *(kept locally, not published)*  
> **SHA-256:** `774c9c85dac1f96120393afb2186cc3b98980fe7518da5d5342f0ae6fa9e308f`  
> **Package:** `com.titan.fastrack.reflex` · **Version:** `6.49.0.335900` (`versionCode: 301`)  
> **SDK Levels:** `minSdkVersion: 32` · `targetSdkVersion: 36` · `compileSdkVersion: 36` (Android 16)  
> **Application Class:** `fastrack.reflex.Reflex`  
> **APK Size / Contents:** 204,934,228 bytes · 7,003 archive entries · 9 DEX files (`classes.dex`–`classes9.dex`, 83,773 classes total) · **No `lib/` directory** (split APK — `com.android.vending.splits` declared)  
> **Modification Status:** Read-only audit. No APK or source files were modified.

## Methodology & Tooling Note

- **REA MCP (`open_binary`, `inspect_artifact`):** Used to verify the APK identity and inventory (`ev_269c5e46d6d9e9f6d4376769b13e857dfff5d8b61b0952a38c5568409483e712`, parent `ev_327de57d02c8976fe25fe8550950e0083f86946f1be1da2879fc39d87364c60a`).
- **JADX / Ghidra status:** Neither `REA_JADX_MCP_JAR` nor `GHIDRA_INSTALL_DIR` is configured on this machine (`apktool` is also unavailable), so class/method/string/manifest inspection was performed with Android SDK Build Tools (`aapt2`, `dexdump`) and read-only Python AXML/DEX parsers against the exact DEX bytecode and `AndroidManifest.xml` inside the APK.
- **Scope note:** This report documents observed permissions, third-party SDKs, network endpoints, BLE GATT components, and factual security/onboarding observations. It does **not** include patch recipes, hooks, or bypass instructions for defeating signature verification, integrity checks, root detection, TLS checks, or authentication gates.

---

## Executive Summary

- **Heavy telemetry, ad, and AI/cloud bloat:** Bundles **Google AdMob** (`com.google.android.gms.ads`, 489 classes), **InMobi Ads SDK** (`com.inmobi`, 1,551 classes), **Google UMP consent SDK**, **Firebase** (Analytics, Crashlytics, Performance Monitoring, Sessions, Remote Config, Realtime Database, Auth, Installations, Messaging), **Azure Notification Hubs**, **Google Play Billing**, **Google Play Integrity**, **Amazon Login/Alexa**, **Microsoft Cognitive Services Speech**, **Strava**, and **Ekincare**.
- **Multiple OEM wearable SDKs embedded in one app:** Supports watches from several vendors via bundled SDKs (`com.ido`, `com.topstep`, `com.fission`/`com.szfission`, `com.yc.pedometer`, `com.realsil`, `com.sifli`, `no.nordicsemi`, `com.apex`, `com.huawo`, `com.clj.sfcfastble`, `com.crrepa`, `com.jstyle`, plus Titan's own `titan.bluetooth` / `titan.core` stack and root `.proto` schemas such as `eastapex_s8800_c8801.proto` and `watch.proto`).
- **Cloud-first login gate:** Bytecode in `Lfastrack/reflex/domain/usecases/onboarding/ResolveLaunchStepUseCase;.a(ZZ)` routes launch to `LaunchStep$Login` (`"session_token_missing"`) **before** `LaunchStep$Pairing` (`"logged_in_without_device"`).
- **Cleartext network policy & no XML certificate pinning:** `res/xml/network_security_config.xml` sets `cleartextTrafficPermitted=true` with no `<pin-set>`. No hardcoded `sha256/` OkHttp pins were found across the 9 DEX files.

---

## Phase 1 — Manifest & Permission Audit

### 1.1 Application Flags & Notable `meta-data`
- `allowBackup=false`, `usesCleartextTraffic=true`, `networkSecurityConfig=@0x7f170013` (`res/xml/network_security_config.xml`)
- Ad/telemetry `meta-data` keys present:
  - `com.google.android.gms.ads.APPLICATION_ID`
  - `com.google.android.gms.ads.flag.OPTIMIZE_AD_LOADING`
  - `com.google.android.gms.ads.flag.OPTIMIZE_INITIALIZATION`
  - `google_analytics_adid_collection_enabled`
  - `firebase_performance_logcat_enabled`
  - `com.google.firebase.components:*` (AnalyticsConnector, Crashlytics, Perf, Sessions, RemoteConfig, Database, Auth, Installations, Messaging, Abt, DataTransport)
  - `flutterEmbedding` / `flutterProjectType` (Flutter plugin `com.boskokg.flutter_creek_blue_plus` is bundled)
  - `YCAPPKEY` (YuCheng / `com.yc.pedometer` SDK)

### 1.2 Permission Classification (all 62 `<uses-permission>` declarations)

> Note: Some permissions sit in a gray zone between core watch alerts (call/SMS/contact name display) and optional/feature bloat (workout GPS, camera shutter, Alexa/AI voice, Health Connect). Those are marked clearly below with notes rather than misclassified.

#### `[CORE]` — Required for BLE pairing, time sync, notifications, health sync, or call/SMS alerts (26)

| Permission | Reason |
|---|---|
| `android.permission.BLUETOOTH` | Legacy Bluetooth access |
| `android.permission.BLUETOOTH_ADMIN` | Legacy Bluetooth admin |
| `android.permission.BLUETOOTH_SCAN` (`usesPermissionFlags="neverForLocation"`) | BLE device scanning (Android 12+) |
| `android.permission.BLUETOOTH_CONNECT` | BLE GATT pairing & connection (Android 12+) |
| `android.permission.BLUETOOTH_ADVERTISE` | BLE advertising/peripheral interaction (some watch flows) |
| `android.permission.FOREGROUND_SERVICE` | Persistent BLE connection service |
| `android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE` | Required for `ReflexService`, `SyncService`, DFU, and watch music upload |
| `android.permission.POST_NOTIFICATIONS` | Foreground service & watch status notifications |
| `android.permission.WAKE_LOCK` | Keep CPU awake during BLE sync / OTA DFU |
| `android.permission.RECEIVE_BOOT_COMPLETED` | Restart `AutoStartService` / watch connection after reboot |
| `android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Prevent OS from killing BLE background sync |
| `android.permission.ACCESS_NOTIFICATION_POLICY` | DND / notification sync handling |
| `android.permission.VIBRATE` | Local alert vibration |
| `android.permission.READ_PHONE_STATE` | Incoming call alert forwarding to watch |
| `android.permission.READ_CALL_LOG` | Caller number display on watch (sensitive; review if call alerts aren't used) |
| `android.permission.READ_CONTACTS` | Caller name resolution on watch (sensitive; review if unused) |
| `android.permission.ANSWER_PHONE_CALLS` | Answer/reject calls from watch |
| `android.permission.CALL_PHONE` | Place/control calls from watch |
| `android.permission.SEND_SMS` | Quick-reply SMS from watch (sensitive; optional if unused) |
| `android.permission.READ_CALENDAR` | Calendar event sync to watch (optional if unused) |
| `android.permission.READ_EXTERNAL_STORAGE` (`maxSdkVersion=32`) | Local custom watch face / music file selection (API ≤32) |
| `android.permission.WRITE_EXTERNAL_STORAGE` (`maxSdkVersion=28`) | Legacy file storage (effectively dead on `minSdkVersion=32`) |
| `android.permission.INTERNET` | Required for cloud watch faces/firmware/login (not needed for pure offline BLE) |
| `android.permission.ACCESS_NETWORK_STATE` | Connectivity checks for firmware/watch face downloads |
| `android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK` | `NotificationService` / `PlayerNotificationService` media controls |
| `com.titan.fastrack.reflex.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | AndroidX internal app-scoped broadcast permission |

#### `[OPTIONAL / FEATURE]` — Health Connect & specific watch features (24)

| Permission | Reason |
|---|---|
| `android.permission.ACCESS_FINE_LOCATION` | Workout GPS routes / legacy BLE scan / weather |
| `android.permission.ACCESS_COARSE_LOCATION` | Weather / coarse workout location |
| `android.permission.FOREGROUND_SERVICE_LOCATION` | `SportLocationForegroundService` (outdoor workout tracking) |
| `android.permission.ACCESS_WIFI_STATE` | Wi-Fi status checks (some watch/casting SDKs) |
| `android.permission.CHANGE_WIFI_STATE` | Wi-Fi state management (some SDKs) |
| `android.permission.CAMERA` | QR watch pairing & watch camera shutter remote |
| `android.permission.RECORD_AUDIO` | Voice assistant / AI chat / Alexa (`AzureStt.proto`, `VoiceService.proto`) |
| `android.permission.MODIFY_AUDIO_SETTINGS` | Voice / media audio routing |
| `android.permission.NFC` | Watch NFC/access card SDK (`opentsm.cn` / `bjleisen.com` references) |
| `android.permission.SCHEDULE_EXACT_ALARM` | Reminders / alarms |
| `android.permission.POST_PROMOTED_NOTIFICATIONS` | Android 16 promoted/live notifications |
| `android.permission.SYSTEM_ALERT_WINDOW` | Overlay alerts (review; not needed for basic BLE) |
| `android.permission.health.WRITE_*` (**12 permissions**) | Health Connect write-only: `WRITE_SLEEP`, `WRITE_HEART_RATE`, `WRITE_STEPS`, `WRITE_DISTANCE`, `WRITE_ACTIVE_CALORIES_BURNED`, `WRITE_TOTAL_CALORIES_BURNED`, `WRITE_BODY_TEMPERATURE`, `WRITE_BLOOD_PRESSURE`, `WRITE_OXYGEN_SATURATION`, `WRITE_RESPIRATORY_RATE`, `WRITE_HEART_RATE_VARIABILITY`, `WRITE_EXERCISE` |

#### `[BLOAT/TRACKING]` — Ads, attribution, analytics, push marketing, billing, or excessive privileges (12)

| Permission | Classification & Notes |
|---|---|
| `android.permission.ACCESS_ADSERVICES_AD_ID` | **[BLOAT/TRACKING]** Privacy Sandbox Advertising ID |
| `android.permission.ACCESS_ADSERVICES_ATTRIBUTION` | **[BLOAT/TRACKING]** Ad attribution reporting |
| `android.permission.ACCESS_ADSERVICES_TOPICS` | **[BLOAT/TRACKING]** Ad interest Topics API |
| `com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE` | **[BLOAT/TRACKING]** Play Install Referrer attribution |
| `com.google.android.c2dm.permission.RECEIVE` | **[BLOAT/TRACKING]** FCM/push messaging (marketing/remote push) |
| `com.android.vending.BILLING` | **[BLOAT/TRACKING]** Paid watch faces / subscriptions monetization |
| `android.permission.QUERY_ALL_PACKAGES` | **[BLOAT/TRACKING]** Enumerates all installed apps (typically used for app-notification picker; very broad privilege) |
| `android.permission.GET_ACCOUNTS` | **[BLOAT/TRACKING]** Account enumeration (unused for BLE pairing) |
| `android.permission.BROADCAST_STICKY` | **[BLOAT/TRACKING]** Legacy sticky broadcasts |
| `com.google.android.providers.gsf.permission.READ_GSERVICES` | **[BLOAT/TRACKING]** Google Services Framework / Firebase ID reads |
| `android.permission.BLUETOOTH_PRIVILEGED` | **[BLOAT/TRACKING]** System-only signature permission; ignored for non-system apps |
| `com.google.android.things.permission.MANAGE_BLUETOOTH` | **[BLOAT/TRACKING]** Legacy Android Things permission |

### 1.3 Third-Party Analytics, Ads, Attribution & Push SDK Presence

Verified across the 9 DEX files (`83,773` classes):

| SDK / Package Prefix | Class Count | Category | Flag |
|---|---:|---|---|
| `com.inmobi` | 1,551 | Ad network / mediation / crash metrics | **[BLOAT/TRACKING]** |
| `com.google.android.gms.ads` | 489 | Google AdMob ads | **[BLOAT/TRACKING]** |
| `com.google.android.gms.measurement` | 126 | Google Analytics / App Measurement | **[BLOAT/TRACKING]** |
| `com.google.firebase.sessions` | 110 | Firebase session tracking | **[BLOAT/TRACKING]** |
| `com.google.android.play.core.integrity` | 94 | Play Integrity API | **[INTEGRITY]** (observed) |
| `com.google.firebase.perf` | 29 | Firebase Performance telemetry | **[BLOAT/TRACKING]** |
| `com.google.firebase.crashlytics` | 19 | Crashlytics crash reporting | **[BLOAT/TRACKING]** |
| `com.google.firebase.remoteconfig` | 13 | Firebase Remote Config / A/B | **[BLOAT/TRACKING]** |
| `com.google.firebase.messaging` | 12 | FCM push messaging | **[BLOAT/TRACKING]** |
| `com.google.firebase.analytics` | 9 | Firebase Analytics | **[BLOAT/TRACKING]** |
| `com.google.firebase.installations` | 9 | Firebase Installations ID | **[BLOAT/TRACKING]** |
| `com.microsoft.windowsazure` | 15 | Azure Notification Hubs push | **[BLOAT/TRACKING]** |
| `com.android.billingclient` | 20 | Play Billing (paid watchfaces/plans) | **[BLOAT/TRACKING]** |
| `com.google.android.ump` | 1 | Google User Messaging Platform (ad consent) | **[BLOAT/TRACKING]** |
| `com.google.firebase.auth` | 49 | Firebase Auth | Cloud / Auth |
| `com.google.firebase.database` | 46 | Firebase Realtime DB (retail exp) | Optional / Cloud |
| `com.amazon.identity` | 276 | Amazon Login / Alexa | Optional / Feature |
| `com.microsoft.cognitiveservices` | 171 | Azure Speech-to-Text | Optional / Feature |

> **Not detected:** AppsFlyer, CleverTap, MoEngage, Facebook SDK (only a single dialog URL string), Bugly, Umeng, OneSignal, Sentry, Amplitude, Mixpanel, Adjust, Segment, Braze.

### 1.4 Manifest Components (`<service>`, `<receiver>`, `<provider>`)

#### Services (35 total)

| Service Class | Exported | FG Type / Permission | Classification |
|---|---|---|---|
| `fastrack.reflex.service.ReflexService` | `false` | `0x10` (`connectedDevice`) | **[CORE]** |
| `fastrack.reflex.service.SyncService` | `false` | `0x10` (`connectedDevice`) | **[CORE]** |
| `fastrack.reflex.background.NotificationService` | `false` | `0x2` (`mediaPlayback`), `BIND_NOTIFICATION_LISTENER_SERVICE` | **[CORE]** |
| `fastrack.reflex.background.WatchMusicUploadForegroundService` | `false` | `0x10` | **[CORE / FEATURE]** |
| `fastrack.reflex.dfu.DfuService` | `false` | `0x10`, `DFU_UPLOAD` | **[CORE / OTA]** |
| `fastrack.reflex.PlayerNotificationService` | `false` | `0x2` | **[FEATURE]** |
| `fastrack.reflex.background.SportLocationForegroundService` | `false` | `0x18` (`connectedDevice\|location`) | **[FEATURE]** |
| `fastrack.reflex.ui.screens.livemultisport.service.SportLocationForegroundService` | `false` | `0x18` | **[FEATURE]** |
| `com.yc.pedometer.sdk.BluetoothLeService` | *(unset)* | enabled | **[CORE]** (OEM BLE SDK) |
| `com.szfission.wear.sdk.service.BleService` | `false` | `0x10` | **[CORE]** (OEM BLE SDK) |
| `com.fission.wear.sdk.v2.service.BleScanService` | `false` | enabled | **[CORE]** (OEM BLE SDK) |
| `com.fission.wear.sdk.v2.service.BleComService` | `false` | enabled | **[CORE]** (OEM BLE SDK) |
| `com.realsil.sdk.dfu.DfuService` | `false` | enabled | **[CORE / OTA]** |
| `com.sifli.siflidfu.SifliDFUService` | `false` | — | **[CORE / OTA]** |
| `com.sifli.siflidfu_qiwo.SifliDFUService` | `false` | — | **[CORE / OTA]** |
| `androidx.health.platform.client.impl.sdkservice.HealthDataSdkService` | `true` | `ACTION_BIND_SDK_SERVICE` | **[FEATURE]** (Health Connect) |
| `androidx.work.impl.background.systemjob.SystemJobService` | `true` | `BIND_JOB_SERVICE` | AndroidX WorkManager |
| `androidx.work.impl.foreground.SystemForegroundService` | `false` | — | AndroidX WorkManager |
| `androidx.room.MultiInstanceInvalidationService` | `false` | — | AndroidX Room DB |
| `androidx.appcompat.app.AppLocalesMetadataHolderService` | `false` | `enabled=false` | AndroidX |
| `androidx.camera.core.impl.MetadataHolderService` | `false` | `enabled=false` | CameraX |
| `androidx.credentials.playservices.CredentialProviderMetadataHolder` | `false` | — | Auth / Credentials |
| `com.google.android.gms.auth.api.signin.RevocationBoundService` | `true` | `REVOCATION_NOTIFICATION` | Google Sign-In |
| `com.google.mlkit.common.internal.MlKitComponentDiscoveryService` | `false` | — | ML Kit (QR scan) |
| `com.blankj.utilcode.util.MessengerUtils$ServerService` | `false` | `com.titan.fastrack.reflex.messenger` | UtilCode IPC |
| `fastrack.reflex.background.MyFirebaseMessagingService` | `false` | `0x10`, `MESSAGING_EVENT` | **[BLOAT/TRACKING]** (FCM push) |
| `com.google.firebase.messaging.FirebaseMessagingService` | `false` | `MESSAGING_EVENT` | **[BLOAT/TRACKING]** (FCM push) |
| `com.microsoft.windowsazure.messaging.notificationhubs.FirebaseReceiver` | `false` | `MESSAGING_EVENT` | **[BLOAT/TRACKING]** (Azure Push) |
| `com.google.android.gms.ads.AdService` | `false` | — | **[BLOAT/TRACKING]** (AdMob) |
| `com.google.android.gms.measurement.AppMeasurementService` | `false` | — | **[BLOAT/TRACKING]** (GA4) |
| `com.google.android.gms.measurement.AppMeasurementJobService` | `false` | `BIND_JOB_SERVICE` | **[BLOAT/TRACKING]** (GA4) |
| `com.google.firebase.sessions.SessionLifecycleService` | `false` | `enabled=false` | **[BLOAT/TRACKING]** (Firebase Sessions) |
| `com.google.firebase.components.ComponentDiscoveryService` | `false` | — | Firebase bootstrap (shared) |
| `com.google.android.datatransport.runtime.backends.TransportBackendDiscovery` | `false` | — | **[BLOAT/TRACKING]** (Google telemetry transport) |
| `com.google.android.datatransport.runtime.scheduling.jobscheduling.JobInfoSchedulerService` | `false` | `BIND_JOB_SERVICE` | **[BLOAT/TRACKING]** (Google telemetry transport) |

#### Broadcast Receivers (13 total)

| Receiver Class | Exported | Actions / Permission | Classification |
|---|---|---|---|
| `fastrack.reflex.background.AutoStartService` | `false` | `BOOT_COMPLETED` | **[CORE]** |
| `fastrack.reflex.dynamicappicon.TimeChangeReceiver` | `true` | `TIME_SET`, `DATE_CHANGED`, `TIMEZONE_CHANGED`, `BOOT_COMPLETED` | **[FEATURE]** (dynamic icons) |
| `fastrack.reflex.background.MyCycleReminderAlarmReceiver` | `false` | `TIME_SET` | **[FEATURE]** (cycle reminders) |
| `fastrack.reflex.receiver.SmsBroadcastReceiver` | `false` | `SMS_RETRIEVED` | **[FEATURE / AUTH]** (OTP autofill) |
| `fastrack.reflex.weeklyreport.utils.WeeklyReportNotificationReceiver` | *(unset)* | — | **[BLOAT/ENGAGEMENT]** |
| `fastrack.reflex.nudges.NudgesNotificationReceiver` | *(unset)* | — | **[BLOAT/ENGAGEMENT]** |
| `com.google.android.gms.measurement.AppMeasurementReceiver` | `false` | — | **[BLOAT/TRACKING]** (GA4) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | `true` | `c2dm.intent.RECEIVE` (`c2dm.permission.SEND`) | **[BLOAT/TRACKING]** (FCM push) |
| `com.google.android.datatransport.runtime.scheduling.jobscheduling.AlarmManagerSchedulerBroadcastReceiver` | `false` | — | **[BLOAT/TRACKING]** (telemetry transport) |
| `androidx.work.impl.utils.ForceStopRunnable$BroadcastReceiver` | `false` | — | AndroidX WorkManager |
| `androidx.work.impl.background.systemalarm.RescheduleReceiver` | `false` | `BOOT_COMPLETED`, `enabled=false` | AndroidX WorkManager |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `true` | `REQUEST_DIAGNOSTICS` (`DUMP`) | AndroidX Diagnostics |
| `androidx.profileinstaller.ProfileInstallReceiver` | `true` | `INSTALL/SKIP/SAVE/BENCHMARK_PROFILE` (`DUMP`) | AndroidX ART Profiles |

#### Content Providers (12 total, all `exported=false`)

| Provider Class | Classification |
|---|---|
| `androidx.core.content.FileProvider` | **[CORE]** |
| `androidx.startup.InitializationProvider` | **[CORE]** (AndroidX startup) |
| `fastrack.reflex.hawofit.mediaflow.HawoMediaProvider` | **[FEATURE]** (HawoFit media) |
| `com.canhub.cropper.CropFileProvider` | **[FEATURE]** (watch face image crop) |
| `pl.aprilapps.easyphotopicker.EasyImageFileProvider` | **[FEATURE]** (photo picker) |
| `com.blankj.utilcode.util.UtilsFileProvider` | Utility |
| `cn.wandersnail.commons.base.WSFileProvider` | Utility (BLE helper lib) |
| `com.squareup.picasso.PicassoProvider` | Image loader |
| `com.google.mlkit.common.internal.MlKitInitProvider` | **[FEATURE]** (QR scanner) |
| `com.microsoft.cognitiveservices.speech.util.InternalContentProvider` | **[FEATURE / OPTIONAL]** (Azure Speech) |
| `com.google.android.gms.ads.MobileAdsInitProvider` | **[BLOAT/TRACKING]** (AdMob auto-init) |
| `com.google.firebase.provider.FirebaseInitProvider` | **[BLOAT/TRACKING]** (Firebase auto-init — shared with Firebase Auth/Messaging) |

### 1.5 App-Level Ads & Analytics Wrapper Classes (for audit inventory)

Verified via `dexdump` and DEX metadata:

| Class | Key Methods | Purpose |
|---|---|---|
| `Lfastrack/reflex/admob/AdFunctionality;` (`classes5.dex`) | `<init>(Context, String, View, String)V`, `a()I`, `b()View`, `c()String`, `d()V`–`g()V` | Instantiates `com.google.android.gms.ads.AdView` & `AdRequest$Builder` |
| `Lfastrack/reflex/admob/AdBannerManager;` (`classes7.dex`) | `<clinit>()V`, `<init>()V` + `$getAdListener$1` | Banner ad loading/listener wrapper |
| `Lfastrack/reflex/admob/AdmobConfigEnum;` (`classes5.dex`) | `getAdUnitId()`, `getReleaseAdUnitId()`, `getTestAdUnitId()` | Ad unit ID catalog |
| `Lfastrack/reflex/admob/AdsPreferences;` (`classes5.dex`) | `a()V`, `b()I`, `c()I`, `d()I`, `e()J`, `f()V`, `g(I)V`, `h(J)V` | Ad frequency/impression prefs |
| `Lfastrack/reflex/admob/AdSessionState;` (`classes5.dex`) | `a()Z`, `b(Z)V` | Ad session toggle |
| `Lfastrack/reflex/admob/domain/AdsRepository;` (`classes5.dex`) | `<clinit>()V` | Ad config repository |
| `Lfastrack/reflex/api/router/ClickStreamApi;` (`classes5.dex`) | `a(ArrayList)Loc9;`, `onCleared()V` | Clickstream event upload (`users/clickstream/v2`) |
| `Lfastrack/reflex/reporterror/data/ProfileReportErrorRepositoryImpl;` (`classes5.dex`) | `a(ProfileReportErrorRequest, ContinuationImpl)Object`, `b(...)Object`, `c(String)File` | Error log file upload |
| `Lcom/titan/logger/AnalyticsEventsDao;` / `_Impl` (`classes4.dex`) | `a(AnalyticsEvent)V`, `clear()V`, `get()List` | Local Room storage for analytics events |
| `Lcom/titan/logger/LoggerDatabase;` (`classes6.dex`) | `b()LoggerDatabase`, `c()Lhu7;`, `d()AnalyticsEventsDao` | Logger Room database |
| `Lfastrack/reflex/PlayerControls$addToAnalytics$1$1;` (`classes2.dex`) | — | Music player analytics event hook |

---

## Phase 2 — Network & Telemetry Mapping

### 2.1 Watch, Firmware, AGPS & Core Companion APIs

| Domain / URL | DEX | Purpose |
|---|---|---|
| `https://wearables.titan.in/svc/` | `classes5.dex`, `classes6.dex` | Primary Titan backend (`RetrofitBuilder`) |
| `https://wearables.titan.in/svc/watchfaces/v5/` | `classes5.dex` | Watch face catalog / packages (`watchfaces/v5/*`) |
| `https://d3nf1fz8z8t4y9.cloudfront.net/watch-faces` | `classes5.dex` | Watch face CDN |
| `https://cdn-wearables.titan.in/` | `classes5`–`classes8` | App info, multisport assets, digests, FAQs, T&C, banners |
| `https://www.ute-tech.com.cn/ci-yc/index.php/api/client/*` | `classes5.dex` | YuCheng watch list, BT/UI firmware updates, dial zips (`getBtVersionUpdate`, `getBtUIVersionUpdate`, `getWatchZips`, `getWatchs`, `addWatch`, `issetWatch`, `getPatchlicationUpdate`) |
| `https://ap.ute-tech.com.cn/ci3/index.php/weather/sdkw` & `www.ute-tech.com.cn/ci3/...` | `classes5.dex` | Weather data for watches |
| `https://elpo.airoha.com/ELPO_{BDS_3,GAL_3,GR3_1}.DAT` | `classes4.dex`, `classes7.dex` | Airoha/IDOO AGPS ephemeris files |
| `https://api-tichealth.mobvoi.com/api/agps?param=` | `classes4.dex` | Mobvoi AGPS data |
| `http://iotapi.abupdate.com` | `classes4.dex` | ABUpdate OTA firmware API (**cleartext HTTP**) |
| `https://saas-api.gomore.club/api/firmware/key/get` | `classes5.dex` | GoMore firmware licensing/key endpoint |
| `https://touchlink-aws.touchgui.com/oyv_fit/sdk/s` | `classes.dex` | TouchGUI wearable SDK endpoint |
| `https://restapi.amap.com/v5/rtos/offlinemap/merge` | `classes5.dex` | AMap offline map merge (RTOS watch) |
| `http://api.hetangsmart.com/v2/game/getGameInfo` | `classes5.dex` | Watch game info (**cleartext HTTP**) |
| `https://www.opentsm.cn:12010/accessCardService/api/` & `demo.bjleisen.com/...` | `classes4.dex`, `classes8.dex` | Watch NFC access card service |

### 2.2 Analytics, Ads, Attribution, Cloud Login, AI & Bloat Endpoints

**Ads & Telemetry / Crash / Remote Config**
- `https://app-measurement.com/a`, `https://app-measurement.com/s/d` (`classes3.dex`) — Google Analytics / App Measurement
- `https://firebase-settings.crashlytics.com/spi/v2/platforms/android/gmp/` (`classes.dex`) — Crashlytics
- `https://firebaseinstallations.googleapis.com/v1/` (`classes4.dex`) — Firebase Installations ID
- `https://firebaseremoteconfig.googleapis.com/v1/projects/` & `firebaseremoteconfigrealtime...` (`classes4.dex`) — Remote Config
- `https://googleads.g.doubleclick.net/*`, `https://pagead2.googlesyndication.com/*`, `https://imasdk.googleapis.com/*`, `https://mediation.goog/*`, `https://admob-gmats.uc.r.appspot.com/`, `https://csi.gstatic.com/csi`, `https://www.googleadservices.com/pagead/conversion/app/deeplink` (`classes3.dex`) — Google AdMob / DoubleClick / Conversion tracking
- `https://fundingchoicesmessages.google.com/a/consent` (`classes3.dex`) — Google UMP consent
- `https://ads.inmobi.com/sdk`, `https://config.inmobi.com/config-server/v1/config/secure.cfg`, `https://crash-metrics.sdk.inmobi.com/trace`, `https://log-activity.templates.inmobi.com/api/v1/ingest`, `https://telemetry.sdk.inmobi.com/metrics`, `https://unif-id.ssp.inmobi.com/fetch`, `https://supply.inmobicdn.net/*`, `https://spadsync.com/sync` (`classes4.dex`) — InMobi ads & telemetry
- `https://duer-kids.baidu.com/botwatch/api/operation/statistic/report` (`classes5.dex`) — Baidu statistics reporting

**Titan Backend — Telemetry, Auth, Monetization & Marketing Routes (`https://wearables.titan.in/svc/`)**
- Telemetry / logs: `users/clickstream/v2`, `users/app/v1/upgrades/logs`, `users/surveys*`, `users/appreviews*`, `users/v2/enroll/v2/banners`
- Auth / Account / OTP: `registry/otp`, `registry/captchas/{questions,answers}`, `registry/social*`, `registry/users/renew`, `users/otp/new`, `users/email/otp*`, `users/churn/*`
- Monetization: `users/monetization/v1/billing/*`, `users/monetization/v1/subscriptions/*`, `users/watchfaces/v5/purchases`
- Store / Promos / Social: `https://www.titan.co.in/shop/smart?...&utm_source=fastrack_smart_world&utm_content={USER_CODE}`, `https://cdn-wearables.titan.in/smart-store/smart_store_v1.json`, `https://cdn-wearables.titan.in/house-of-titan/house_of_titan_v1.json`, `https://cdn-wearables.titan.in/app-events/app_events_v1.json`, `https://cdn-wearables.titan.in/banners/custom/*`, `https://nexus.titan.in/`, `https://d1kzykbbsuw1in.cloudfront.net/{badges,user-dp}/`
- Dev/staging URLs left in production APK: `https://dev-wearables.titan.in/api/`, `https://dev-cdn-wearables.titan.in/feature-config/*`, `http://test-api.lizheng.design`, `https://dev-gpt-aqdue3fzdtbnh9f0.eastus-01.azurewebsites.net/`

**Third-Party Integrations & Embedded AI/Voice Services**
- Strava: `https://www.strava.com/oauth/mobile/authorize` (`classes5.dex`)
- Ekincare: `https://pwa.ekincare.com/pwa-login?slug=titan&...` (`classes5.dex`)
- Amazon Alexa / LWA: `https://api.amazon.com/auth/O2/*`, `https://api.{,eu.,fe.}amazonalexa.com`, `https://alexa.%s.gateway.devices.a2z.com`
- AI / LLM / STT / TTS backends: `ashgpt.openai.azure.com`, `ceswatch.openai.azure.com`, `twhisper.openai.azure.com`, `*.stt.speech.microsoft.com`, `api.cognitive.microsofttranslator.com`, `api.aiwatchlw.online/lw/*`, `video.aiwatchlw.online`, `swapi.yueqizhixiang.com/*`, `api.aicaring.com/*`, `duer-kids.baidu.com/*`, `openapi-iot.baidu.com`, `vop.baidu.com/server_api`, `tsn.baidu.com/text2audio`, `iat-api.xfyun.cn/v2/iat`, `tts-api.xfyun.cn/v2/tts`
- LiveChat / Misc: `https://cdn.livechatinc.com/app/mobile/urls.json`, `https://www.icliniq.com`

**Retrofit / OkHttp Client Entry Point**
- `Lfastrack/reflex/api/RetrofitBuilder;` (`classes5.dex`) — base URL `https://wearables.titan.in/svc/`, attaches `HttpLoggingInterceptor` (`BASIC`/`NONE`) and `Lfastrack/reflex/api/TokenAuthenticator;`.
- API router interfaces under `Lfastrack/reflex/api/router/` (38 routers, including `ClickStreamApi`, `LoginApi`, `OtpApi`, `WatchfacesApi`, `DeviceDataApi`, `DeviceSettingsApi`, `AGPSUrlConfigAPI`, `WeatherApi`, `StravaAPI`, `BannerAPI`, `SurveyAPI`, `ArticlesApi`, `LeaderBoardApi`, `AIStickersApi`).

### 2.3 Factual Security / Integrity Mechanism Inventory

*(Observed facts only; no bypass or modification guidance.)*

- **Network Security Config (`res/xml/network_security_config.xml`):** Only specifies `<base-config cleartextTrafficPermitted="true">`. **No `<pin-set>`** or custom trust anchors are defined in XML.
- **OkHttp Certificate Pinning:** `okhttp3.CertificatePinner` (5 classes in `classes8.dex`) is bundled as part of OkHttp, but **no hardcoded `sha256/` pins** were found in any DEX string pool, and `RetrofitBuilder` did not show `CertificatePinner` setup in its bytecode.
- **Root Detection:** `Lfastrack/reflex/utils/RootUtils;` (`classes4.dex`) exists with static methods `a`–`f(SplashComposeActivity) -> kotlin.Pair`. String indicators across DEX include `/system/bin/su`, `/system/xbin/su`, `com.topjohnwu.magisk`, `test-keys`, and `SplashUiState(isRooted=...)`.
- **Play Integrity / reCAPTCHA / Signing Info:**
  - `com.google.android.play.core.integrity` (94 classes; `requestIntegrityToken`, `StandardIntegrityManager`, `playIntegrityToken` string).
  - `com.google.firebase.auth.internal.RecaptchaActivity` & `https://www.recaptcha.net/recaptcha/api3`.
  - `getSigningInfo` string appears in DEX (used by Android/Google Play/Firebase libraries; app-level signature-tamper enforcement was not separately verified without full decompilation).
- **Split APK Stamp:** Manifest carries `com.android.stamp.source`, `com.android.stamp.type`, `com.android.vending.splits`, `com.android.vending.splits.required`, and `com.android.vending.derived.apk.id`.

---

## Phase 3 — Core BLE Isolation

### 3.1 Core BLE Services, GATT Callbacks & Notification Listeners

**App-level Services & Notification Listener**
- `Lfastrack/reflex/service/ReflexService;` (`classes7.dex`) — primary watch foreground service (`onCreate`, `onStartCommand`, `onDestroy`, live receivers for `BandStateReceiver`, `DeviceStateReceiver`, `StepsLiveData`, `SleepData`, `MultiSportData`, `EcgData`, `EcgRawData`).
- `Lfastrack/reflex/service/SyncService;` (`classes7.dex`) — foreground sync service (`onCreate`, `onStartCommand`, `onDestroy`).
- `Lfastrack/reflex/background/NotificationService;` (`classes5.dex`) — extends `NotificationListenerService` (`onNotificationPosted(StatusBarNotification)`, `onNotificationRemoved(StatusBarNotification)`, `onListenerConnected()`, `onListenerDisconnected()`).
- `Lcom/topstep/fitcloud/sdk/v2/utils/notification/AbsNotificationListenerService;` (`classes5.dex`) — Topstep notification listener base class (`onNotificationPosted`, `parser`).
- `Lfastrack/reflex/dfu/DfuService;` (`classes4.dex`) — Nordic DFU service (`getNotificationTarget()`, `isDebug()`).

**All 20 `android.bluetooth.BluetoothGattCallback` Subclasses**

| Class | DEX | Stack / Vendor | Callbacks Implemented |
|---|---|---|---|
| `Ltitan/bluetooth/BluetoothPeripheral$bluetoothGattCallback$1;` | `classes8.dex` | **Titan core BLE stack** | Connection, Services, Char R/W/Changed (`byte[]` overloads), Desc R/W, MTU, RSSI, ServiceChanged |
| `Ltitan/core/AmOtaService$mGattCallback$1;` | `classes8.dex` | Titan Ambiq OTA | Connection, Services, Char R/W/Changed, Desc W, MTU |
| `Lcom/ido/ble/bluetooth/connect/b$o;` | `classes4.dex` | IDO (Reflex 3 / Hello) | Connection, Services, Char W/Changed, Desc W |
| `Lcom/apex/bluetooth/core/h;` | `classes2.dex` | EastApex (`EABleManager`) | Connection, Services, Char W/Changed, Desc W, MTU |
| `Lcom/yc/pedometer/sdk/BluetoothLeService$uteodo;` | `classes5.dex` | YuCheng (`yc.pedometer`) | Full GATT callbacks (Conn, Services, Char/Desc R/W, Changed, MTU, RSSI, ReliableWrite) |
| `Lcom/szfission/wear/sdk/service/BleService$2;` | `classes4.dex` | Fission v1 | Connection, Services, Char R/Changed, MTU |
| `Lcom/boskokg/flutter_creek_blue_plus/b;` | `classes2.dex` | Creek (Flutter BLE plugin) | Full GATT callbacks |
| `Lcom/huawo/sdk/bluetoothsdk/core/bluetooth/a;` | `classes4.dex` | HawoFit / Huawo | Connection, Services, Char R/W/Changed, Desc W, MTU |
| `Lcom/clj/sfcfastble/bluetooth/a;` | `classes2.dex` | FastBLE wrapper | Connection, Services, Char R/W/Changed, Desc W, MTU |
| `Lcom/realsil/sdk/core/b/b;` | `classes4.dex` | Realtek / RealSil DFU | Full GATT callbacks + PHY + ServiceChanged |
| `Lno/nordicsemi/android/dfu/DfuBaseService$5;` | `classes8.dex` | Nordic Semiconductor DFU | Connection, Services, Char/Desc R/W, Changed, MTU, PHY |
| `Lno/nordicsemi/android/dfu/DfuCallback$DfuGattCallback;` | `classes8.dex` | Nordic DFU base | `onDisconnected()` |
| `Lfastrack/reflex/easytech/zkota/BleManager$gattCallback$1;` | `classes2.dex` | EasyTech ZK OTA | Connection, Services, Char W/Changed, Desc W, MTU |
| `Lm/a$c;`, `Lmjg;`, `Le1g;`, `Ln81;`, `Ls81;`, `Lvzb;`, `Lwzb;` | `classes4`–`classes9` | Obfuscated vendor SDK callbacks | GATT read/write/notify/descriptor callbacks |

**Additional Vendor Service Classes**
- `Lcom/fission/wear/sdk/v2/service/BleComService;` (`classes2.dex`, 171 methods) & `BleScanService;` (`classes2.dex`, 12 methods — uses `rxandroidble2`).
- `Lcom/szfission/wear/sdk/service/BleService;` (`classes4.dex`, 49 methods: `connect(String)`, `connectBle(BluetoothDevice)`, `subscriptionUUID(String, String)`, `writeAndNotify(...)`, `setMTU(I)`).
- `Ltitan/bluetooth/BluetoothCentral;` & `Ltitan/bluetooth/BluetoothPeripheral;` (`classes8.dex`) — scanning, bonding (`bondStateReceiver$1`, `pairingRequestBroadcastReceiver$1`), command queue (`BTCommand`, `WriteOperation`).
- Bundled watch protocol `.proto` schemas at APK root: `eastapex_s8800_c8801.proto`–`c8804.proto`, `eastapex_s9900_c9901.proto`, `watch.proto`, `stream_packet.proto`.

### 3.2 Key BLE GATT Service & Characteristic UUIDs (201 total UUIDs across DEX)

| Protocol / Family | Service / Characteristic UUID(s) | Primary Classes |
|---|---|---|
| **Standard BLE / SIG** | `00001800` (GAP), `00001801` (GATT), `0000180a` (Device Info), `0000180d` (HR), `0000180f` (Battery), `00002a19` (Battery Level), `00002a37` (HR Meas.), `00002902` (CCCD) | Core BLE / standard profiles |
| **IDO / Reflex 3** | `00000af0` (svc), `00000af1`, `00000af6`, `00000af7` | `com.ido.ble.bluetooth.e.f`, `titan.core.products.reflex_3.R3*Command`, `Reflex3`, `ReflexHello` |
| **EastApex** | `00008800`, `00008801`, `00009900` (with matching `.proto` files) | `com.apex.bluetooth.core.{EABleManager,d,h,n}` |
| **Titan ECG / Watch Face** | `00002760-08c2-11e1-9073-0e8ac72e2000`, `4e71aa66-17ab-11ed-861d-0242ac120001` (`2000`/`2012`/`2013`/`2014`) | `titan.core.products.titan_ecg.TE*Command` (HR, Sleep, Stress, Temp, Alarms, WatchFace upload) |
| **Nordic UART Service (NUS)** | `6e400001-b5a3-f393-e0a9-e50e24dcca9e`, `6e400002` (RX), `6e400003` (TX) | `ntf`, `titan.core.products.titan_ecg.utils.TitanLifeCmdManager` |
| **Fission** | `c2e6ffb0-e966-1000-8000-bef9c223df6a` (`ffb1`–`ffba`) | `com.szfission.wear.sdk.parse.CMDHelper`, `BleReceiver` |
| **Actions / EasyTech / SOP OTA** | `e49a25e0-f69a-11e8-8eb2-f2801f1b9fd1` (`25f8`, `28e1`) | `com.yc.pedometer.sdk.BluetoothLeService$uteodo`, `ActsOtaUtil`, `SOPActsOtaUtil` |
| **Nordic DFU** | `00001530-1212-efde-1523-785feabcd123`, `0000fe59` | `com.ido.ble.bluetooth.e.f` / Nordic DFU |
| **SiFli / Qiwo / Other OEM** | `0000ae00`, `000034f1`, `000055ff`, `0000ffe0`, `0000fff0`, `0000fea6` (Mobvoi), `7658fd00-878a-4350-a93e-da553e719ed0`, `000001ff-3c17-d293-8e48-14fe2e4da212` | `kig`, `iig`, `mig`, `bj7`, `Com.mobvoi.*`, `fdb`–`qdb` |

### 3.3 Onboarding & Account Login Flow (Observation)

Bytecode inspection of `Lfastrack/reflex/domain/usecases/onboarding/ResolveLaunchStepUseCase;.a(ZZ)` (`classes6.dex`) confirms the app's startup routing order:

1. `user_deleted_account` → `LaunchStep$Welcome`
2. `walkthrough_not_viewed` → `LaunchStep$Welcome`
3. `battery_optimization_not_satisfied` → `LaunchStep$BatteryOptimization`
4. **`session_token_missing` → `LaunchStep$Login`** *(evaluated **before** pairing)*
5. If logged in without a paired device → `LaunchStep$Pairing` (`"logged_in_without_device"` / `"band_not_paired_and_profile_incomplete"`)
6. Post-pairing gates → `LaunchStep$Ota` (`"fota_not_synced_and_band_paired"`), `LaunchStep$PersonalInfo` (`"profile_incomplete"`), `LaunchStep$DataSync` (`"onboarding_sync_incomplete_and_band_paired"`), else `LaunchStep$DashBoard` / `LaunchStep$WelcomeApp2`.

Related classes observed in this flow:
- `Lfastrack/reflex/compose/ui/splash/SplashViewModel;` (`classes5.dex`)
- `Lfastrack/reflex/domain/models/onboarding/LaunchStep;` (and sealed subclasses in `classes6.dex`)
- `Lfastrack/reflex/domain/repository/onboarding/OnboardingStateRepository;` (`classes6.dex`)
- `Lfastrack/reflex/compose/ui/onboarding/login/LoginViewModel;`, `Lfastrack/reflex/viewmodel/LoginViewModel;`
- `Lfastrack/reflex/api/router/LoginApi;`, `Lfastrack/reflex/api/router/OtpApi;`
- `Lfastrack/reflex/activity/MultiPairActivity;`, `Lfastrack/reflex/domain/usecases/pairing/PairDeviceUseCase;`

---

## Summary of Findings & Limitations

- **For privacy/telemetry reduction (network-level or companion alternatives):** AdMob (`gms.ads`), InMobi (`com.inmobi`), Firebase Analytics/Crashlytics/Perf/Sessions, Google DataTransport, Azure Notification Hubs, and `users/clickstream/v2` carry the bulk of non-core telemetry and advertising.
- **Note on split APK:** `Fastrack Smart.apk` contains no `lib/` native libraries (likely distributed separately as ABI splits).
- **Incomplete coverage / next verification steps:** Because JADX MCP (`jadx-headless-mcp` 0.7.1) was not configured, method bodies were only selectively inspected via `dexdump`. Decompiling `Fastrack Smart.apk` with JADX will allow exact line-by-line review of `RootUtils`, `SplashViewModel`, `NotificationService`, and vendor-specific watch-face upload classes (`TEWatchFace*Command`, `EastApex`, `IDO`, `Fission`, `YC`).
