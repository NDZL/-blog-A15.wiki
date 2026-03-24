### Testing Strategy

| Test Area | What to Test | Benefits for the Enterprise |
|-----------|-------------|--------------------------|
| Foreground services | All service types declared correctly, time limits respected | Scanning/tracking won't stop mid-shift |
| Edge-to-edge | Every screen, every device form factor | All UI elements visible, usable workflows |
| Background activity launch | Scan-triggered activities, notification actions, geofence responses | Ensures no work items are missed, and scan workflows  capture all data|
| Permissions | Auto-revocation, one-time grants, exact alarm permission | Camera/location are always available to apps |
| Native libraries | 16KB page alignment | App runs smoothly on launch. Apps can be submitted to Play Store |
| Notifications | Volume testing, cooldown behavior | Workers receive assigned tasks as planend |
| Multi-window | Split-screen on tablets, foldables | Apps UI renders perfectly on tablets like ET401 series or on Workstation Connect |


### **Recommended Migration Timeline**

1. **Immediate (Pre-device-refresh)**: Fix 16KB page alignment in native libraries, audit foreground service types, fix `onBackPressed()` deprecation
2. **Short-term (Before targeting SDK 35)**: Implement edge-to-edge, migrate background activity launches, update notification strategy
3. **Medium-term (Leverage new capabilities)**: Adopt screen recording detection for compliance, implement ApplicationStartInfo telemetry, optimize battery with new JobScheduler capabilities
4. **Ongoing**: Test every Zebra BSP update for behavioral changes, maintain CI/CD testing on Android 15 device targets

Thanks for reading through this, and ```Happy Coding!```

Nicola dzl.
