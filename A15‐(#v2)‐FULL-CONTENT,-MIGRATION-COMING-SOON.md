# Android™ 15: A Blueprint for the Modern Enterprise

<p><span style="float: left; font-size: 4.5em; line-height: 0.8; margin-right: 0.1em; font-weight: bold;">G</span>et ready, developers! Android 15 is on the horizon, and it’s more than just an incremental update—it's a significant leap forward designed to enhance the stability, security, and performance of our enterprise solutions. While new OS updates often feel like a list of hurdles, Android 15 is packed with powerful new APIs and platform changes that we can leverage to build more robust, efficient, and reliable applications with a focus on zero downtime.

This release is all about creating a more secure and stable ecosystem. In this deep-dive, we'll explore everything you need to know, from crucial Foreground Service restrictions to exciting new UX enhancements for large screens. Let's dive in and get your apps ready to harness the full potential of Android 15. The following are the topics I've covered:

## Foundational App Compatibility & Build Updates

*   [Minimum Target SDK Version Enforcement](#bolstering-enterprise-security-target-sdk-version-bumped-to-24)
*   [16 KB Page Size Support](#future-proof-your-app-unlocking-performance-with-the-16-kb-page-size-mandate)

## Next-Generation Security & Privacy Controls

*   [Private Space](#private-space)
*   [Safer Intents](#hardening-your-app-s-communication-a-guide-to-safer-intents-in-android-15)
*   [Background Launch protection](#protecting-your-app-s-foreground-background-launch-restrictions-in-android-15)
*   [Phasing out legacy TLS](#hardening-network-security-retiring-legacy-tls)
*   [App/Screen Recording Detection](#app-screen-recording-detection)
*   [Credential Manager with Integrated Biometrics](#key-improvements-in-android-15-credential-manager)
*   [Enhanced Intent Security](#precision-deep-linking-enhanced-intent-resolution)


## Enhancing User Experience & Multitasking

*   [Partial Screen Sharing](#focused-collaboration-partial-screen-sharing)
*   [Large Screen Multitasking](#empowering-productivity-advanced-large-screen-multitasking)
*   [Edge-to-Edge UI Changes](#mandatory-edge-to-edge-ui-updating-your-app-s-chrome)


## Optimizing Performance & Background Behavior

*   [Foreground Service Restrictions at Boot](#guaranteeing-zero-downtime-smarter-boot-and-background-behaviors)
*   [Direct Boot](#direct-boot-in-android-15)
*   [New `mediaProcessing` Foreground Service](#efficiently-handling-heavy-lifting-the-mediaprocessing-foreground-service)

## Testing Strategy and Migration Timeline
* [Suggested Testing Actions](#suggested-testing-strategy)
* [Suggested Migration Actions](#suggested-migration-timeline)

<br>

<img width="107" height="67" alt="image" src="https://github.com/user-attachments/assets/64647d59-89e5-4514-a675-dbb93c04d79f" />

## The Big Reveal ➡ Accelerate Your Android 15 Strategy With The Power Of AI

* [Get Ready for the Android Migration Framework](#get-ready-for-the-android-migration-framework)

<br>

---

<br>

 
## Foundational App Compatibility & Build Updates


This section covers the most critical, non-negotiable changes that will require immediate attention from developers to ensure their applications can be installed and run correctly on Android™ 15 devices.

<a id="minimum-target"></a>

### Bolstering Enterprise Security: Target SDK Version Bumped to 24

In the enterprise world, stability and security are paramount. Every update should strengthen the device ecosystem against threats and ensure predictable app behavior. With Android 15, we're seeing another significant step in this direction as the minimum installable `targetSdkVersion` is increased from 23 to 24.

This isn't just a number change; it's a deliberate move to secure the enterprise fleet and guarantee that all applications adhere to modern Android standards.

#### The "Why": Closing a Common Malware Loophole

For years, malicious actors have intentionally targeted older API levels to bypass critical security and privacy protections introduced in newer Android versions. A classic example is targeting API level 22 to sidestep the robust runtime permission model that Google introduced with Android 6.0 (API level 23). By forcing apps to target at least API 24, Android 15 effectively shuts the door on this tactic, making it significantly harder for malware to infiltrate devices and compromise corporate data.

For enterprise deployments, this means a higher baseline of security and a more trustworthy application environment across your entire device fleet.

#### The Practical Impact for Developers

**On a fresh install**, attempting to install an app with a `targetSdkVersion` below 24 will fail. You will see a clear error in Logcat, preventing the deployment of non-compliant applications:

```
INSTALL_FAILED_DEPRECATED_SDK_VERSION: App package must target at least SDK version 24, but found 7
```

**For devices upgrading to Android 15**, it's important to note that any existing apps targeting a lower API level will remain installed and functional. This ensures a smooth transition for your device fleet without immediate breakage. However, any new updates to those apps must meet the new API level requirement.

#### How to Test Legacy Apps

We understand that testing and validation are key parts of the development lifecycle. If you have a legitimate need to test an older application that doesn't meet the new API level requirement, you can bypass this restriction using the following ADB command:

```bash
adb install --bypass-low-target-sdk-block FILENAME.apk
```

This command provides a necessary escape hatch for development and debugging purposes, ensuring you can still manage legacy app validation while moving your production applications forward.

<br>

<a id="16-kb"></a>

### Future-Proof Your App: Unlocking Performance with the 16 KB Page Size Mandate

As device manufacturers push the boundaries with more powerful hardware, the Android platform is evolving to take full advantage of it. With Android 15, we're seeing a significant architectural enhancement: support for 16 KB memory page sizes.

While this may sound like a low-level change, it's a forward-looking move that unlocks tangible performance benefits and ensures your application is ready for the next generation of high-memory devices. For developers, this isn't just a maintenance task; it's a mandatory step to guarantee compatibility on Google Play and an opportunity to deliver a faster, more efficient user experience.

#### What's in It for You? The Performance Gains

Migrating to 16 KB support isn't just about compatibility; it's about performance. Devices configured with 16 KB pages see impressive system-wide improvements that your app can inherit simply by being compliant. Initial testing has shown:

*   **Faster App Launches:** Apps start roughly **3–5% faster** on average, with some seeing gains of up to **30%** under heavy memory pressure.
*   **Reduced Power Consumption:** App launches draw about **4–5% less power**, contributing to better battery life.
*   **Quicker Camera Start-up:** Camera launches are around **5–7% faster**, both from cold and hot starts.
*   **Faster System Boot:** Devices boot approximately **8% faster**, saving close to **one full second** on startup.

By rebuilding your app now, you ensure it can leverage these gains and offer a snappier experience on the latest devices.


#### Hints from the IDE
Android Studio prompts you about this new requirement. You can see a baloon like this one
  
<img width="912" height="108" alt="image" src="https://github.com/user-attachments/assets/133123cc-31d0-4d9c-98a5-ffe75b7424ca" />

(example taken from the usage of an old version of the Zebra AI DataCapture SDK. Such a behavior has now been fixed and the baloon no longer appears.)

#### The Official Google Play Mandate: Where We Stand Today

Google has enforced a **formal compatibility requirement** for 16 KB page sizes, and the primary deadline has already passed. Here is the full timeline:

| Deadline | Requirement | Status |
| :--- | :--- | :--- |
| **November 1, 2025** | All **new apps and app updates** targeting Android 15+ (API 35) must be 16 KB compatible. | ✅ **Already in effect.** Non-compliant apps are no longer distributed to 16 KB devices. |
| **May 31, 2026** | Hard deadline for developers who requested an **extension** through the Play Console. | ⏳ **Approaching.** Roughly 2.5 months remain. |

Since November 1, 2025, the Google Play Console has been **actively blocking non-compliant app bundles** from being distributed to devices configured with 16 KB page sizes. If you upload a non-compliant build today, it will be rejected for those devices. If you previously requested an extension, you have until **May 31, 2026** to submit a compliant build — after that date, no further exceptions will be granted.

> **Note:** Some developers may have received earlier notifications referencing an August 2025 deadline. Google officially clarified that these were sent in error. The enforced date was **November 1, 2025**.

**If your app is not yet compliant, the time to act is now.** The final extension window closes on May 31, 2026, and any app that remains non-compliant after that date will be unable to publish updates for 16 KB devices under any circumstances.

#### Who Needs to Act?

The action required depends on your app's codebase:

*   **If you use any native code (C/C++):** Action is required. This includes native code you've written directly with the NDK or, more commonly, native libraries included in third-party SDKs and libraries you depend on. You will need to recompile your app with an updated toolchain (NDK r28+ and AGP 8.5.1+).
*   **If your app is 100% Kotlin or Java:** You're already compliant! However, it is still highly recommended to test your app in a 16 KB environment to catch any unexpected regressions.

If you're unsure, you can use Android Studio's **APK Analyzer** to inspect your final package and identify any native `.so` files. You can also check compliance status directly in the **Play Console's App Bundle Explorer**.

#### The Path Forward: Rebuild and Test

Getting your app ready is a straightforward process:
1.  **Check for Impact:** Use the APK Analyzer or the Play Console's App Bundle Explorer to see if your app or its dependencies include native code.
2.  **Rebuild Your App:** Update your toolchains (NDK r28+, AGP 8.5.1+) and recompile your app to ensure correct ELF segment alignment for 16 KB pages. Remove any hardcoded 4 KB page size constants in your native code.
3.  **Test Thoroughly:** Use the Android 15 Emulator system images configured for a 16 KB page size to validate that your app runs flawlessly.
4.  **Act Before May 31, 2026:** If you are operating under an extension, this is your absolute final deadline. Plan your release cycle accordingly to avoid being locked out of updates for 16 KB devices.

<br>

### Action Items Recap for Foundational App Compatibility & Build Updates
- Audit your current targetSdkVersion and catalog every behavioral change between your current target and SDK 35
- Inventory all APKs in your enterprise app catalog and check targetSdkVersion — anything below 24 needs immediate remediation
- Test on Android 15 Zebra BSP (when available) before bumping targetSdkVersion — run with targetSdkVersion 34 on Android 15 first to identify platform-level changes, then bump to 35 to identify target-gated changes
- Rebuild all NDK components with `-Wl,-z,max-page-size=16384` ([Linker's options](https://linux.die.net/man/1/ld))
- Contact third-party SDK vendors (including Zebra) to confirm 16KB compatibility

<br>

---

<br>


## Next Generation Security


This group focuses on the significant enhancements Android 15 introduces to protect sensitive enterprise data, secure app interactions, and give users more control, leading to a more robust and trustworthy device ecosystem.

<a id="private-space"></a>
### Private Space

Private Space cannot be created inside the Work Profile. It is a feature that lives under the personal (primary) profile only. This is confirmed by both the [AOSP Private Space documentation](https://support.google.com/work/android/answer/15534296?hl=en#zippy=%2Cwhat-management-sets-can-this-feature-be-used-for) and the [Android 15 Enterprise FAQs](https://support.google.com/work/android/answer/15534296?hl=en).

For enterprise devices, the intent behind the Private Space is that
- Work Profile → controlled by the IT admin
- Private Space → controlled by the end-user

This is for sure true for BYOD-enrolled devices. However, for COPE mode enrolled devices, IT admins do have some control over Private Space:

- Admins can block the creation of Private Space entirely using UserManager.DISALLOW_ADD_PRIVATE_PROFILE [[doc-1]](https://support.google.com/work/android/answer/15534296?hl=en).
- App allowlists and blocklists defined for the personal profile also apply to Private Space [[doc-2]](https://support.google.com/work/android/answer/15528640?hl=en).
- Admins can remove/delete an existing Private Space on managed devices [[doc-3]](https://www.applivery.com/docs/mobile-device-management/android-mdm/configurations/private-spaces-on-android-devices/).

So Private Space is not entirely beyond IT's reach on all device types—only on BYOD devices is it fully user-controlled.

For devices lacking a personal profile, so _fully managed_ by an organization, Private Space is not available at all.

<br>

<a id="netsec"></a>
### Hardening Your App's Communication - A Guide to Safer Intents in Android 15

In a complex mobile environment, ensuring that your app communicates predictably and securely is essential. An `Intent` sent from your app should arrive at its intended destination without risk of being intercepted by an unintended component. With Android 15, Google is tightening the rules around `Intent` resolution for apps targeting API 35+, making your app's behavior more robust and secure.

#### The "Why": From Ambiguity to Precision

Previously, the `Intent` resolution system could be permissive, sometimes allowing intents to be delivered to components they weren't explicitly designed for. This ambiguity could lead to unpredictable behavior or, in a worst-case scenario, security vulnerabilities.

Android 15 closes these gaps by enforcing two key rules for apps targeting the new SDK:

1.  **Exact Component Matching:** If you create an `Intent` that explicitly targets a specific component, it must now accurately match that component's `intent-filter` specifications.
2.  **Actions are Now Mandatory for Matching:** An `Intent` sent without an action will no longer match *any* `intent-filter`.

These changes ensure that intents are delivered with precision, eliminating ambiguity and making your app's interactions safer and more predictable.

#### Your Diagnostic Assistant: `StrictMode` for Intents

You might be thinking, "How do I find where my app might be violating these new rules?" This is where `StrictMode` comes in — and if you've used it before, you'll feel right at home.

`StrictMode` is a developer tool that helps catch accidental mistakes at development time — for example, its `VmPolicy` can flag leaked resources, cleartext network traffic, or, since Android 12 (API 31), unsafe `Intent` launches. It doesn't crash your app; it simply surfaces potential issues so you can fix them before they reach production.

While `detectUnsafeIntentLaunch()` is not new to Android 15, the tightened enforcement *is* — meaning violations that were previously silent will now cause real failures for apps targeting API 35+. Running this check now is your best early-warning system.

#### How to Enable It

To get detailed logs about any unsafe `Intent` usage in your app, add the following to your `Application.onCreate()` method during development — ideally before any other initialization, to catch violations as early as possible:

```kotlin
override fun onCreate() {
    super.onCreate()
    // Enable StrictMode to detect unsafe intent launches
    // Note: detectUnsafeIntentLaunch() was introduced in API 31 (Android 12)
    if (BuildConfig.DEBUG) {
        StrictMode.setVmPolicy(
            StrictMode.VmPolicy.Builder()
                .detectUnsafeIntentLaunch()
                .penaltyLog() // Log violations to Logcat
                .build()
        )
    }
}
```

By enabling this check in your debug builds ahead of your API 35 migration, you can identify and fix any legacy `Intent` patterns before they become runtime failures — ensuring a smooth transition to Android 15 and a more secure, robust application for your users.

<br>

<a id="backgrndstart"></a>
### Protecting Your App's Foreground: Background Launch Restrictions in Android 15

The Android platform has been progressively restricting background apps from unexpectedly jumping into the foreground. Android 15 continues this work, closing loopholes that could be exploited to hijack the user experience or elevate privileges.

#### Tighter Control Over `PendingIntent`-Based Privilege Transfer

In Android 14, I covered `setPendingIntentBackgroundActivityStartMode()`, which gave `PendingIntent` *creators* explicit control over whether a receiving app could use that intent to launch a background activity. Android 15 tightens this further from the *sender's* side: an app can no longer automatically transfer its background launch privileges through a `PendingIntent` unless that transfer is explicitly authorized — closing a loophole where a background app could ride the privilege coattails of another app with a visible window.

#### No More "Visible Window" Loophole

Previously, an app with any visible UI element — such as a system alert window or overlay — could exploit that presence to qualify for background activity launches. Android 15 closes this: a visible window alone is no longer sufficient to grant background launch rights. Foreground transitions must now be explicitly authorized.

<br>

<a id="legacy-tls"></a>
### Hardening Network Security: Retiring Legacy TLS

Android 15 is raising the bar for network security by restricting the use of outdated TLS 1.0 and 1.1 protocols. While these versions have been deprecated for years, apps targeting Android 15 will now be disallowed from using them for network connections.

To prepare, developers should audit their backend infrastructure to ensure all services support TLS 1.2 or 1.3. This transition not only hardens your app’s security posture but also contributes to a more secure and reliable enterprise ecosystem. It’s a proactive step toward maintaining the highest standards of data integrity for your users.

[This code snippet](https://github.com/NDZL/-blog-A15/blob/7c5698264758da61f6bb061c938233a7cefc8a2c/a15-blog/src/main/java/com/ndzl/a15_blog/A15BlogMainActivity.kt#L270) shows how to deal with different TLS protocol versions.
As an example, on Android 15 I got these results when probing `cxnt48.com` on port 443

<img width="963" height="111" alt="image" src="https://github.com/user-attachments/assets/b58d5193-7910-4d1a-85fb-8db5e16bdf32" />

Differently, for `www.anthropic.com:443` TLS v1.3 is also supported.

<img width="842" height="198" alt="image" src="https://github.com/user-attachments/assets/1d3aa4b0-c77f-4f9a-9f91-11533353e1e5" />

<br>

<a id="app-recording-detection"></a>
### App/Screen Recording Detection

This is a significant feature for **compliance-sensitive enterprise apps**:
- **Financial services apps** displaying account balances or trading screens (e.g. US SOX and SEC compliance)
- **Healthcare apps** showing patient records like GDPR, HIPAA compliance — screen recording of protected healthcare information (PHI) is a breach vector
- **Retail apps** displaying employee personal identifiable information (PII) or payroll information
- **Corporate email/chat** apps with confidential communications

Android 15's `WindowManager#addScreenRecordingCallback()` lets your app detect when the screen is being recorded and respond — by masking sensitive data, showing a warning, or blocking the operation. Previously, enterprise developers had to rely on `FLAG_SECURE` (which blocks screenshots but has limited recording detection) or Zebra's MX layer to disable screen capture device-wide.

This API enables **granular, app-level DLP (Data Loss Prevention)** rather than device-wide lockdown, which is better for COPE/BYOD where you can't disable screen recording for the whole device.

**Action Items**:
- Implement `addScreenRecordingCallback()` on Activities displaying PII, PHI, financial data, or classified information
- Define a response strategy: mask data fields, show a "recording detected" overlay, or log an audit event to your SIEM
- Combine with `FLAG_SECURE` for defense-in-depth on the most sensitive screens
- Update your security documentation and HIPAA/SOX compliance controls to reference this new capability
- Consider logging detection events to your enterprise audit trail (Splunk, etc.)

[Here is the code](https://github.com/NDZL/-blog-A15/blob/master/a15-blog/src/main/java/com/ndzl/a15_blog/A15BlogMainActivity.kt#L200) I used to exercise this feature.

I started with a screen where sensitive information is displayed

<img width="391" height="198" alt="image" src="https://github.com/user-attachments/assets/3d54a20f-49ef-4c16-aaba-517c2931b05e" />

The recording detection is active. Note how the sensitive information gets masked since the recording's first instance.

<img width="314" height="528" alt="image" src="https://github.com/user-attachments/assets/e75be01c-c498-47a1-a013-d9d51e616f03" />


The official documentation [is found here](https://developer.android.com/about/versions/15/features#screen-recording-detection).

<br>

<a id="credential-manager-with-integrated-biometrics"></a>
### Key Improvements in Android 15 Credential Manager

#### Automatic Biometric Prompt in the Bottom Sheet
- **Android 15 allows the biometric prompt to appear directly within the Credential Manager bottom sheet** as part of credential (especially passkey) selection. This means users only tap once: selecting their account triggers biometric authentication within the flow, **removing the need for your app to separately invoke** `BiometricPrompt` for passkey authentication.
- The **single-tap sign-in** is especially prominent for passkeys. The API displays the credential details and immediately presents a biometric confirmation for the selected item, streamlining the experience (face/fingerprint/PIN).
- **Fallbacks:** If the device is set up to require stronger device credentials (PIN/pattern), or if biometrics aren’t available/allowed, the flow automatically falls back to the standard Credential Manager authentication method. In these cases, the separate biometric prompt won’t appear in the bottom sheet, and Credential Manager handles fallbacks gracefully for you.

#### Developer Responsibilities
- **Developers no longer need to call `BiometricPrompt` explicitly** for passkey-based authentication when using Credential Manager—the system will handle biometric confirmation automatically when appropriate. For passwords or other flows, traditional handling may still apply.
- You should **ensure you’re using the latest `androidx.credentials` Jetpack library** in your app. Passkeys, passwords, and federated identity can all be managed in a unified, consistent experience for users via the Credential Manager bottom sheet.
- When using passkeys:
  - Provide the relevant `BiometricPromptData` when constructing credential requests.
  - Explicitly set the `allowedAuthenticators` property if you have specific requirements; otherwise, a default is used.
  - The system manages fallbacks and account picker UI.
- **Passkey and password autofill:** If the user bypasses the passkey prompt or if single-tap is not available, Android 15 introduces improved autofill and fallback UI options.

Refer to [this developers' page](https://developer.android.com/identity/sign-in/single-tap-biometric) for a full coverage of this new feature.

<br>

<a id="enhanced-intent-security"></a>
### Precision Deep Linking: Enhanced Intent Resolution

Deep linking is a core component of modern enterprise workflows, but until now, `IntentFilters` were relatively blunt instruments. Android 15 introduces **`UriRelativeFilterGroup`**, a sophisticated way to define granular matching rules for your application’s entry points, significantly improving device reliability.

#### Granular Control: Queries and Fragments
For developers, this means much higher precision. You can now filter intents based on **URL query parameters** and **fragments**. This ensures that complex enterprise URLs—which often contain regional data, session flags, or specific deep-link targets—are handled with surgical accuracy.

#### The Power of Exclusion
Perhaps the most impactful addition for enterprise stability is the ability to define **blocking or exclusion rules** using the `android:allow="false"` attribute. This allows you to explicitly prevent your app from launching for specific URL patterns, reducing "intent noise" and preventing unintended app behavior that could lead to crashes or security gaps.

#### Implementation in AndroidManifest
These rules are defined directly in your manifest, allowing for clear, declarative configuration of your app's entry points. Refer to [this documentation link](https://developer.android.com/about/versions/15/features#expanded-intentfilter) to see an example of the Manifest syntax.

By ensuring your app only responds to exactly the right triggers, you minimize user friction and bolster the overall reliability of your enterprise solutions.

<br>


### Action items for Security & Privacy
**Developer Impact**: Android 15 further restricts when a background process can start an Activity. The `PendingIntent` creator's background launch privileges are no longer passed to the sender. Enterprise apps that use `PendingIntent` extensively (alarm-triggered workflows, geofence responses, push notification actions) must ensure the launch happens from a valid foreground context or uses a full-screen intent with proper permissions. Refer to this [updated documentation](https://developer.android.com/guide/components/activities/background-starts) to learn more a each specific use case and the dependency from the API levels.

**Action Items**:
- Map every code path in your app that starts an Activity from a non-user-interaction context (BroadcastReceiver, Service, AlarmManager callback, geofence callback)
- Convert background Activity launches to high-priority notifications with `fullScreenIntent` where appropriate
- For scan-triggered workflows, ensure your app maintains foreground status (via foreground service) when expecting scans
- Test DataWedge integration thoroughly — register a BroadcastReceiver for scan intents and verify the Activity launch still works
- Implement the `SYSTEM_ALERT_WINDOW` permission as a fallback for critical launches if needed (though this requires MDM-managed permission grants)


<br>

---

<br>
 
## Enhancing User Experience & Multitasking

This section details the features that improve the user-facing experience, particularly on the large-screen devices common in enterprise deployments. These changes help create a more intuitive and productive user environment.


<a id="partial-screen-sharing"></a>
### Focused Collaboration: Partial Screen Sharing

Screen sharing is essential for remote IT support, training, and client presentations. However, sharing an entire device screen is a massive privacy liability in a corporate setting. Android 15 addresses this by standardizing **Partial Screen Sharing** (a feature first introduced in Android 14 QPR2), allowing users to share or record just a single app window.

#### Zero-Leak Presentations & Support
By restricting the capture to a specific app, the OS automatically excludes the status bar, navigation bar, and—most importantly—incoming notifications. This means there is zero risk of accidentally exposing a sensitive email, internal chat, or background app during a presentation. It also boosts productivity, allowing a user to safely multitask on their device while the audience only sees the intended application.

#### Out-of-the-Box Support & Developer Control
The best part for developers is that if your app already utilizes the standard `MediaProjection` APIs, partial screen sharing works automatically. However, to deliver a truly polished enterprise experience, Android provides powerful callbacks to handle dynamic window states:

*   `onCapturedContentResize()`: If the user resizes the shared app (for example, entering split-screen mode), this callback allows your host app to dynamically adjust the output projection to match.
*   `onCapturedContentVisibilityChanged()`: This ingenious callback tells you if the shared app gets completely covered by another window. You can use this to temporarily hide the broadcast or show a pause screen, saving bandwidth and maintaining a professional feed.

By leveraging these callbacks, you can ensure your collaboration and support tools offer a secure, responsive, and privacy-first sharing experience.

---


<a id="large-screen-multitasking"></a>
### Empowering Productivity: Advanced Large Screen Multitasking

Tablets and large-screen devices are the workhorses of the modern enterprise. Whether deployed in field service, retail point-of-sale, or warehouse management, users rely on them for complex, data-heavy tasks. Android 15 supercharges this productivity by introducing powerful new multitasking capabilities that transform how users interact with their workspaces.

#### New Tools for Complex Workflows
Android 15 gives users unprecedented, PC-like control over their devices. The taskbar can now be pinned permanently to the screen, enabling lightning-fast app switching without breaking focus. Even more impactful for enterprise workflows, users can now save their favorite split-screen app combinations. Imagine a technician launching a diagnostic application alongside a digital service manual with a single tap—this is a massive win for efficiency. 

#### The Developer Mandate: True Adaptability
These user-facing features come with a clear mandate for developers: your apps **must** be truly adaptive. 

With users actively splitting screens, pinning taskbars, and resizing windows, rigid, single-orientation layouts will immediately break the user experience and hinder productivity. If your UI doesn't seamlessly transition between full-screen, split-screen, and windowed modes, it will frustrate your users.

To thrive in the Android 15 ecosystem, enterprise developers need to fully embrace responsive design principles. It is highly recommended to leverage tools like the Material 3 adaptive library to build fluid interfaces. Ensuring your app gracefully handles dynamic screen real estate is no longer just a design recommendation; it is a strict baseline requirement for delivering a professional, enterprise-grade application.

---


<a id="edge-to-edge-ui-changes"></a>
### Mandatory Edge-to-Edge UI: Updating Your App's Chrome

In Android 15, edge-to-edge layouts are no longer optional—they are enforced by default for apps targeting API 35. This means your app will draw underneath the system status bar and navigation bar. While this creates a more immersive experience, it represents a breaking visual change that requires immediate attention to prevent your UI from being obscured.

#### The Core Changes
*   **System Bars are Transparent:** Both the gesture navigation bar and the status bar are transparent by default. Content will draw behind them unless you explicitly handle Window Insets.
*   **Deprecated APIs:** Methods like `setNavigationBarColor` and `setStatusBarColor` are deprecated and largely ignored in Android 15. The system dictates the transparency.
*   **Display Cutouts:** Non-floating windows are forced into `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS`, removing the black bars around camera cutouts.

#### Impact on Existing Apps

**If you are already edge-to-edge:**
You are mostly safe. However, verify your splash screens. If you use `NEVER` for display cutouts, your app might crash on launch. Update your core splashscreen dependency or adjust your window attributes.

**If you are NOT edge-to-edge (Most Apps):**
You must take action, or your top and bottom UI elements (like FABs or lists) will be hidden behind system bars.
*   **Material 3 (Compose):** You are mostly covered; components like `TopAppBar` handle insets automatically.
*   **Material 2 (Compose):** Material 2 (Compose): You must manually apply insets, typically using WindowInsets from androidx.compose.foundation.layout or the Accompanist insets library.
*   **Views:** Standard Material Views generally handle insets, but custom layouts, `RecyclerViews`, and `BottomSheets` require manual padding adjustments using `ViewCompat.setOnApplyWindowInsetsListener`.

Testing on an Android 15 emulator is critical to identify and fix these visual regressions before release.
Also, this is a good [starting point](https://developer.android.com/about/versions/15/behavior-changes-15#edge-to-edge) for a deep dive into these new UI changes.

Edge-to-edge enforcement is the Android 15 change that most affected my apps, and it affects the UX since the moment the app comes up. So, it's worth reviewing all you app's screens.
As a real-world example, here is what happened to my companion app. I red-circled the content that appeared in Android 15 behind the system bars.

<img width="499" height="193" alt="image" src="https://github.com/user-attachments/assets/7aa57805-21dc-4c2d-aa0c-a0d61303f8ac" />

After a few lines of cosmetics applied, e.g.

<img width="829" height="154" alt="image" src="https://github.com/user-attachments/assets/a79777e2-5f00-447a-bc0b-e528fae0f047" />

appreciate the content is now hidden behind the bars

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/a8e03283-3d9e-4573-b209-f4b65c634883" />

---

### Action items for Enhancing User Experience & Multitasking
- If you build or integrate remote support tools, adopt the MediaProjection single-app sharing mode
- Adopt WindowInsetsCompat and ViewCompat.setOnApplyWindowInsetsListener() in all Activities
- Audit every screen for content clipping, especially: toolbars, FABs, bottom navigation, scan result overlays, and status indicators
- Test on each Zebra device form factor you support (handheld vs. tablet vs. vehicle-mounted) — edge-to-edge rendering differs significantly across screen sizes
- For kiosk/lock-task apps, test with Zebra's Enterprise Home Screen and MX lockdown configurations to ensure system bar behavior is correct
- Use enableEdgeToEdge() from the AndroidX Activity library as the standard entry point
- Search your codebase for onBackPressed() overrides and migrate each to OnBackPressedCallback
- Enable predictive back in your manifest (`android:enableOnBackInvokedCallback="true"`) and test every workflow
- Remove `android:resizeableActivity="false"` from your manifest and test multi-window behavior
- Ensure your app handles configuration changes (screen size, orientation) without data loss — use ViewModel or SavedStateHandle
- Test on Zebra tablets in split-screen mode with your most common app-pairing scenarios


<br>

---

<br>

## Optimizing Performance & Background Behavior


<a id="foreground-service-restrictions-at-boot"></a>
### Guaranteeing Zero Downtime: Smarter Boot and Background Behaviors

For frontline workers, device reliability is non-negotiable. A device must boot quickly, perform predictably, and maintain battery life throughout an entire shift. Android 15 introduces smarter restrictions on Foreground Services (FGS) to eliminate performance bottlenecks and ensure this "zero downtime" experience.

#### Eliminating "Boot Storms"
Historically, multiple apps attempting to launch heavy services immediately after a reboot could cause device slowdowns and battery spikes. To protect system stability, Android 15 prevents BOOT_COMPLETED receivers from launching several resource-intensive FGS types, including (but not limited to) dataSync, camera, mediaPlayback, mediaProcessing, location, microphone, phoneCall, and connectedDevice. 

Attempting this will now trigger a `ForegroundServiceStartNotAllowedException`. This change is a massive win for enterprise device health, reserving critical CPU resources for immediate, user-facing tasks upon boot. Developers are encouraged to use `WorkManager` to intelligently schedule non-urgent background tasks.


<a id="direct-boot"></a>
#### Direct boot in Android 15
The previous paragraph suggested I should also dust off a topic [I've already covered for Android 13](https://developer.zebra.com/blog/androidtm-13-security-overview-direct-boot-fbe-and-more): Direct Boot.

Android Direct Boot is a mode that allows specific applications and services to run on an Android device after it has been powered on but before the user has unlocked it. This is crucial for ensuring that important apps remain functional upon planned and unexpected reboots. 

And while the direct boot concept [didn't change](https://developer.android.com/privacy-and-security/direct-boot) per se, Android requirements did.
So, let's see how to manage the direct boot in Android 15 and combine a FGS start at boot time. What type of FGS can be run at boot? What device resources are available before a user unlocks it?

[This module](https://github.com/NDZL/MSFT-ZFINDIT/tree/master/a15-directboot) exercises the direct boot and FGS startup at boot time in Android 15.

It's worth to review to code directly:

- at line 63 of the `DirectBootActivity.kt` a foreground service `DirectBootForegroundService` is set to start at boot

- The service has been declared in the manifest with specific attributes

  <img width="527" height="87" alt="image" src="https://github.com/user-attachments/assets/f48bc6df-3f88-4f85-9cfa-90aee0beec76" />

  - it is a _directBootAware_ service
  - and its _foreground type_ is [`specialUse`](https://developer.android.com/develop/background-work/services/fgs/service-types#special-use)

Another piece is then needed: a `BootReceiver.kt`.
- As an Intent receiver, it must be declared in the manifest too
  
  <img width="622" height="218" alt="image" src="https://github.com/user-attachments/assets/c79eba5b-3d18-4cf3-a253-579eb92a2730" />

  - again this is also _directBootAware_
  - it's _exported_ since it needs to be referenced by the OS
  - but overall, it defines the actions to filter: `LOCKED_BOOT_COMPLETED` (Fires BEFORE user enters PIN/password) and `BOOT_COMPLETED` (Fires AFTER user enters PIN/password)

After a device boot or a simple reboot, the magic happens at line 45 of the `BootReceiver.kt`. If the device had been secured with a PIN or a Password, the _Device Encrypted_ (DE) storage is available to apps.

Line 78 of the `DirectBootForegroundService.kt` is then executed, showing what can be achieved in such a restricted context:
- DE Shared Preferences get correctly saved
- Same for a DE text file
- and for a DE database
- but everything related to the _Credential Encrypted Storage_ (CE) fails to work. This set includes Contacts Providers, Calendar Providers, and Mediastore.

[USER_SERVICE and User Manager](https://developer.android.com/reference/android/os/UserManager), [CONNECTIVITY_SERVICE and Connectivity Manager](https://developer.android.com/reference/android/net/ConnectivityManager), [ALARM_SERVICE and Alarm Manager](https://developer.android.com/reference/android/app/AlarmManager), [Settings.Global](https://developer.android.com/reference/android/provider/Settings.Global), [Settings.Secure](https://developer.android.com/reference/android/provider/Settings.Secure), and [System Clock](https://developer.android.com/reference/android/os/SystemClock) are instead all available before the user unlocks the device.

Here is a logcat sample from the service started at boot with the locked device.

<img width="804" height="621" alt="image" src="https://github.com/user-attachments/assets/e77e1619-5435-4f17-97d9-a3c3c9b0f23e" />

Feel free to run my code and discover what happens once you unlock the device!
  
#### Tying Resources to User Awareness
Android 15 also tackles hidden battery drain by narrowing background start exemptions. Previously, simply holding the `SYSTEM_ALERT_WINDOW` permission allowed an app to launch an FGS from the background. Now, your app must possess the permission *and* have an actively visible `TYPE_APPLICATION_OVERLAY` window. By linking heavy background processes to explicit user visibility, Android ensures that device performance remains predictable and battery life is preserved.

#### Proactive Testing for Enterprise Reliability
You can validate your app's behavior on Android 15 today using these ADB compatibility flags:
*   `adb shell am compat enable FGS_BOOT_COMPLETED_RESTRICTIONS <package-name>`
*   `adb shell am compat enable FGS_SAW_RESTRICTIONS <package-name>`

Embracing these changes isn't just about compliance; it's about engineering a highly stable, battery-efficient application that enterprise users can rely on without fail.

---

<a id="new-mediaprocessing-fgs"></a>
### Efficiently Handling Heavy Lifting: The `mediaProcessing` Foreground Service

Enterprise applications often need to perform resource-intensive operations on large files, such as transcoding a training video or converting a large dataset. Performing this work efficiently without draining the battery is critical for device stability. Android 15 introduces the new **`mediaProcessing`** foreground service (FGS) type, a specialized tool designed specifically for these long-running tasks.

#### A Dedicated Tool for a Specific Job
The `mediaProcessing` FGS gives the Android system better visibility into your app's workload, allowing it to manage resources more intelligently. This is your go-to solution for operations that need to continue even when the user navigates away from your app.

#### Understanding the Rules
To ensure fair resource usage, this new FGS comes with clear boundaries:
*   **6-Hour Time Limit:** Your app’s `mediaProcessing` services have a cumulative runtime of 6 hours within any 24-hour period.
*   **User Interaction Resets the Clock:** Critically, if a user brings your app to the foreground, this 6-hour timer is completely reset, giving you a fresh window for background work.
*   **Graceful Timeouts:** When the time limit is reached, the system calls Service.onTimeout(int startId) (introduced in Android 14 and now extended to mediaProcessing in Android 15). Failure to stop the service promptly will result in the system throwing a RemoteServiceException, which can surface as an ANR and crash the application.

For tasks that are deferrable and don't require immediate execution, `WorkManager` remains the recommended API.

#### Proactive Testing
You can test this behavior today, even if your app doesn't target Android 15. Use the following ADB command to enable the timeouts on a test device and ensure your app handles them correctly: refer to this dedicated page from the [Android documentation](https://developer.android.com/develop/background-work/services/fgs/timeout) to learn how timeouts work.

By using the right tool for the job, you can ensure your heavy processing tasks are completed reliably without compromising the overall performance and battery life of the enterprise device.

---

### Action items and tips for Optimizing Performance & Background Behavior
**Enterprise Context**: Zebra devices in warehouse and field service are used for full 8–12 hour shifts. Battery life is a top operational concern — if devices die before the shift ends, workers are idle. Android 15's more aggressive background process management can actually help by killing wasteful background apps, but it can hurt if it kills your enterprise app's background components.

**Developer Impact**: Enterprise apps must be more deliberate about what runs in the background. The system will more aggressively stop unused background processes and restrict cached apps. Apps that maintain persistent connections (to middleware, to printers, to MQTT brokers for push work orders) may find connections dropped more aggressively.

- Request battery optimization exemption (REQUEST_IGNORE_BATTERY_OPTIMIZATIONS) for critical enterprise apps — or configure via EMM policy
- Use WorkManager for periodic work instead of keeping services alive
- For persistent connections (MQTT, WebSocket to WMS), use Firebase Cloud Messaging (FCM) high-priority messages to wake the app, rather than maintaining an always-on connection
- Monitor ActivityManager.isBackgroundRestricted() and warn users/IT admins if the app is being restricted
- Configure Zebra's battery optimization settings via MX to whitelist your enterprise apps

<br>

---

<br>

## Testing Strategy and Migration Timeline


### Suggested Testing Strategy

| Test Area | What to Test | Benefits for the Enterprise |
|-----------|-------------|--------------------------|
| Foreground services | All service types declared correctly, time limits respected | Scanning/tracking won't stop mid-shift |
| Edge-to-edge | Every screen, every device form factor | All UI elements visible, usable workflows |
| Background activity launch | Scan-triggered activities, notification actions, geofence responses | Ensures no work items are missed, and scan workflows  capture all data|
| Permissions | Auto-revocation, one-time grants, exact alarm permission | Camera/location are always available to apps |
| Native libraries | 16KB page alignment | App runs smoothly on launch. Apps can be submitted to Play Store |
| Notifications | Volume testing, cooldown behavior | Workers receive assigned tasks as planend |
| Multi-window | Split-screen on tablets, foldables | Apps UI renders perfectly on tablets like ET401 series or on Workstation Connect |

<a id="migration-actions"></a>
### Suggested Migration Timeline

1. **Immediate (Pre-device-refresh)**: Fix 16KB page alignment in native libraries, audit foreground service types, fix `onBackPressed()` deprecation
2. **Short-term (Before targeting SDK 35)**: Implement edge-to-edge, migrate background activity launches, update notification strategy
3. **Medium-term (Leverage new capabilities)**: Adopt screen recording detection for compliance, implement ApplicationStartInfo telemetry, optimize battery with new JobScheduler capabilities
4. **Ongoing**: Test every Zebra BSP update for behavioral changes, maintain CI/CD testing on Android 15 device targets

<br>

---

<br>


Of course, Nik! Announcing a new tool before its release is a great way to build excitement.

Here is a revised version of your blog post paragraph. It shifts the focus from immediate availability to an upcoming launch, and removes the direct link while keeping the enticing visuals. I've also made sure to maintain that positive frame you like, highlighting the benefits for enterprise developers.

---

Of course, Nik. Here’s a more concise version of those sections, focusing on a quick list of what's included and which platforms are supported.

---

### Get Ready for the Android Migration Framework

The transition to Android 15 offers developers a valuable opportunity to enhance the quality and performance of their enterprise applications. By aligning with the latest platform standards, we can deliver more robust, secure, and efficient solutions that ensure device reliability and zero downtime.

To support this process, **we are excited to announce that an Android Migration Guide Pack will be available soon**. This developer pack is designed to streamline the adoption of these beneficial changes by providing context-aware guidance for AI coding tools. As an open migration framework, it is a community-driven project that is continuously evolving. We encourage developers to contribute their expertise, helping to ensure the framework remains a relevant and powerful resource for adapting to the latest platform advancements and for focusing on leveraging these updates to deliver superior application performance.

#### What Will Be Included

The developer pack will provide a set of migration tasks, AI-specific prompts, and execution scripts to guide you through the process.

#### Targeted AI Platforms

Our framework is designed to work with leading AI coding assistants, including Google Gemini, Anthropic Claude, GitHub Copilot, and OpenAI ChatGPT.

#### Put it to the test!

Here is an example of how Claude Code performed the script on Android Studio

<img width="623" height="214" alt="image" src="https://github.com/user-attachments/assets/d3a923d3-804e-47a5-b3e9-7b5b95a2ba7a" />

Stay tuned for the official release and get ready to accelerate your migration with the power of AI!

---

<small>v2</small>

<br>

### Thanks for reading through this, and ```Happy Coding!```

Nicola dzl.

