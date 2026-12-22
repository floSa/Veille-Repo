# etchdroid/etchdroid

> Android app that writes a disk image to a USB drive, for troubleshooting.

## The problem
When the computer is broken, you can no longer prepare a bootable drive.
The phone is then the only device available.

## What it actually does
The user picks an image and a drive, then confirms the write.
A service writes the blocks to the USB storage device and reports progress on screen.
Two variants exist, with different telemetry: F-Droid without, Google Play and GitHub with.

## How it is wired
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> CO["ConfirmOperationActivity.kt"]
  CO --> WS["WorkerService.kt"]
  WS --> MD["EtchDroidUsbMassStorageDevice.kt"]
  MD --> BO["BlockDeviceOutputStream.kt"]
  WS --> PA["ProgressActivity.kt"]
  WS --> TEL["Telemetry.kt foss ou gplay"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Free. The Play and GitHub builds collect the names of opened image files and USB identifiers.
Collection can be turned off in the menu, or avoided with the F-Droid version.

## What it is not
It is neither a backup tool nor a partition manager.
It writes an image to a drive: the previous content of the drive should be considered lost.

## Alternatives
No alternative named in the README.

## For you
Useful for personal troubleshooting, but skip for data / AI watch, having no link with the job.
