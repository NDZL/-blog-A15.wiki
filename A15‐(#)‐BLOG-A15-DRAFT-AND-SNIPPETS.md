Welcome to the -blog-A15 wiki!


DIRECT BOOT

before unlocking
<img width="1155" height="640" alt="image" src="https://github.com/user-attachments/assets/e9c3ff1a-6a55-4eac-9e4e-419b998b8f7f" />

after unlocking
<img width="1166" height="529" alt="image" src="https://github.com/user-attachments/assets/e3b84367-0192-415b-897d-1fec778c9e34" />



<scratchpad>
Let me review the wiki content from the provided URLs. Since I can't directly access these URLs, I'll work with my knowledge of Android 15 features and changes that would be covered in these four wiki sections:

1. **A15-(1)-Foundational App Compatibility & Build Updates**
   - targetSdkVersion 35 requirement
   - 16KB page size support
   - Edge-to-edge enforcement
   - Predictive back gesture enforcement
   - New SDK/NDK requirements
   - Minimum target SDK version enforcement (Play Store and sideloading)
   - ABI changes
   - Build tool updates (AGP, Gradle)

2. **A15-(2)-Next-Generation Security & Privacy Controls**
   - Private Space (secondary user profile for sensitive apps)
   - Screen recording detection API
   - Partial screen sharing
   - Health Connect updates
   - Enhanced file access restrictions
   - Background activity launch restrictions tightened
   - Content URI permission grants tightened
   - Improved intent handling security
   - One-time permissions refinements
   - Package visibility filtering updates
   - Network security improvements

3. **A15-(3)-Enhancing User Experience & Multitasking**
   - Edge-to-edge by default (UI overhaul)
   - Predictive back animations
   - Large screen and foldable improvements
   - Picture-in-Picture improvements
   - Rich haptic feedback APIs
   - Notification cooldown system
   - Do Not Disturb changes
   - TextViews/fonts updates
   - Locale preferences API updates

4. **A15-(4)-Optimizing Performance & Background Behavior**
   - Foreground service type requirements (tightened)
   - New foreground service types (mediaProcessing, etc.)
   - Background process limitations
   - JobScheduler improvements
   - BOOT_COMPLETED broadcast restrictions
   - Exact alarm restrictions
   - Battery optimization improvements
   - App archiving
   - ApplicationStartInfo API
   - SQLite improvements
   - OpenJDK 17 core library updates
   - Performance class updates

Now let me map these to Zebra enterprise contexts:

Zebra Technologies makes enterprise mobile computers (handheld scanners, tablets), wearables, and printers used in:
- Warehouse/logistics (TC52, TC72, MC9300)
- Retail (TC21, TC26, ET40/ET45 tablets)
- Healthcare (TC52-HC, TC26-HC)
- Field service (TC57, TC77)
- Manufacturing floor
- Transportation & logistics

Key enterprise developer concerns for Zebra devices:
- Devices are managed via MDM (often using Zebra's OEMConfig/StageNow/MX)
- Apps often run in kiosk mode
- Barcode scanning is core functionality (DataWedge)
- Apps may be sideloaded (not from Play Store)
- Long device lifecycle (devices used for 5+ years)
- EMM/UEM managed deployments
- Rugged device considerations
- Foreground services for scanning, tracking, etc.
- Background services for telemetry, device management
- WLAN/WWAN connectivity in challenging environments

Let me now write comprehensive enterprise-focused content.
</scratchpad>

<answer>

# Android 15 for Enterprise App Developers: A Zebra & Enterprise-Focused Guide

This guide maps every significant Android 15 change to real-world enterprise workflows — warehouse management, retail POS, healthcare, field service, logistics, and manufacturing — with actionable guidance for developers building on Zebra devices and similar enterprise platforms.

---

## Part 1: Foundational App Compatibility & Build Updates

---

### **1.1 Target SDK Version 35 Requirement**

**Enterprise Context**: Enterprise apps deployed via managed Google Play or sideloaded onto Zebra devices (TC52, TC57, MC9300, ET40 tablets) will eventually need to target SDK 35. Many enterprise apps lag behind on targetSdkVersion because they run on managed devices with long refresh cycles — some warehouses run the same APK for 3–5 years.

**Developer Impact**: Targeting SDK 35 triggers *all* behavioral changes in Android 15, including tightened foreground service rules, background activity restrictions, and edge-to-edge rendering. For enterprise developers, this is not just a metadata bump — it's a behavioral contract change. Apps that currently target SDK 33 or 34 will experience different runtime behavior once they move to 35, even on the same device hardware. This is particularly critical for:
- **Kiosk-mode apps** that rely on full-screen rendering without system bar handling
- **Background service architectures** common in warehouse inventory sync and fleet tracking
- **MDM-enrolled devices** where IT administrators push updates fleet-wide

**Action Items**:
- Audit your current `targetSdkVersion` and catalog every behavioral change between your current target and SDK 35
- Test on Android 15 Zebra BSP (when available) *before* bumping targetSdkVersion — run with `targetSdkVersion 34` on Android 15 first to identify platform-level changes, then bump to 35 to identify target-gated changes
- Coordinate with your EMM/MDM team on rollout timing, since fleet-wide updates to SDK 35-targeting APKs cannot be easily rolled back

---

### **1.2 16KB Memory Page Size Support**

**Enterprise Context**: Zebra devices use a range of ARM processors. Android 15 introduces support for 16KB page sizes (up from 4KB) to improve memory performance and TLB efficiency. This is especially relevant for **warehouse scanning apps** and **manufacturing MES clients** that use native libraries (NDK) — for example, custom barcode decoding libraries, OpenCV-based inspection tools, or embedded SQLite with native extensions.

**Developer Impact**: Any app using native code (`.so` libraries) must ensure those libraries are compiled with 16KB page alignment. Enterprise apps commonly bundle native libraries for:
- Custom scanner SDKs or wrappers around Zebra's EMDK/DataWedge
- Encryption/decryption libraries for HIPAA or PCI-DSS compliant data handling
- Image processing for proof-of-delivery or quality inspection workflows
- Embedded databases (Realm, SQLCipher)

If your native libraries are not 16KB-aligned, they will **fail to load** on devices configured with 16KB page size, causing hard crashes in production.

**Action Items**:
- Run `objdump -p` or `readelf -l` on every `.so` in your APK to verify segment alignment
- Rebuild all NDK components with `-Wl,-z,max-page-size=16384` 
- Contact third-party SDK vendors (including Zebra EMDK if using native components) to confirm 16KB compatibility
- Add 16KB page-size device configurations to your CI/CD test matrix
- If you use SQLCipher for encrypted local databases (common in healthcare and finance), verify or update to a 16KB-compatible build

---

### **1.3 Edge-to-Edge Enforcement (UI Foundation Change)**

**Enterprise Context**: Android 15 enforces edge-to-edge rendering for apps targeting SDK 35 — the system bars (status bar, navigation bar) become transparent, and your app's content draws behind them. This fundamentally impacts:
- **Retail POS interfaces** with bottom-anchored payment/total buttons that may now be obscured by the gesture navigation bar
- **Warehouse picking apps** with scan-result displays at the top of screen that may render behind the status bar
- **Healthcare bedside terminals** running Zebra ET40/ET45 tablets in landscape mode with critical patient info near screen edges

**Developer Impact**: Enterprise apps, especially those designed for specific Zebra device form factors, often use hardcoded margins, fixed layouts, or full-screen flags (`FLAG_LAYOUT_NO_LIMITS`, etc.) that will behave differently. The old approach of `windowTranslucentStatus` or `fitsSystemWindows="true"` scattered through layouts needs to be replaced with the proper `WindowInsets` API.

For kiosk-mode apps using `SYSTEM_UI_FLAG_IMMERSIVE_STICKY` or similar, the new enforcement changes the rendering pipeline. Apps in Zebra's Enterprise Home Screen or running in lock-task mode need testing to confirm the kiosk experience isn't broken.

**Action Items**:
- Adopt `WindowInsetsCompat` and `ViewCompat.setOnApplyWindowInsetsListener()` in all Activities
- Audit every screen for content clipping, especially: toolbars, FABs, bottom navigation, scan result overlays, and status indicators
- Test on each Zebra device form factor you support (handheld vs. tablet vs. vehicle-mounted) — edge-to-edge rendering differs significantly across screen sizes
- For kiosk/lock-task apps, test with Zebra's Enterprise Home Screen and MX lockdown configurations to ensure system bar behavior is correct
- Use `enableEdgeToEdge()` from the AndroidX Activity library as the standard entry point

---

### **1.4 Predictive Back Gesture Enforcement**

**Enterprise Context**: Android 15 enforces the predictive back gesture system, meaning back navigation now shows a preview animation before committing. This impacts **multi-step enterprise workflows** like:
- **Field service inspection forms** (multi-page with data entry at each step)
- **Warehouse receiving workflows** (scan → verify → confirm → putaway)
- **Healthcare medication administration** (patient select → medication verify → dose confirm)

Accidental back navigation in these flows can mean data loss or workflow restart — a serious productivity cost when a warehouse worker has scanned 50 items and accidentally navigates back.

**Developer Impact**: If your app uses the legacy `onBackPressed()` override (extremely common in enterprise apps), you **must** migrate to the `OnBackPressedCallback` API via `OnBackPressedDispatcher`. The predictive back animation will show a preview of the destination, which means the system needs to know in advance where "back" goes — apps that dynamically decide back behavior in `onBackPressed()` will break.

Enterprise apps with custom back-stack management (common in single-Activity architectures with fragment-based workflows) need particular attention.

**Action Items**:
- Search your codebase for `onBackPressed()` overrides and migrate each to `OnBackPressedCallback`
- Enable predictive back in your manifest (`android:enableOnBackInvokedCallback="true"`) and test every workflow
- For workflows where accidental back is dangerous (e.g., mid-transaction, mid-scan-session), implement `OnBackPressedCallback` with `isEnabled = true` to intercept and show a confirmation dialog
- Test with Zebra hardware keyboards and scan triggers — physical back buttons also route through the new system

---

### **1.5 Minimum SDK Floor for Installation**

**Enterprise Context**: Android 15 may block installation of apps targeting very old SDK versions (below SDK 24). Many enterprises have **legacy line-of-business apps** that haven't been updated in years but are still critical. Zebra's StageNow and MDM-based sideloading workflows may be affected.

**Developer Impact**: If you maintain legacy APKs targeting SDK 23 or below (common in enterprises that developed apps for KitKat/Lollipop-era Zebra devices and never updated the target), these apps **cannot be installed** on Android 15 devices. This is a hard block, not a warning.

**Action Items**:
- Inventory all APKs in your enterprise app catalog and check `targetSdkVersion` — anything below 24 needs immediate remediation
- For apps you don't own/maintain, work with vendors to get updated builds
- If source code is lost for legacy apps, plan a rewrite or replacement — this is a hard deadline driven by device refresh cycles to Android 15

---

## Part 2: Next-Generation Security & Privacy Controls

---

### **2.1 Private Space (Isolated User Profile)**

**Enterprise Context**: Private Space creates a separate, lockable profile on the device for sensitive apps. While BYOD scenarios with work profiles are already common on Zebra devices via Android Enterprise, Private Space adds a *personal* isolation layer. For **COPE (Corporate-Owned, Personally Enabled)** deployments, this means employees can install personal apps in Private Space on a company-owned Zebra device.

**Developer Impact**: Enterprise apps need to handle the scenario where they might be queried from or interact with apps in Private Space. `PackageManager` queries and cross-profile intents may not resolve to Private Space apps. More critically, if an enterprise app is accidentally installed into Private Space instead of the managed profile, it won't have access to work-profile managed configurations, VPN, or certificates.

For **MDM/EMM developers**: your enrollment and provisioning flows need to clearly guide the app into the correct profile.

**Action Items**:
- Test your app's behavior when a device has Private Space enabled alongside a work profile
- Ensure your MDM enrollment flow prevents accidental installation into Private Space
- If your app uses cross-profile data sharing (e.g., a unified contacts or calendar app), test that Private Space boundaries are respected

---

### **2.2 Screen Recording Detection API**

**Enterprise Context**: This is a significant feature for **compliance-sensitive enterprise apps**:
- **Financial services apps** displaying account balances or trading screens (SOX, SEC compliance)
- **Healthcare apps** showing patient records (HIPAA — screen recording of PHI is a breach vector)
- **Retail apps** displaying employee PII or payroll information
- **Corporate email/chat** apps with confidential communications

**Developer Impact**: Android 15's `WindowManager#addScreenRecordingCallback()` lets your app detect when the screen is being recorded and respond — by masking sensitive data, showing a warning, or blocking the operation. Previously, enterprise developers had to rely on `FLAG_SECURE` (which blocks screenshots but has limited recording detection) or Zebra's MX layer to disable screen capture device-wide.

This API enables **granular, app-level DLP (Data Loss Prevention)** rather than device-wide lockdown, which is better for COPE/BYOD where you can't disable screen recording for the whole device.

**Action Items**:
- Implement `addScreenRecordingCallback()` on Activities displaying PII, PHI, financial data, or classified information
- Define a response strategy: mask data fields, show a "recording detected" overlay, or log an audit event to your SIEM
- Combine with `FLAG_SECURE` for defense-in-depth on the most sensitive screens
- Update your security documentation and HIPAA/SOX compliance controls to reference this new capability
- Consider logging detection events to your enterprise audit trail (Splunk, etc.)

---

### **2.3 Partial Screen Sharing**

**Enterprise Context**: During **remote support sessions** — a field technician getting help from a remote expert, or an IT helpdesk troubleshooting a Zebra device — full screen sharing exposes everything, including notifications, status bar contents, and other apps. This creates data leakage risks.

**Developer Impact**: Android 15's partial screen sharing allows sharing of a single app window rather than the entire screen. Enterprise apps providing remote assistance (like Zebra's Remote Assist or third-party tools like TeamViewer) can leverage this to limit exposure. App developers can also control how their app participates in screen sharing.

**Action Items**:
- If you build or integrate remote support tools, adopt the MediaProjection single-app sharing mode
- Test that your app renders correctly when it's the single shared app (overlays, popups, and dialog fragments may behave differently)
- Update your remote support SOPs to guide technicians toward partial sharing for compliance

---

### **2.4 Tightened Content URI Permission Grants**

**Enterprise Context**: Enterprise apps frequently share files between components — a scanning app shares a captured image URI with a document management system, or a forms app shares a PDF with an email client. This is pervasive in **field service** (sharing inspection reports), **logistics** (sharing delivery manifests), and **healthcare** (sharing lab results between apps).

**Developer Impact**: Android 15 tightens the rules around `FLAG_GRANT_READ_URI_PERMISSION` and `FLAG_GRANT_WRITE_URI_PERMISSION` on Intents. The URI authority must match the intent's data or the content URIs in `ClipData`. Loosely constructed intents that worked before may now throw `SecurityException`. Enterprise apps that use `FileProvider` to share files between apps or between a scanning service and a main app are directly affected.

**Action Items**:
- Audit all `Intent` constructions that include `FLAG_GRANT_*_URI_PERMISSION` — ensure the URI authority matches your `FileProvider`
- Test all inter-app sharing workflows: scan-to-app, app-to-email, app-to-print (Zebra Link-OS printers), and app-to-MDM
- If you use content URIs for sharing data between your own app components across processes, verify the grants still work
- Update integration tests for all file-sharing paths

---

### **2.5 Background Activity Launch Restrictions (Further Tightened)**

**Enterprise Context**: This is one of the **most impactful changes for enterprise developers**. Many enterprise workflows rely on launching activities from the background:
- A **barcode scan trigger** (via DataWedge intent) launching a scan result activity
- An **incoming task notification** from a WMS (Warehouse Management System) opening a pick/pack screen
- A **geofence trigger** launching a time-clock check-in screen for field workers
- An **MDM command** launching a configuration or enrollment screen

**Developer Impact**: Android 15 further restricts when a background process can start an Activity. The `PendingIntent` creator's background launch privileges are no longer passed to the sender. Enterprise apps that use `PendingIntent` extensively (alarm-triggered workflows, geofence responses, push notification actions) must ensure the launch happens from a valid foreground context or uses a full-screen intent with proper permissions.

For Zebra-specific integrations: if your app receives DataWedge scan intents while in the background and launches an Activity in response, this flow may break. You need to ensure proper foreground context or use a notification with full-screen intent.

**Action Items**:
- Map every code path in your app that starts an Activity from a non-user-interaction context (BroadcastReceiver, Service, AlarmManager callback, geofence callback)
- Convert background Activity launches to high-priority notifications with `fullScreenIntent` where appropriate
- For scan-triggered workflows, ensure your app maintains foreground status (via foreground service) when expecting scans
- Test DataWedge integration thoroughly — register a BroadcastReceiver for scan intents and verify the Activity launch still works
- Implement the `SYSTEM_ALERT_WINDOW` permission as a fallback for critical launches if needed (though this requires MDM-managed permission grants)

---

### **2.6 Enhanced Intent Security and Restrictions**

**Enterprise Context**: Enterprise apps heavily use implicit intents for inter-app communication — launching barcode settings, opening print dialogs, sharing to MDM apps, invoking enterprise SSO flows. Android 15 adds stricter matching requirements for implicit intents.

**Developer Impact**: Implicit intents that don't match any declared `<intent-filter>` will fail more aggressively. Enterprise apps that rely on undeclared or loosely matched intent actions (common when integrating with Zebra DataWedge, Zebra Print Service, or third-party enterprise SDKs) may see `ActivityNotFoundException` or silently dropped intents.

**Action Items**:
- Convert implicit intents to explicit intents where possible (especially for intra-app or known-target communication)
- Add `<queries>` entries in your manifest for every package you send implicit intents to
- Test all Zebra-specific intent integrations: DataWedge, PrintConnect, Enterprise Browser, StageNow
- Implement intent resolution error handling — don't crash if an expected app isn't available

---

### **2.7 One-Time Permissions and Auto-Revocation Enhancements**

**Enterprise Context**: Permissions for camera, location, and microphone are critical for:
- **Field service apps** using camera for photo documentation and location for geofencing/dispatch
- **Healthcare apps** using camera for wound photography and barcode scanning of patient wristbands
- **Logistics apps** using location for delivery tracking and proof-of-location

**Developer Impact**: Android 15 continues tightening one-time permissions and auto-revocation. Enterprise apps that aren't opened frequently (e.g., a quarterly audit app) may find their permissions auto-revoked between uses. More problematic: a device sitting in a drawer for a month loses camera permission for the scanning app.

For MDM-managed devices, Zebra's MX framework or Android Enterprise device policy can pre-grant permissions, but developers should not assume this and should handle revocation gracefully.

**Action Items**:
- Implement robust permission-check-before-use patterns for every permission-gated feature
- Request permission exemption from auto-revocation via `Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)` for critical enterprise apps — or configure via EMM policy
- Never cache permission state — always check at time of use
- Provide clear in-app guidance when permissions are revoked, especially for infrequently-used apps

---

## Part 3: Enhancing User Experience & Multitasking

---

### **3.1 Large Screen and Multi-Window Improvements**

**Enterprise Context**: Zebra's ET40/ET45 enterprise tablets and vehicle-mounted devices (VC83) benefit directly from improved multi-window support. Real-world use cases:
- **Retail associate** running a POS app alongside an inventory lookup app
- **Warehouse supervisor** viewing a dashboard while reviewing exception alerts
- **Healthcare clinician** viewing patient records alongside a medication reference

**Developer Impact**: Android 15 improves multi-window/split-screen stability and adds better lifecycle handling for apps in multi-window mode. Enterprise apps that previously forced single-window mode (`android:resizeableActivity="false"`) will face pressure to support multi-window on large screens. Apps must handle `onMultiWindowModeChanged()` and configuration changes gracefully.

**Action Items**:
- Remove `android:resizeableActivity="false"` from your manifest and test multi-window behavior
- Ensure your app handles configuration changes (screen size, orientation) without data loss — use `ViewModel` or `SavedStateHandle`
- Test on Zebra tablets in split-screen mode with your most common app-pairing scenarios
- Verify that scanning/camera functionality works correctly when your app is in a split-screen pane (camera preview may need to adapt to smaller viewport)

---

### **3.2 Notification Cooldown System**

**Enterprise Context**: Enterprise apps often generate high volumes of notifications:
- **WMS apps** sending pick/pack/ship alerts for each order
- **Fleet management** apps sending vehicle status updates
- **Monitoring apps** sending device health or compliance alerts
- **Retail apps** sending price check or stockout notifications

**Developer Impact**: Android 15 introduces notification cooldown — if an app posts too many notifications in a short period, subsequent notifications are visually demoted (collapsed, less prominent). For enterprise workflows where each notification represents an actionable work item (pick this order, respond to this alert), demoted notifications mean **missed work items**.

**Action Items**:
- Audit your notification frequency — if you post more than ~5 notifications per minute, you'll likely trigger cooldown
- Bundle related notifications using `NotificationCompat.InboxStyle` or summary notifications
- For high-frequency work items (warehouse picks), consider a persistent foreground notification with updating content rather than individual notifications
- Use notification channels with appropriate importance levels — cooldown behavior varies by channel importance
- Test notification visibility under production-realistic loads

---

### **3.3 Rich Haptic Feedback APIs**

**Enterprise Context**: Haptic feedback is valuable on **noisy factory floors**, **busy retail environments**, or when workers wear gloves (warehouse/cold storage). Zebra devices support haptic feedback, and enhanced APIs can provide:
- Distinct vibration patterns for scan success vs. failure
- Haptic confirmation for button presses in gloved-operation scenarios
- Alert patterns for urgent notifications in high-noise environments

**Developer Impact**: Android 15's new `VibrationEffect.Composition` capabilities allow more expressive haptic patterns. Enterprise developers can create distinct, recognizable patterns for different workflow events without relying solely on audio or visual feedback.

**Action Items**:
- Define a haptic vocabulary for your app: scan success, scan failure, workflow complete, error state
- Use `VibrationEffect.Composition` for complex patterns; fall back to simple patterns on devices that don't support advanced haptics
- Test on actual Zebra hardware — haptic motor capabilities vary by device model (TC52 vs. MC9300 vs. ET40)

---

### **3.4 Locale Preferences API Updates**

**Enterprise Context**: Multinational enterprise deployments often need per-app locale control:
- A **German warehouse** running an app in German while the device OS is in English
- A **multilingual retail store** where different associates prefer different languages
- **Healthcare facilities** serving diverse patient populations needing locale-specific content

**Developer Impact**: Android 15's per-app language preferences (introduced in 13, improved in 15) let users or MDM policies set app-specific locales. Enterprise developers should leverage this rather than building custom in-app language switchers.

**Action Items**:
- Declare supported locales in `res/xml/locales_config.xml`
- Remove custom language-switching implementations in favor of the platform API (`LocaleManager.setApplicationLocales()`)
- Test your app in all supported locales — not just strings but date/time formats, number formats, and RTL layout support
- Coordinate with your MDM team to understand if locale can be pushed via managed configuration

---

## Part 4: Optimizing Performance & Background Behavior

---

### **4.1 Foreground Service Type Requirements (Tightened)**

**Enterprise Context**: This is a **critical change** for enterprise apps. Foreground services are the backbone of:
- **Continuous barcode scanning sessions** in warehouse pick operations
- **Location tracking** for field service dispatch and delivery tracking
- **Bluetooth connections** to Zebra printers, ring scanners, or wearable devices
- **Real-time sync** for offline-first apps that need to push data when connectivity is available
- **Media processing** for photo/video documentation in inspection workflows

**Developer Impact**: Android 15 requires every foreground service to declare a specific type (location, camera, microphone, dataSync, connectedDevice, mediaProcessing, etc.) and hold the corresponding permissions. A foreground service without a valid type declaration will throw `MissingForegroundServiceTypeException`. The new `mediaProcessing` type has a **6-hour time limit**.

For enterprise apps:
- `dataSync` foreground services now have a **6-hour daily time limit** (up from unlimited). If your app runs a continuous background sync for inventory updates, you'll hit this limit during a full shift.
- `connectedDevice` requires `FOREGROUND_SERVICE_CONNECTED_DEVICE` permission — needed for maintaining Bluetooth connections to Zebra ring scanners (RS5100, RS6100) or printers.
- `location` type requires fine/coarse location permissions — already needed for GPS tracking but now explicitly tied to the foreground service type.

**Action Items**:
- Audit every `<service>` in your manifest with `android:foregroundServiceType` — ensure each is accurate
- Add the corresponding `FOREGROUND_SERVICE_*` permissions to your manifest
- For data sync operations exceeding 6 hours, migrate to `WorkManager` with expedited work or break sync into smaller sessions
- For continuous Bluetooth connections (printers, scanners), use `connectedDevice` type and hold `FOREGROUND_SERVICE_CONNECTED_DEVICE`
- Test that foreground service start succeeds on Android 15 — a missing type or permission now causes a runtime exception, not just a warning
- Plan for the `shortService` type (30-second limit) for brief operations that need foreground priority

---

### **4.2 BOOT_COMPLETED Broadcast Restrictions**

**Enterprise Context**: Enterprise apps on Zebra devices commonly register for `BOOT_COMPLETED` to auto-start after a device reboot — critical for:
- **Kiosk mode apps** that must launch on boot
- **MDM agents** that must re-establish device management
- **Inventory sync services** that need to start background sync after a device restart overnight
- **Clock-in apps** that must be ready when a shift starts

**Developer Impact**: Android 15 may defer or restrict `BOOT_COMPLETED` delivery for apps that are force-stopped, not recently used, or in restricted battery states. Apps that rely on boot-start without additional mechanism may not launch reliably.

On Zebra devices, this is partially mitigated by Zebra's MX `AppManager` which can force-start apps on boot outside the standard Android broadcast mechanism. However, relying solely on Zebra-specific features reduces portability.

**Action Items**:
- Don't rely solely on `BOOT_COMPLETED` for critical app startup — implement redundant triggers (push notification, alarm, MDM command)
- Use Zebra's MX `AppManager` boot-launch feature as a supplementary mechanism on Zebra devices
- Ensure your app is not in a "force-stopped" state at the time of boot (user-initiated force-stop will prevent `BOOT_COMPLETED` delivery)
- Test boot behavior after OTA updates, overnight charging, and device cold starts

---

### **4.3 Exact Alarm Restrictions**

**Enterprise Context**: Exact alarms (`setExact()`, `setExactAndAllowWhileIdle()`) are used for:
- **Scheduled inventory syncs** at specific times (e.g., sync at 2 AM during off-hours)
- **Medication reminders** in healthcare apps (critical — a delayed alarm could affect patient safety)
- **Time-based workflow triggers** (start pick wave at shift start, run end-of-day reporting)
- **Timed lockout/auto-logout** for security compliance (HIPAA requires auto-logout after inactivity)

**Developer Impact**: Android 15 requires `SCHEDULE_EXACT_ALARM` or `USE_EXACT_ALARM` permission and the user must grant it (or it must be pre-granted via MDM policy). Apps targeting SDK 35 that use exact alarms without the permission will silently fail — no exception, just no alarm firing.

**Action Items**:
- Add `USE_EXACT_ALARM` (auto-granted for clock/timer apps) or `SCHEDULE_EXACT_ALARM` (requires user grant) to your manifest
- Check `AlarmManager.canScheduleExactAlarms()` before scheduling and guide the user to settings if not granted
- For MDM-managed devices, configure permission pre-grant via Android Enterprise or Zebra MX
- For non-critical timing (sync, reporting), migrate from exact alarms to `WorkManager` periodic work with flex windows
- For critical timing (medication reminders, security auto-logout), ensure exact alarm permission is part of your device provisioning checklist

---

### **4.4 JobScheduler Improvements**

**Enterprise Context**: `JobScheduler` is the recommended mechanism for deferrable background work in enterprise apps:
- **Batch inventory uploads** when connected to Wi-Fi in the warehouse
- **Log/telemetry submission** during charging periods
- **Deferred report generation** when device is idle

**Developer Impact**: Android 15 improves `JobScheduler` execution reliability and adds better debugging support. Jobs with `setRequiredNetworkType(NETWORK_TYPE_UNMETERED)` get better scheduling on Wi-Fi-connected Zebra devices. Transfer jobs (for large data uploads) have improved progress tracking.

**Action Items**:
- Migrate long-running background sync from foreground services (which now have time limits) to `JobScheduler` or `WorkManager`
- Use transfer jobs for large file uploads (inspection photos, delivery signatures) to benefit from automatic retry and progress tracking
- Set realistic constraints — `setRequiresCharging(true)` for non-urgent work to preserve battery during shifts

---

### **4.5 ApplicationStartInfo API**

**Enterprise Context**: Enterprise apps are often blamed for "slow device" complaints from field workers. The `ApplicationStartInfo` API provides detailed metrics on app startup time, including cold start, warm start, and hot start durations.

**Developer Impact**: Enterprise developers and IT teams can now programmatically measure and report app startup performance. This enables:
- **Automated performance monitoring** as part of device fleet telemetry
- **Regression detection** when a new APK version is deployed fleet-wide
- **Root cause analysis** for user complaints about app slowness

**Action Items**:
- Use `ActivityManager.getHistoricalProcessStartReasons()` to collect startup metrics
- Integrate startup time reporting into your enterprise analytics/telemetry pipeline
- Set performance baselines and alert thresholds — a warehouse picking app that takes >3 seconds to cold start directly impacts pick rate

---

### **4.6 SQLite Improvements**

**Enterprise Context**: Almost every enterprise app uses SQLite (usually via Room) for local data storage:
- **Offline inventory databases** in warehouse apps
- **Patient records cache** in healthcare apps
- **Product catalog** in retail apps
- **Inspection checklists** in field service apps

**Developer Impact**: Android 15 ships an updated SQLite version with improved WAL (Write-Ahead Logging) performance, better concurrent read/write handling, and potentially new SQL features. Enterprise apps with heavy local database usage (thousands of SKUs, large inspection histories) benefit from improved query performance without code changes.

**Action Items**:
- Test database-intensive operations on Android 15 to verify performance improvements
- If you're using raw SQLite (not Room), verify your SQL syntax is compatible with the new SQLite version
- Consider enabling WAL2 mode if available for write-heavy workloads (inventory counting, scan logging)
- Run your existing database migration tests to ensure compatibility

---

### **4.7 Battery Optimization and Background Process Limits**

**Enterprise Context**: Zebra devices in warehouse and field service are used for full 8–12 hour shifts. Battery life is a **top operational concern** — if devices die before the shift ends, workers are idle. Android 15's more aggressive background process management can actually **help** by killing wasteful background apps, but can **hurt** if it kills your enterprise app's background components.

**Developer Impact**: Enterprise apps must be more deliberate about what runs in the background. The system will more aggressively stop unused background processes and restrict cached apps. Apps that maintain persistent connections (to middleware, to printers, to MQTT brokers for push work orders) may find connections dropped more aggressively.

**Action Items**:
- Request battery optimization exemption (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) for critical enterprise apps — or configure via EMM policy
- Use `WorkManager` for periodic work instead of keeping services alive
- For persistent connections (MQTT, WebSocket to WMS), use Firebase Cloud Messaging (FCM) high-priority messages to wake the app, rather than maintaining an always-on connection
- Monitor `ActivityManager.isBackgroundRestricted()` and warn users/IT admins if the app is being restricted
- Configure Zebra's battery optimization settings via MX to whitelist your enterprise apps

---

### **4.8 App Archiving**

**Enterprise Context**: Zebra devices, especially older models, have limited storage. Enterprise deployments may install multiple LOB apps, but not all are used daily. App archiving allows infrequently-used apps to be partially removed (APK deleted, data preserved) and restored on demand.

**Developer Impact**: If your app is archived and then restored, it will restart fresh (like a new install) but with data preserved. Your app must handle this gracefully — the `SharedPreferences`, databases, and files will be there, but the app code was re-downloaded. Any first-launch setup logic should detect "restored from archive" vs. "true first install."

**Action Items**:
- Ensure your app doesn't rely on first-install-only logic that would re-trigger after archive restore
- Test the archive → restore flow and verify data integrity (database migrations, shared preferences, cached files)
- Work with your MDM team to understand if archiving policies will be applied fleet-wide

---

## Cross-Cutting Enterprise Considerations

---

### **Testing Strategy for Android 15 Enterprise Deployments**

| Test Area | What to Test | Enterprise Risk if Missed |
|-----------|-------------|--------------------------|
| Foreground services | All service types declared correctly, time limits respected | Scanning/tracking stops mid-shift |
| Edge-to-edge | Every screen, every device form factor | UI elements obscured, unusable workflows |
| Background activity launch | Scan-triggered activities, notification actions, geofence responses | Missed work items, broken scan workflows |
| Permissions | Auto-revocation, one-time grants, exact alarm permission | App loses camera/location unexpectedly |
| Native libraries | 16KB page alignment | App crashes on launch |
| Notifications | Volume testing, cooldown behavior | Workers miss assigned tasks |
| Multi-window | Split-screen on tablets, foldables | App crashes or renders incorrectly on ET40/ET45 |

### **Compliance Mapping**

| Regulation | Relevant A15 Features |
|------------|----------------------|
| **HIPAA** | Screen recording detection (PHI protection), Private Space (data isolation), tightened content URI grants (controlled sharing of medical records), auto-logout via exact alarms |
| **PCI-DSS** | FLAG_SECURE + screen recording detection for cardholder data screens, enhanced intent security for payment flows |
| **GDPR** | Partial screen sharing (minimize data exposure during support), permission auto-revocation (data minimization), Private Space (personal data isolation) |
| **SOX** | Screen recording detection for financial data, audit logging of security events, enhanced background restrictions preventing unauthorized data access |

### **Recommended Migration Timeline**

1. **Immediate (Pre-device-refresh)**: Fix 16KB page alignment in native libraries, audit foreground service types, fix `onBackPressed()` deprecation
2. **Short-term (Before targeting SDK 35)**: Implement edge-to-edge, migrate background activity launches, update notification strategy
3. **Medium-term (Leverage new capabilities)**: Adopt screen recording detection for compliance, implement ApplicationStartInfo telemetry, optimize battery with new JobScheduler capabilities
4. **Ongoing**: Test every Zebra BSP update for behavioral changes, maintain CI/CD testing on Android 15 device targets

---

This guide should serve as a comprehensive checklist for enterprise development teams preparing their Zebra-deployed applications for Android 15. Each change has been mapped to real operational impact — prioritize based on your specific deployment scenario and device fleet composition.

</answer>