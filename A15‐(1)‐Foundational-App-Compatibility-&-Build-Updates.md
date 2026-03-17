## Foundational App Compatibility & Build Updates


This section covers the most critical, non-negotiable changes that will require immediate attention from developers to ensure their applications can be installed and run correctly on Android 15 devices.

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

---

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

---

#### Action Items Recap for Foundational App Compatibility & Build Updates
- Audit your current targetSdkVersion and catalog every behavioral change between your current target and SDK 35
- Inventory all APKs in your enterprise app catalog and check targetSdkVersion — anything below 24 needs immediate remediation
- Test on Android 15 Zebra BSP (when available) before bumping targetSdkVersion — run with targetSdkVersion 34 on Android 15 first to identify platform-level changes, then bump to 35 to identify target-gated changes
- Rebuild all NDK components with `-Wl,-z,max-page-size=16384`
- Contact third-party SDK vendors (including Zebra EMDK if using native components) to confirm 16KB compatibility
- Adopt WindowInsetsCompat and ViewCompat.setOnApplyWindowInsetsListener() in all Activities
- Audit every screen for content clipping, especially: toolbars, FABs, bottom navigation, scan result overlays, and status indicators
-Test on each Zebra device form factor you support (handheld vs. tablet vs. vehicle-mounted) — edge-to-edge rendering differs significantly across screen sizes
- For kiosk/lock-task apps, test with Zebra's Enterprise Home Screen and MX lockdown configurations to ensure system bar behavior is correct
- Use enableEdgeToEdge() from the AndroidX Activity library as the standard entry point
- Search your codebase for onBackPressed() overrides and migrate each to OnBackPressedCallback
- Enable predictive back in your manifest (android:enableOnBackInvokedCallback="true") and test every workflow
