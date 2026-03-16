## [next-generation-security--privacy-controls](#next-generation-security--privacy-controls)

### PRIVATE SPACE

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


I'll check the accuracy of this section against the Android 15 documentation in `GOOGLE-A15FEATURES.txt` and the broader context of my previous posts.Good catch, Nik — let me review the paragraph carefully against what I know from the A14 blog, the `GOOGLE-A15FEATURES.txt`, and the `NDZL-A14migration.txt` context. Here is my detailed review with corrections and rationale:

---

## Review of the "Safer Intents" Section

### ✅ What's Correct

- The two core rules are accurately described: exact component matching and the requirement for an action to match any intent-filter.
- The general framing and developer-facing tone is consistent with the A14 blog style.
- The `if (BuildConfig.DEBUG)` guard is good practice and correct.
- `penaltyLog()` is the right penalty to suggest for initial diagnostics.

---

### ❌ Issues Found — Corrections Required

#### 1. `StrictMode.detectUnsafeIntentLaunch()` is a `VmPolicy` flag — but it should be on `ThreadPolicy` or clarified

`detectUnsafeIntentLaunch()` was introduced in **API level 31 (Android 12)** and it belongs to `StrictMode.VmPolicy`, which is what the code shows — so the code is structurally correct. However, the **prose says**:

> *"By enabling a new `VmPolicy` flag..."*

This is accurate for the API, but the explanation earlier says:

> *"We most commonly use it to detect accidental disk or network access on the main thread"*

Disk/network-on-main-thread detection belongs to **`ThreadPolicy`**, not `VmPolicy`. `VmPolicy` is for process-wide violations (e.g., leaked closables, cleartext traffic). Mixing the two in the same paragraph without distinguishing them is **technically misleading**. A reader might assume `detectUnsafeIntentLaunch()` is a new addition in Android 15, when in fact it was introduced in Android 12. The correction needed is to either separate the two policies clearly, or not conflate thread-based violations with VM-based ones.

#### 2. `detectUnsafeIntentLaunch()` is **NOT new to Android 15**

The section says:

> *"Android 15 extends this invaluable tool to `Intents`. By enabling a **new** `VmPolicy` flag..."*

This is **incorrect**. `detectUnsafeIntentLaunch()` was introduced in **Android 12 (API 31)**, not Android 15. What Android 15 adds is the **behavioral enforcement** (the rules become mandatory for apps targeting API 35+). The `StrictMode` flag helps you *find violations ahead of time*, but it is not new. This needs to be corrected to avoid misleading developers.

#### 3. The ANR reference is slightly off-topic and could be cut

The ANR reference is accurate in general Android context, but it relates to `ThreadPolicy` (main thread I/O), not `VmPolicy`. Since `detectUnsafeIntentLaunch()` is a `VmPolicy` concern, this parenthetical is tangential and potentially confusing. I'd recommend trimming it.

#### 4. The code snippet calls `super.onCreate()` — minor style note

In `Application.onCreate()`, calling `super.onCreate()` is correct, but it's worth noting the placement: `StrictMode` should ideally be set **before** any other initialization to catch violations from the earliest possible point. The code is fine as-is but could add a comment to that effect.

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


