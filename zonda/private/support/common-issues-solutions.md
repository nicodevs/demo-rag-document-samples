---
title: "Common Issues and Solutions"
category: "support"
tags: ["customer-service", "support"]
date: "2025-01-11"
author: "Support Team"
department: "Customer Support"
version: "1.0"
access_level: "private"
---

# Common Issues and Solutions

## Overview

This guide documents the most frequently encountered customer issues with Zonda drones and their proven solutions. These issues represent approximately 80% of support tickets and should be resolved by Level 1 support agents without escalation.

## Connection and Pairing Issues

### Issue: Drone Won't Connect to Controller
**Frequency**: 15% of all tickets

**Symptoms**:
- Controller shows "Searching for device"
- Connection drops repeatedly during flight
- "Unable to establish secure connection" error

**Solution Steps**:
1. Verify both devices are fully charged (minimum 30% battery)
2. Ensure controller firmware matches drone firmware version
3. Power cycle both devices (off for 30 seconds, then on)
4. Clear paired devices in controller settings: Settings > Devices > Forget All
5. Re-pair using fresh pairing sequence: Hold both power buttons for 5 seconds
6. Check for wireless interference (move away from WiFi routers, microwaves)
7. If issue persists, reset controller to factory defaults

**Prevention Tips**: Remind customers to update both devices simultaneously when firmware updates are released.

### Issue: Mobile App Won't Connect to Drone
**Frequency**: 12% of all tickets

**Symptoms**:
- App shows "Connection timeout"
- App crashes when attempting to connect
- Features grayed out or unavailable

**Solution Steps**:
1. Verify Bluetooth is enabled on mobile device
2. Check app has required permissions: Location, Bluetooth, Camera
3. Ensure app version is compatible with drone firmware (check compatibility matrix)
4. Force close app and restart
5. Toggle airplane mode on/off on mobile device
6. Forget drone in Bluetooth settings and re-pair
7. Uninstall and reinstall Zonda app if issue persists
8. Test with different mobile device to isolate hardware vs software issue

**Known Issues**: Android 12 devices require manual Bluetooth permission grant in system settings, not just in-app.

## Flight Performance Problems

### Issue: Drone Drifting or Unstable Hover
**Frequency**: 10% of all tickets

**Symptoms**:
- Drone drifts in one direction without input
- Unstable hover position, constant correction needed
- "GPS signal weak" warning despite clear sky

**Solution Steps**:
1. Perform IMU calibration: Settings > Sensors > Calibrate IMU (on level surface)
2. Perform compass calibration outdoors away from metal objects
3. Check for visible damage to propellers or motors
4. Verify all propellers are correctly installed (match color-coded motor arms)
5. Clean optical sensors on bottom of drone with microfiber cloth
6. Ensure sufficient GPS satellites (minimum 8 required, 12+ preferred)
7. Check for magnetic interference from metal structures or power lines
8. Recalibrate in outdoor environment if previously calibrated indoors

**Environmental Factors**: Strong winds (20+ mph), magnetic interference, or poor GPS reception can cause similar symptoms that are not hardware defects.

### Issue: Reduced Flight Time
**Frequency**: 8% of all tickets

**Symptoms**:
- Battery depletes faster than specified flight time
- "Low battery" warning appears within 10 minutes
- Inconsistent battery performance between flights

**Solution Steps**:
1. Check battery health in app: Settings > Battery > Battery Health (should be >80%)
2. Verify battery is genuine Zonda battery (counterfeit batteries common issue)
3. Ensure battery firmware is updated to latest version
4. Review flight conditions: Cold weather, high winds, aggressive flying reduce flight time
5. Check for excessive payload weight (camera gimbals, accessories)
6. Calibrate battery by full discharge and full charge cycle
7. Inspect battery contacts for corrosion or damage
8. If battery health below 80%, recommend replacement

**Battery Care Reminders**: Store at 50-60% charge, avoid extreme temperatures, don't leave fully charged for extended periods.

## Camera and Gimbal Issues

### Issue: Gimbal Won't Stabilize or Initialize
**Frequency**: 9% of all tickets

**Symptoms**:
- "Gimbal motor overload" error
- Camera angle tilted or skewed
- Gimbal vibrates or shakes during flight
- Initialization fails on startup

**Solution Steps**:
1. Power off drone and remove gimbal cover/protector if installed
2. Check for physical obstructions or debris in gimbal mechanism
3. Verify gimbal clamp was removed before flight (common oversight)
4. Inspect gimbal arm for visible damage or cracks
5. Perform gimbal calibration: Settings > Gimbal > Auto Calibration
6. Update gimbal firmware separately from drone firmware
7. Test gimbal movement manually (very gently) to identify mechanical resistance
8. If problem persists, gimbal may require service or replacement

