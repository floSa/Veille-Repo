# MacsInSpace/mib-cluster-map

> Shows the phone's map on the instrument cluster of VW cars fitted with Harman MIB2.

## The problem
VW group cars with a MIB2/MIB2.5 High unit do not show the Android Auto or CarPlay map on the digital instrument cluster.

## What it actually does
A software update on an SD card installs a hook that relays the phone's map video stream to the cluster. Depending on the firmware, it shows the real map or just arrows. An engineering menu allows tuning and uninstalling.

## How it is wired
```mermaid
flowchart LR
    A["Téléphone : Android Auto ou CarPlay"] --> B["Unité MIB2"]
    B --> C["Crochet ClusterMap : SD"]
    C --> D["Combiné d'instruments"]
    C --> E["Menu vert : réglages et logs"]
```
Simplified diagram based on the sheet, no diagram supplied.

## Trying it
```text
Formater une SD en FAT32, y copier le zip de la release
(ClusterMap/, Custom/, metainfo2.txt, Swdlautorun.txt)
Insérer en SD slot 1, lancer la mise à jour depuis le menu
```

## Cost and gotchas
Free, but it modifies the unit's system files: a mistake can stop the central screen from booting. No warranty, use only on your own car, never while driving.

## What it is not
Not a data tool nor general software: it only concerns certain models and firmware. A single maintainer replies a few times a week.

## Alternatives
No alternative named in the README.

## For you
Ignore: car tinkering unrelated to a data, AI or MLOps profile.
