This final group covers changes to system services and background operations that developers can leverage to build more efficient and battery-friendly applications, contributing to overall device reliability and a "zero downtime" goal.


### **Guaranteeing Zero Downtime: Smarter Boot and Background Behaviors**

For frontline workers, device reliability is non-negotiable. A device must boot quickly, perform predictably, and maintain battery life throughout an entire shift. Android 15 introduces smarter restrictions on Foreground Services (FGS) to eliminate performance bottlenecks and ensure this "zero downtime" experience.

#### **Eliminating "Boot Storms"**
Historically, multiple apps attempting to launch heavy services immediately after a reboot could cause device slowdowns and battery spikes. To protect system stability, Android 15 prevents BOOT_COMPLETED receivers from launching several resource-intensive FGS types, including (but not limited to) dataSync, camera, mediaPlayback, mediaProcessing, location, microphone, phoneCall, and connectedDevice. 

Attempting this will now trigger a `ForegroundServiceStartNotAllowedException`. This change is a massive win for enterprise device health, reserving critical CPU resources for immediate, user-facing tasks upon boot. Developers are encouraged to use `WorkManager` to intelligently schedule non-urgent background tasks.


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
  
#### **Tying Resources to User Awareness**
Android 15 also tackles hidden battery drain by narrowing background start exemptions. Previously, simply holding the `SYSTEM_ALERT_WINDOW` permission allowed an app to launch an FGS from the background. Now, your app must possess the permission *and* have an actively visible `TYPE_APPLICATION_OVERLAY` window. By linking heavy background processes to explicit user visibility, Android ensures that device performance remains predictable and battery life is preserved.

#### **Proactive Testing for Enterprise Reliability**
You can validate your app's behavior on Android 15 today using these ADB compatibility flags:
*   `adb shell am compat enable FGS_BOOT_COMPLETED_RESTRICTIONS <package-name>`
*   `adb shell am compat enable FGS_SAW_RESTRICTIONS <package-name>`

Embracing these changes isn't just about compliance; it's about engineering a highly stable, battery-efficient application that enterprise users can rely on without fail.

---

### **Efficiently Handling Heavy Lifting: The `mediaProcessing` Foreground Service**

Enterprise applications often need to perform resource-intensive operations on large files, such as transcoding a training video or converting a large dataset. Performing this work efficiently without draining the battery is critical for device stability. Android 15 introduces the new **`mediaProcessing`** foreground service (FGS) type, a specialized tool designed specifically for these long-running tasks.

#### **A Dedicated Tool for a Specific Job**
The `mediaProcessing` FGS gives the Android system better visibility into your app's workload, allowing it to manage resources more intelligently. This is your go-to solution for operations that need to continue even when the user navigates away from your app.

#### **Understanding the Rules**
To ensure fair resource usage, this new FGS comes with clear boundaries:
*   **6-Hour Time Limit:** Your app’s `mediaProcessing` services have a cumulative runtime of 6 hours within any 24-hour period.
*   **User Interaction Resets the Clock:** Critically, if a user brings your app to the foreground, this 6-hour timer is completely reset, giving you a fresh window for background work.
*   **Graceful Timeouts:** When the time limit is reached, the system calls Service.onTimeout(int startId) (introduced in Android 14 and now extended to mediaProcessing in Android 15). Failure to stop the service promptly will result in the system throwing a RemoteServiceException, which can surface as an ANR and crash the application.

For tasks that are deferrable and don't require immediate execution, `WorkManager` remains the recommended API.

#### **Proactive Testing**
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

