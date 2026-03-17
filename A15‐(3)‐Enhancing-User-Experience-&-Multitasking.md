
This section details the features that improve the user-facing experience, particularly on the large-screen devices common in enterprise deployments. These changes help create a more intuitive and productive user environment.

### **Focused Collaboration: Partial Screen Sharing**

Screen sharing is essential for remote IT support, training, and client presentations. However, sharing an entire device screen is a massive privacy liability in a corporate setting. Android 15 addresses this by standardizing **Partial Screen Sharing** (a feature first introduced in Android 14 QPR2), allowing users to share or record just a single app window.

#### **Zero-Leak Presentations & Support**
By restricting the capture to a specific app, the OS automatically excludes the status bar, navigation bar, and—most importantly—incoming notifications. This means there is zero risk of accidentally exposing a sensitive email, internal chat, or background app during a presentation. It also boosts productivity, allowing a user to safely multitask on their device while the audience only sees the intended application.

#### **Out-of-the-Box Support & Developer Control**
The best part for developers is that if your app already utilizes the standard `MediaProjection` APIs, partial screen sharing works automatically. However, to deliver a truly polished enterprise experience, Android provides powerful callbacks to handle dynamic window states:

*   `onCapturedContentResize()`: If the user resizes the shared app (for example, entering split-screen mode), this callback allows your host app to dynamically adjust the output projection to match.
*   `onCapturedContentVisibilityChanged()`: This ingenious callback tells you if the shared app gets completely covered by another window. You can use this to temporarily hide the broadcast or show a pause screen, saving bandwidth and maintaining a professional feed.

By leveraging these callbacks, you can ensure your collaboration and support tools offer a secure, responsive, and privacy-first sharing experience.

---

### **Always-On Transparency: Media Projection Status Indicator**

In an enterprise setting, unawareness is a security risk. Whether it's a forgotten screen-sharing session after a remote support call or a recording left running, exposing a device's screen unintentionally can lead to serious data leaks. Android 15 QPR1 addresses this directly by introducing a highly visible, system-level indicator for all media projection activities.

#### **The "On-Air" Sign for Your Device**

When an app initiates screen sharing, casting, or recording, Android 15 now displays a prominent, persistent chip directly in the status bar. This acts as a clear, unmissable "on-air" sign, guaranteeing that the user is continuously aware that their screen is being captured or broadcast.

Crucially, this indicator isn't just for awareness; it's a direct control mechanism. Users can tap the chip at any time to immediately terminate the projection session, giving them instant authority over their privacy without needing to navigate back into the broadcasting application.

#### **Automatic Safeguards: Lock Screen Termination**

Furthermore, Android 15 QPR1 also introduces a smart, automatic safeguard: if a user locks their device screen, any ongoing media projection is instantly and automatically stopped. This simple but powerful behavior change prevents accidental, long-running broadcasts if a user walks away from their desk or slips their phone into their pocket after a meeting.

For enterprise developers building collaboration or remote management tools, these OS-level changes provide built-in peace of mind. It ensures that your applications operate within a framework of user transparency and automatic security fallbacks, reducing the risk of accidental data exposure across your device fleet.

---

### **Empowering Productivity: Advanced Large Screen Multitasking**

Tablets and large-screen devices are the workhorses of the modern enterprise. Whether deployed in field service, retail point-of-sale, or warehouse management, users rely on them for complex, data-heavy tasks. Android 15 supercharges this productivity by introducing powerful new multitasking capabilities that transform how users interact with their workspaces.

#### **New Tools for Complex Workflows**
Android 15 gives users unprecedented, PC-like control over their devices. The taskbar can now be pinned permanently to the screen, enabling lightning-fast app switching without breaking focus. Even more impactful for enterprise workflows, users can now save their favorite split-screen app combinations. Imagine a technician launching a diagnostic application alongside a digital service manual with a single tap—this is a massive win for efficiency. 

#### **The Developer Mandate: True Adaptability**
These user-facing features come with a clear mandate for developers: your apps **must** be truly adaptive. 

With users actively splitting screens, pinning taskbars, and resizing windows, rigid, single-orientation layouts will immediately break the user experience and hinder productivity. If your UI doesn't seamlessly transition between full-screen, split-screen, and windowed modes, it will frustrate your users.

To thrive in the Android 15 ecosystem, enterprise developers need to fully embrace responsive design principles. It is highly recommended to leverage tools like the Material 3 adaptive library to build fluid interfaces. Ensuring your app gracefully handles dynamic screen real estate is no longer just a design recommendation; it is a strict baseline requirement for delivering a professional, enterprise-grade application.

---

### **Mandatory Edge-to-Edge UI: Updating Your App's Chrome**

In Android 15, edge-to-edge layouts are no longer optional—they are enforced by default for apps targeting API 35. This means your app will draw underneath the system status bar and navigation bar. While this creates a more immersive experience, it represents a breaking visual change that requires immediate attention to prevent your UI from being obscured.

#### **The Core Changes**
*   **System Bars are Transparent:** Both the gesture navigation bar and the status bar are transparent by default. Content will draw behind them unless you explicitly handle Window Insets.
*   **Deprecated APIs:** Methods like `setNavigationBarColor` and `setStatusBarColor` are deprecated and largely ignored in Android 15. The system dictates the transparency.
*   **Display Cutouts:** Non-floating windows are forced into `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS`, removing the black bars around camera cutouts.

#### **Impact on Existing Apps**

**If you are already edge-to-edge:**
You are mostly safe. However, verify your splash screens. If you use `NEVER` for display cutouts, your app might crash on launch. Update your core splashscreen dependency or adjust your window attributes.

**If you are NOT edge-to-edge (Most Apps):**
You must take action, or your top and bottom UI elements (like FABs or lists) will be hidden behind system bars.
*   **Material 3 (Compose):** You are mostly covered; components like `TopAppBar` handle insets automatically.
*   **Material 2 (Compose):** Material 2 (Compose): You must manually apply insets, typically using WindowInsets from androidx.compose.foundation.layout or the Accompanist insets library.
*   **Views:** Standard Material Views generally handle insets, but custom layouts, `RecyclerViews`, and `BottomSheets` require manual padding adjustments using `ViewCompat.setOnApplyWindowInsetsListener`.

Testing on an Android 15 emulator is critical to identify and fix these visual regressions before release.
Also, this is a good [starting point](https://developer.android.com/about/versions/15/behavior-changes-15#edge-to-edge) for a deep dive into these new UI changes.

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