**Common User Error**: 60% of gimbal issues are caused by forgetting to remove transport clamp or protective cover.

### Issue: Poor Image Quality or Focus Problems
**Frequency**: 7% of all tickets

**Symptoms**:
- Blurry or out-of-focus images/video
- Camera won't achieve focus lock
- Grainy or noisy footage even in good lighting
- Exposure issues (too bright/too dark)

**Solution Steps**:
1. Clean camera lens with proper lens cleaning solution and microfiber cloth
2. Check camera settings: Reset to default if heavily customized
3. Verify adequate lighting for autofocus (AF struggles in low light)
4. Use manual focus mode for challenging lighting conditions
5. Check ND filter is appropriate for lighting conditions (remove if too dark)
6. Adjust ISO settings: Use lowest possible for lighting conditions
7. Update camera firmware and color profiles
8. Test with different SD card (Class 10 or higher, UHS-I minimum)

**Settings Recommendations**: For aerial photography, suggest Shutter Priority mode with 2x shutter speed of frame rate (e.g., 1/60 for 30fps).

## App and Software Issues

### Issue: Video Feed Lag or Freezing
**Frequency**: 11% of all tickets

**Symptoms**:
- Live video feed stutters or freezes
- Significant delay (3+ seconds) in video transmission
- "Signal loss" warnings during flight
- Black screen in video preview

**Solution Steps**:
1. Check transmission distance: Move closer to drone to verify signal strength
2. Adjust video transmission frequency: Switch between 2.4GHz and 5.8GHz
3. Lower video quality setting: 1080p instead of 4K for weaker connections
4. Close other apps running in background on mobile device
5. Ensure mobile device has adequate free storage (10GB+ recommended)
6. Check for obstacles between controller and drone (buildings, trees)
7. Update controller antenna position for optimal signal
8. Restart both controller and drone to clear cache

**Advanced Tips**: In high-interference environments (urban areas), 5.8GHz typically provides better performance despite shorter range.

### Issue: Flight Logs Not Syncing
**Frequency**: 5% of all tickets

**Symptoms**:
- Flight history missing in app
- "Sync failed" errors
- Inconsistent flight data across devices

**Solution Steps**:
1. Verify account is logged in on app (logged out prevents sync)
2. Check internet connection on mobile device
3. Manually trigger sync: Settings > Account > Sync Now
4. Clear app cache: Settings > Storage > Clear Cache (not Clear Data)
5. Ensure sufficient cloud storage in Zonda account
6. Log out and log back in to force authentication refresh
7. Check account status is active (expired subscriptions can affect sync)

**Data Recovery**: Local flight logs stored on drone can be exported via USB connection even if cloud sync fails.

## Battery and Charging Issues

### Issue: Battery Won't Charge
**Frequency**: 6% of all tickets

**Symptoms**:
- No LED indication when connected to charger
- Charging LED blinks red
- Battery gets warm but doesn't charge
- Charger stops charging prematurely

**Solution Steps**:
1. Verify charger is genuine Zonda charger (voltage requirements specific)
2. Test with different power outlet to rule out electrical issue
3. Inspect charging port and cable for damage or debris
4. Check battery temperature: Must be 41-104°F (5-40°C) to charge
5. If battery in deep discharge state, leave connected for 30 minutes before checking again
6. Perform battery wake-up procedure: Press power button 5 times rapidly
7. Test with different battery to isolate charger vs battery issue
8. Check for swollen battery (immediate safety concern - do not charge)

**Safety Protocol**: If battery is swollen, hot (>104°F), or emitting odor, immediately discontinue use and initiate battery return procedure for safe disposal.

## Return to Home (RTH) Issues

### Issue: RTH Not Working or Landing in Wrong Location
**Frequency**: 4% of all tickets

**Symptoms**:
- Drone doesn't return when RTH activated
- Returns to wrong location
- "RTH unavailable" message
- Hovers in place instead of returning

**Solution Steps**:
1. Verify home point was recorded at takeoff (check app confirmation)
2. Ensure GPS signal was strong at takeoff location (8+ satellites)
3. Check RTH altitude setting is sufficient to clear obstacles
4. Confirm RTH wasn't cancelled by stick input during return
5. Verify low battery RTH threshold settings
6. Test precision landing feature separately: Settings > RTH > Precision Landing
7. Re-record home point if takeoff location changed
8. Update GPS/navigation firmware if issue is consistent

**User Education**: Explain that RTH requires strong GPS at both takeoff and current location. Indoor or canyon flights may not support RTH.

These solutions resolve the vast majority of customer issues on first contact. If solutions don't work after proper troubleshooting, follow escalation procedures documented in ticket-escalation-procedures.md.
