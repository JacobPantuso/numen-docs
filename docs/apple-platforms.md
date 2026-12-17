# Apple Platforms

This document covers Numen's integrations outside the main app: widgets, Live Activities, Apple Watch, Shortcuts, the share extension, walk-away locking and Approach Unlock.

None of these components contact Bluelink directly. They read the status snapshot written to the shared App Group after each refresh, and send commands through the app. See [Architecture](architecture.md#shared-storage).

## Widgets

**Vehicle Status** is available in small and medium sizes on the Home Screen, and in circular, rectangular and inline sizes on the Lock Screen. It shows SOC, range, lock state, climate and charging.

**Vehicle Location** shows the car on a small map with its address and whether it's parked or driving, in small and medium sizes on the Home Screen. The Lock Screen's rectangular and inline sizes show the address.

Widget buttons open `myioniq://action/<action>` to lock or unlock, toggle climate or charging, or open a specific screen.

## Live Activities

<p align="center">
  <img src="../images/live-activities.png" width="420" alt="Charging, Climate and Battery Preconditioning Live Activities">
</p>

| Activity | Content |
|---|---|
| Charging | SOC, charge power, time to target, and the target |
| Climate | Cabin target, defrost, time remaining, and lock state |
| Charge Stop | The charger on the active CarPlay route: arrival time, distance, power, pack temperature during preconditioning, and time to target while charging |

Live Activities appear on the Lock Screen, in the Dynamic Island, on Apple Watch and in CarPlay. CarPlay presentation requires no additional configuration.

During charging, the [wake-up service](wake-up-service.md) sends a background push every 2 to 5 minutes so the app can refresh the Charging activity. While the OBD-II adapter is connected, the activity is updated from live readings instead.

## Apple Watch

The Watch app displays the same status as the iPhone and supports six commands: lock, unlock, start and stop climate, and start and stop charging.

The iPhone sends status with `updateApplicationContext` after each refresh, so the Watch has current data even when the iPhone app is not open. Commands are sent as action strings (for example `"lock"` or `"startClimate"`) and run through the same code path as the iPhone controls.

## Shortcuts

Every command is an App Intent, so it runs from the Shortcuts app, Siri, the Action button or an automation. Siri knows these phrases without any setup:

> “Lock my car with Numen” · “Unlock my car with Numen” · “How much range do I have with Numen” · “Is my car charging with Numen” · “Where did I park with Numen” · “Is climate on with Numen” · “Take me somewhere with Numen” · “Set seat climate in Numen”

| Shortcut | Function |
|---|---|
| Lock Vehicle | Locks after the walk-away checks below. **Force Lock** bypasses them. |
| Unlock Vehicle | Unlocks the vehicle after Face ID or the passcode |
| Check Battery Level | SOC and range from the last status |
| Check Charging Status | Whether the vehicle is charging or plugged in |
| Check Lock Status | Locked or unlocked |
| Check Climate Status | Whether climate is running |
| Check Vehicle Status | SOC, range, current activity and location |
| Get Current Status | The latest status Numen already has, without contacting the vehicle |
| Fetch Vehicle Status | Wakes the vehicle and asks Bluelink for a fresh status |
| Start Climate | Starts climate with the last settings or a preset |
| Set Seat Climate | Turns seat heating or ventilation on or off, in the car, through the harness WiCAN |
| Battery Preconditioning | Starts or stops battery warming through the harness WiCAN |
| Find My Car | The vehicle's last known address |
| Navigate | Starts directions to a place, in CarPlay when it is connected |
| Search Nearby | Finds places nearby and starts directions to the one picked |
| Plan EV Trip | Opens the Trip Planner and checks whether the destination is within range |

## Walk-Away Locking

With the harness WiCAN paired, **Walk-Away Lock** needs no Shortcut. When a drive ends (CarPlay disconnects or the OBD-II adapter sees the ignition go off), the WiCAN itself watches the phone's Bluetooth signal and locks the car once the phone is clearly away. The app sets the line and forwards the OBD-II adapter's door and seat readings, so the lock holds while a door is open or someone is still seated.

Readings are smoothed with a median of the last five, then an exponential average. The lock waits for the smoothed signal to stay past the line for 3 seconds, or 1 second when it is 10 dB or more past it, so a brief dip as you walk around the front of the car doesn't lock it.

| Lock Distance | Away threshold (smoothed RSSI) |
|---|---|
| Short | −72 dBm |
| Medium (default) | −80 dBm |
| Long | −88 dBm |
| Learn Vehicle Boundaries | 4 dB below the weakest reading from a lap around the car |

Ten minutes after a walk-away lock, Numen checks the car again and sends one Bluelink lock only if it is still unlocked.

## Approach Unlock

**Approach Unlock** (alpha, off by default) unlocks the car as you walk back to it, for up to 48 hours after a walk-away lock. It lives in **Settings › Automation**.

- **Detection runs on the WiCAN.** It unlocks when the phone's signal climbs back past the line. A geofence around the parked car tells the WiCAN when you have really been away, so a clear walk back qualifies sooner: about −78 dBm after a 10 dB climb, instead of waiting for −65 dBm at the door.
- **Every unlock is signed.** The WiCAN sends a fresh challenge, and the phone answers it with a key shared between the WiCAN and your iCloud Keychain. A phone without the key can't unlock the car.
- **Excluded Places** stop it unlocking where the car is parked, such as Home or a garage at work. The check uses the car's parked location, not the phone's, and the location's uncertainty must sit entirely outside every excluded place. If it can't tell, it doesn't unlock.
- **Detect Only** logs when it would have unlocked without unlocking, for trying it out.

### Shortcut Fallback

Without the harness, walk-away locking is configured as a Shortcuts automation, such as on CarPlay disconnection, that runs **Lock Vehicle**. Before locking, the shortcut performs these checks in order:

| Check | Behaviour |
|---|---|
| Cooldown | An automatic lock within 60 seconds of a successful lock is skipped |
| CarPlay or vehicle audio | The lock is cancelled if either is still connected |
| Proximity beacon | If configured, waits up to approximately 30 seconds for the user to be more than 2.5 m from the vehicle |
| Vehicle state | If the OBD-II adapter is in range, waits while a door is open or the ignition is on; see [OBD-II Adapter](obd-adapter.md#doors-and-locks) |

A notification is posted whenever a lock is held; tapping it locks immediately.

### Proximity Beacon

Any iBeacon can be used, configured by UUID, major and minor values in Settings or selected from a scan.

- Distance readings are smoothed with a Kalman filter. The user is considered in the vehicle at 1.5 m or less and outside it at 2.5 m or more; the gap prevents rapid switching.
- Three consecutive readings without the beacon are treated as out of range.
- iOS suspends beacon ranging when the app is suspended, leaving the last value unchanged. The lock check does not use a stored value: it waits for a reading newer than the request, and if none arrives it defers to the vehicle state check.
- Background ranging is sustained by a low-accuracy location session, which can be disabled with **Background Ranging** in the auto-lock settings.

## Share Extension

An address, place or map link shared from another app is resolved and shown on a map for confirmation. It is then sent to CarPlay if connected, or opened in the Trip Planner. **Send to Vehicle** holds it until CarPlay next connects.

## CarPlay

Numen is a CarPlay navigation app with its own map, turn-by-turn guidance, lane guidance, speed limits and charging stops, a dashboard scene, and support for iOS 27 map panels. Routing is described in [Routing](routing.md), and cluster output in [Cluster and HUD](cluster-and-hud.md).
