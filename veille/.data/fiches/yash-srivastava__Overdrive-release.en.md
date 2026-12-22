# yash-srivastava/Overdrive-release

> **Dashcam** and sentry mode for BYD vehicles running DiLink.

## The problem
BYD owners want to record and monitor their car without a subscription or forced cloud storage.

## What it actually does
The app records while driving and when parked, detects motion and impacts, saves to chosen storage and offers remote access through tunnels. It publishes telemetry to Home Assistant over MQTT and can control the vehicle if enabled.

## How it is wired
```mermaid
flowchart TD
  gradle["app/build.gradle.kts"] --> src["app/src"]
  stubs["stubs-bydauto"] --> src
  voice["tools/voice"] --> src
  wg["tools/wireguard"] --> src
  tail["build-libtailscale.sh"] --> src
```

## Trying it
```bash
adb shell am get-current-user
adb shell pm install-existing --user 13 com.overdrive.app
```

## Cost and gotchas
Wireless ADB and a forced reboot are required. Vehicle control and disabling driver assistance features affect safety; a bypass of the carrier lock is also offered.

## What it is not
It is not manufacturer software, and it only concerns compatible BYD vehicles.

## Alternatives
None named in the README.

## For you
Skip it unless you own a BYD; commands on a real vehicle call for caution.
