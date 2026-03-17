### Testing Strategy

| Test Area | What to Test | Enterprise Risk if Missed |
|-----------|-------------|--------------------------|
| Foreground services | All service types declared correctly, time limits respected | Scanning/tracking stops mid-shift |
| Edge-to-edge | Every screen, every device form factor | UI elements obscured, unusable workflows |
| Background activity launch | Scan-triggered activities, notification actions, geofence responses | Missed work items, broken scan workflows |
| Permissions | Auto-revocation, one-time grants, exact alarm permission | App loses camera/location unexpectedly |
| Native libraries | 16KB page alignment | App crashes on launch |
| Notifications | Volume testing, cooldown behavior | Workers miss assigned tasks |
| Multi-window | Split-screen on tablets, foldables | App crashes or renders incorrectly on tablets like ET401, ET4x series |


### **Recommended Migration Timeline**

1. **Immediate (Pre-device-refresh)**: Fix 16KB page alignment in native libraries, audit foreground service types, fix `onBackPressed()` deprecation
2. **Short-term (Before targeting SDK 35)**: Implement edge-to-edge, migrate background activity launches, update notification strategy
3. **Medium-term (Leverage new capabilities)**: Adopt screen recording detection for compliance, implement ApplicationStartInfo telemetry, optimize battery with new JobScheduler capabilities
4. **Ongoing**: Test every Zebra BSP update for behavioral changes, maintain CI/CD testing on Android 15 device targets

Thanks for reading through this, and ```Happy Coding!```

Nicola dzl.
