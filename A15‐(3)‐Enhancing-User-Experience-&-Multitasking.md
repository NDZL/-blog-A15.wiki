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

