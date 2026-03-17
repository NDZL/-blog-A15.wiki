## [next-generation-security--privacy-controls](#next-generation-security--privacy-controls)


This group focuses on the significant enhancements Android 15 introduces to protect sensitive enterprise data, secure app interactions, and give users more control, leading to a more robust and trustworthy device ecosystem.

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

---

### Hardening Your App's Communication: A Guide to Safer Intents in Android 15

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

---

### Protecting Your App's Foreground: Background Launch Restrictions in Android 15

The Android platform has been progressively restricting background apps from unexpectedly jumping into the foreground. Android 15 continues this work, closing loopholes that could be exploited to hijack the user experience or elevate privileges.

#### Tighter Control Over `PendingIntent`-Based Privilege Transfer

In Android 14, I covered `setPendingIntentBackgroundActivityStartMode()`, which gave `PendingIntent` *creators* explicit control over whether a receiving app could use that intent to launch a background activity. Android 15 tightens this further from the *sender's* side: an app can no longer automatically transfer its background launch privileges through a `PendingIntent` unless that transfer is explicitly authorized — closing a loophole where a background app could ride the privilege coattails of another app with a visible window.

#### No More "Visible Window" Loophole

Previously, an app with any visible UI element — such as a system alert window or overlay — could exploit that presence to qualify for background activity launches. Android 15 closes this: a visible window alone is no longer sufficient to grant background launch rights. Foreground transitions must now be explicitly authorized.

---

### **Hardening Network Security: Retiring Legacy TLS**

Android 15 is raising the bar for network security by restricting the use of outdated TLS 1.0 and 1.1 protocols. While these versions have been deprecated for years, apps targeting Android 15 will now be disallowed from using them for network connections.

To prepare, developers should audit their backend infrastructure to ensure all services support TLS 1.2 or 1.3. This transition not only hardens your app’s security posture but also contributes to a more secure and reliable enterprise ecosystem. It’s a proactive step toward maintaining the highest standards of data integrity for your users.

An implementation example [is found here](https://developer.android.com/about/versions/15/features#screen-recording-detection).

---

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

---

### **Precision Deep Linking: Enhanced Intent Resolution**

Deep linking is a core component of modern enterprise workflows, but until now, `IntentFilters` were relatively blunt instruments. Android 15 introduces **`UriRelativeFilterGroup`**, a sophisticated way to define granular matching rules for your application’s entry points, significantly improving device reliability.

#### **Granular Control: Queries and Fragments**
For developers, this means much higher precision. You can now filter intents based on **URL query parameters** and **fragments**. This ensures that complex enterprise URLs—which often contain regional data, session flags, or specific deep-link targets—are handled with surgical accuracy.

#### **The Power of Exclusion**
Perhaps the most impactful addition for enterprise stability is the ability to define **blocking or exclusion rules** using the `android:allow="false"` attribute. This allows you to explicitly prevent your app from launching for specific URL patterns, reducing "intent noise" and preventing unintended app behavior that could lead to crashes or security gaps.

#### **Implementation in AndroidManifest**
These rules are defined directly in your manifest, allowing for clear, declarative configuration of your app's entry points. Refer to [this documentation link](https://developer.android.com/about/versions/15/features#expanded-intentfilter) to see an example of the Manifest syntax.

By ensuring your app only responds to exactly the right triggers, you minimize user friction and bolster the overall reliability of your enterprise solutions.

---

### Action items for Security & Privacy
**Developer Impact**: Android 15 further restricts when a background process can start an Activity. The `PendingIntent` creator's background launch privileges are no longer passed to the sender. Enterprise apps that use `PendingIntent` extensively (alarm-triggered workflows, geofence responses, push notification actions) must ensure the launch happens from a valid foreground context or uses a full-screen intent with proper permissions.

**Action Items**:
- Map every code path in your app that starts an Activity from a non-user-interaction context (BroadcastReceiver, Service, AlarmManager callback, geofence callback)
- Convert background Activity launches to high-priority notifications with `fullScreenIntent` where appropriate
- For scan-triggered workflows, ensure your app maintains foreground status (via foreground service) when expecting scans
- Test DataWedge integration thoroughly — register a BroadcastReceiver for scan intents and verify the Activity launch still works
- Implement the `SYSTEM_ALERT_WINDOW` permission as a fallback for critical launches if needed (though this requires MDM-managed permission grants)


