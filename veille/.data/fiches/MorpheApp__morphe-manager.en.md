# MorpheApp/morphe-manager

> **Android app** that locally modifies YouTube, YouTube Music and Reddit to remove ads.

## The problem
The ads and attention mechanisms of these apps get in the way of using them.

## What it actually does
You choose the app, provide its APK, and the patches are applied on the phone, without root.
One-tap simple mode or expert mode over more than 100 patches.
Accepts third-party patch sources and offers several installation modes.

## How it is wired
```mermaid
flowchart TD
  APP["app/src interface"] --> PC["patcher-core/src"]
  APP --> DB["app/schemas"]
  SRC["Sources de correctifs"] --> APP
  PC --> APK["APK modifié"]
  BS["buildSrc"] --> APP
```

## Trying it
No documented command: install from morphe.software then follow the wizard.

## Cost and gotchas
Free. Modifying these apps probably goes against their terms of use.
A third-party patch source executes code in the produced app.

## What it is not
Not an official client nor a network blocker. Based on ReVanced Manager and URV.

## Alternatives
No alternative offered as a choice; ReVanced Manager is the cited base.

## For you
Skip it, as it is a personal use with contractual risk, with no technical contribution for data.
