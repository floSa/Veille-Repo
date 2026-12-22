# fifthBro/mh2p-cluster

> **Porsche head unit mod** that displays Android Auto and CarPlay navigation on the instrument cluster.

## The problem
On these vehicles, the phone's guidance stays on the central screen and not in front of the driver.

## What it actually does
Translates guidance events into BAP maneuvers sent to the cluster.
Decodes a second video stream for the map.
Keeps the display alive with a periodic heartbeat and hands back to the original navigation on disconnection.
Configured by a JSON file.

## How it is wired
```mermaid
flowchart TD
  AS["AndroidAuto2Subsystem.java"] --> AI["AndroidAutoClusterIntegration.java"]
  CI["CarPlayClusterIntegration.java"] --> MM["CarPlayManeuverMapper.java"]
  AI --> MR["ClusterAAMirror.java"]
  MR --> GC["gal_cluster.c"]
  GC --> CL["cluster.c"]
  CF["cluster_config.json"] --> AI
```

## Trying it
No documented command: extract the release onto a FAT32 SD card and follow the MH2P Mod Kit procedure.

## Cost and gotchas
Modifies Java files of the PCM5 unit: real risk for the vehicle and the warranty.
Uninstallation possible from the backup.

## What it is not
Not a Porsche, Volkswagen or Google product.
Not intended for commercial use.

## Alternatives
None presented as an alternative in the README.

## For you
Skip it: a niche car modification, unrelated to your job.
