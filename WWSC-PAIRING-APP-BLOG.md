# Mastering Zebra ZEC500 APIs for Seamless Device Pairing App Configuration

Hey developers! If you're working with Zebra's ZEC500 – that sleek desktop device that lets mobile screens project onto bigger displays – you're in for a treat. The `pairingapp-config` module in the [ZEC500 Developer User Guide Sample App](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp) is packed with APIs to handle set up and configuration like a pro. Let's break down the key APIs, how they work, and why they're game-changers for enterprise apps.

## What is the ZEC500?

Before diving in, a quick refresher: The ZEC500 is Zebra's extended connectivity desktop device. It wirelessly projects your mobile device's screen to a larger external display, perfect for retail, logistics, or any scenario needing hands-free interaction. Pairing and configuring connections is crucial, and Zebra's SDK makes it straightforward via Android services. Find more about ZEC500 [here](https://www.zebra.com/us/en/products/interactive-kiosks/zec500-series.html).

## What is the Pairing app and why should I configure it?

The Wireless Workstation Connect requires an app to establish the connection between a Zebra mobile device and the ZEC500. Such an app [is found here](https://www.zebra.com/us/en/support-downloads/software/mobile-computer-software/wireless-workstation-connect.html?downloadId=a773e381-08bd-4062-9265-ceedaaca50e8). At the time of writing this piece (March 2026), version 2.0 is available.

<img width="1035" height="317" alt="image" src="https://github.com/user-attachments/assets/0b0b8cba-3993-4f7e-b085-90eb420d44f6" />

All its visible components are configurable from an Administrator perspective to restrict the end user actions:
- Availability of the Tap to Connect workflow
- Availability of the Scan to Connect workflow
- Availability of the Available Devices service

and with regard to the Settings,
- Auto Disconnect visibility and state
- Auto Connection visibility and state
- Proximity Distance visibility and range

Through the APIs you can set a specific configuration; however, your app cannot actually start the connection: for that, a user interaction is still required.


## The pairingapp-config Module: Your Configuration Hub

This Android library module wraps pairing logic into reusable components. It's structured as a standard Gradle module with Kotlin/Java code, assets for config files, and minimal dependencies. The APIs focus on two main approaches: AIDL-based service binding and Secure Storage Manager (SSM) for file transfers.

---

### 1. AIDL-Based Configuration API (PairingAppAIDLActivity)

For direct service interaction, use the AIDL (Android Interface Definition Language) approach. This binds to Zebra's Value Add (ZVA) service, loads JSON configs from assets, and applies them.

#### How It Works:
- **Allow you applicationID to use the AIDL interface**: ask an Administrator to generate a Stagenow or OEMConfig configuration to properly enable your app to call the required service (details below)
- **Bind to Service**: On activity start, bind to `com.zebra.wirelessconnect.DeviceManagementService` via AIDL.
- **Load Config**: Pull JSON from assets (e.g., `wwsc_sample_config.json`).
- **Apply Changes**: Call `processZVARequest(jsonData)` on the bound service.

#### The Administrator task
When operating with Stagenow, arrange a profile like this
- Pick the Access manager 
- Select 'Allow caller to call service'
  <img width="394" height="582" alt="image" src="https://github.com/user-attachments/assets/3586ddf3-f436-42a0-8ebb-49b28b979cbf" />
- The Service Identifier must be `delegation-zebra-wirelessconnect-api-access-configuration-service`
- The Caller Package Name is your applicationID (from the build.gradle file)
- The Signature can be generated via the [Zebra SigTool](https://techdocs.zebra.com/sigtools/) or you can try [my online service](https://cxnt48.com/apksig)
- Generate the staging barcode or similar setting through OEMConfig and apply it.

If you fail the above steps, a later attempt to bind the service results in a error message like this

<img width="373" height="212" alt="image" src="https://github.com/user-attachments/assets/0f9136ff-e089-498a-9e25-a8f28dc0b0f7" />


#### Key Code Snippet:
```java
// Bind to ZVA service
Intent intent = new Intent("com.zebra.wirelessconnect");
intent.setClassName("com.zebra.wirelessconnect", "com.zebra.wirelessconnect.DeviceManagementService");
bindService(intent, this, BIND_AUTO_CREATE);

// Load and process JSON
String jsonData = loadJSONFromAsset("wwsc_sample_config.json");
String response = iServiceBinder.processZVARequest(jsonData);
```

If everything was configured the right way, a successful service binding returns

<img width="233" height="130" alt="image" src="https://github.com/user-attachments/assets/8e96190f-ad7b-4d29-af24-7f465b76063c" />

At that point the AIDL method `processZVARequest` can be invoked passing the configuration JSON files.

#### Use Cases:
- Status icon toggles (enable/disable settings UI).
- App behavior resets (restore defaults).

This is ideal for runtime config without file system access.

---

### 2. SSM-Based Secure File Transfer API (PairingAppSSMActivity)

For secure, file-based config, leverage Zebra's Secure Storage Manager (SSM). This copies JSON files to external storage and pushes them securely to Wireless Workstation Connect Pairing app.

#### How It Works:
- **Copy Assets**: Move JSON files from assets to external storage.
- **Grant Permissions**: Use FileProvider and grant URI permissions to SSM.
- **Insert via ContentResolver**: Insert the file into SSM's content provider, targeting `com.zebra.workstationconnect`.

#### Key Code Snippet:
```kotlin
// Copy file to external storage
val extJsonPath = copyAssetFileToExternalStorage("wwsc_sample_config.json")?.absolutePath

// Send via SSM
val contentUri = FileProvider.getUriForFile(this, packageName + ".provider", File(extJsonPath))
grantUriPermission("com.zebra.securestoragemanager", contentUri, Intent.FLAG_GRANT_READ_URI_PERMISSION)

val values = ContentValues().apply {
    put("target_app_package", "{\"pkgs_sigs\": [{\"pkg\":\"com.zebra.workstationconnect\",\"sig\":\"\"}]}")
    put("data_name", contentUri.toString())
    put("data_value", "com.zebra.wirelessconnect/wireless_connect_config.txt")
}
contentResolver.insert(Uri.parse("content://com.zebra.securestoragemanager.securecontentprovider/files/$packageName"), values)
```

#### Use Cases:
- Bulk config updates.
- Secure sharing between apps.

Perfect for MDM (Mobile Device Management) scenarios.

---

## JSON Configuration Schema

Both APIs use JSON configs following Android Enterprise managed configuration format:

```json
{
  "kind": "androidenterprise#managedConfiguration",
  "productId": "com.zebra.oemconfig.common",
  "managedProperty": [
    {
      "key": "tapConnect",
      "valueString": "0"  // 0=disabled, 1=enabled
    },
    {
      "key": "scanConnect",
      "valueString": "1"  // Enable scan-to-connect
    },
    {
      "key": "proximityConnection",
      "valueString": "2"  // Connection mode
    },
    {
      "key": "proximityConnectionRange",
      "valueString": "12"  // Range in meters
    }
    // More properties like autoConnect, showAvailDevices...
  ]
}
```

Sample configs include:
- `wwsc_sample_config.json`: Custom settings (e.g., scanConnect enabled, tapConnect disabled).
- `wwsc_reset_config.json`: Defaults (most features enabled).

Modify these to fit your app's needs!

Here is how the Pairing App UI elements match the JSON items

<img width="1002" height="756" alt="image" src="https://github.com/user-attachments/assets/c681688a-9021-4747-87ce-6bc24c706472" />

### Special restrictions

Administrators also have the ability to limit the end user action on the UI by enabling the _Reduced Settings_ interface and preventing the Gear Icon to being accessible. The following lines provide additional information about such features.


#### The Gear Icon

Administrators control user access to app settings by configuring the gear icon's visibility. By deciding
whether to display the gear icon, you directly manage how users access and modify application settings,
ensuring these actions align with your organization’s security policies and operational guidelines.

Allowed values are
- 1 = Show - users have the ability to use the Gear Icon setting
- 0 = Hide - users' visibility of the Gear Icon setting is restricted

This is how the main UI screen appears when the Gear Icon is disabled

```
    {
      "key": "settingsIcon",
      "valueString": "0"
    }
```

<img width="295" height="240" alt="image" src="https://github.com/user-attachments/assets/b4e0a6b2-da83-40e2-8cee-22160ca7b624" />


#### Reduced Settings

Administrators can manage device configurations by choosing which preference settings users are
permitted to change. The Reduced Settings feature allows you to tailor user access to specific settings,
ensuring compliance with organizational policies while providing users with the necessary flexibility.

Allowed configurations for this feature include
- 0 = Disable All: all settings inside the Gear Icon menu are _read only_
- 1 = Control All: any settings available for configuration by an end user
- 2 = Control Slider only: only the BT proximity range is selectable

Here is a screenshot from a menu where the 'Control Slider only' was set

```
    {
      "key": "proximityConnection",
      "valueString": "2"
    }
```

<img width="253" height="509" alt="image" src="https://github.com/user-attachments/assets/6ac76257-dbd8-4bc1-b21e-b3ca52aec762" />

Appreciate how the Auto Disconnect and Auto Connect Settings hold specific values (set through respective APIs) but are grayed out and not editable by the end user.

On the converse, the Proximity Distance slider is fully enabled and can be changed by an end user.

---

## Configuration JSON Full Reference

For your convenience, I'm giving you the full list of JSON Settings that can be applied with the methods explained above.

A complete documentation of such parameters can be found [in this document](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/wwc-ag-en.pdf)

```
{
"kind": "androidenterprise#managedConfiguration",
"productId": "com.zebra.oemconfig.common",
"managedProperty": [
{
"key": "tapConnect",
"valueString": "1"
}
,
{
"key": "scanConnect",
"valueString": "1"
}
,
{
"key": "showAvailDevices",
"valueString": "1"
}
,
{
"key": "settingsIcon",
"valueString": "1"
}
,
{
"key": "proximityConnection",
"valueString": "1"
}
,
{
"key": "autoDisconnect",
"valueString": "1"
}
,
{
"key": "autoConnect",
"valueString": "1"
}
,
{
"key": "proximityConnectionRange",
"valueString": "4"
}
]
}

```


---

## Integration Tips

- **Permissions**: Ensure `android.permission.BIND_SERVICE` and storage permissions in `AndroidManifest.xml`.
- **Dependencies**: Add the module via `implementation project(':pairingapp-config')`.
- **Testing**: Use ADB for APK installs and log monitoring. Test on ZEC500 hardware.
- **Security**: SSM ensures encrypted transfers; use AIDL for quick, in-app changes.
- **Customization**: Extend activities for UI or add error handling.

## Why These APIs Rock

Whether projecting screens in retail kiosks or configuring logistics workflows, these tools ensure reliable, secure configuration of the Pairing app. No more manual configs – automate and scale!

Dive into the [repo](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp) for full code. Happy projecting!


