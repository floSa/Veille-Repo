# andreknieriem/open-headunit

> Android application that turns a tablet into an Android Auto receiver for a vehicle.

## The problem
A vehicle without a compatible screen cannot display Android Auto.

## What it actually does
Receives the projection over USB or wirelessly (Wi-Fi Direct, access point, developer server).
Decodes video and audio, sends back touch, GPS position and microphone.
Offers intent-based control for automation.

## How it is wired
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> CM["CommManager.kt"]
  CM --> USB["UsbLauncherManager.kt"]
  CM --> WIFI["WifiLauncherManager.kt"]
  USB --> SVC["AapService.kt"]
  WIFI --> SVC
  SVC --> VID["VideoDecoder.kt"]
  SVC --> AUD["AudioDecoder.kt"]
```

## Trying it
```bash
adb shell am start -a android.intent.action.VIEW -d "headunit://connect?ip=192.168.1.25"
```

## Cost and gotchas
Free. Android Auto 17.4 and later blocks the old wireless triggers; workarounds exist, one of them with root.
Some options go through Shizuku.

## What it is not
Not Android Auto itself: a phone running it is still required.
Compatibility varies with device and version.

## Alternatives
mikereidis/headunit, the original project this one takes over.

## For you
Skip: car equipment, nothing for data or AI.
