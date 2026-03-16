## [next-generation-security--privacy-controls](#next-generation-security--privacy-controls)

### PRIVATE SPACE

Private Space cannot be created inside the Work Profile. It is a feature that lives under the personal (primary) profile only. This is confirmed by both the [AOSP Private Space documentation](https://support.google.com/work/android/answer/15534296?hl=en#zippy=%2Cwhat-management-sets-can-this-feature-be-used-for) and the [Android 15 Enterprise FAQs](https://support.google.com/work/android/answer/15534296?hl=en).

For enterprise devices, the intent behind the Private Space is that
- Work Profile → controlled by the IT admin
- Private Space → controlled by the end-user

This is for sure true for BYOD-enrolled devices. However, for COPE mode enrolled devices, IT admins do have some control over Private Space:

- Admins can block the creation of Private Space entirely using UserManager.DISALLOW_ADD_PRIVATE_PROFILE [[doc-1]] (https://support.google.com/work/android/answer/15534296?hl=en).
- App allowlists and blocklists defined for the personal profile also apply to Private Space [[doc-2]](https://support.google.com/work/android/answer/15528640?hl=en).
- Admins can remove/delete an existing Private Space on managed devices [[doc-3]](https://www.applivery.com/docs/mobile-device-management/android-mdm/configurations/private-spaces-on-android-devices/).

So Private Space is not entirely beyond IT's reach on all device types—only on BYOD devices is it fully user-controlled.

For devices lacking a personal profile, so _fully managed_ by an organization, Private Space is not available at all.

