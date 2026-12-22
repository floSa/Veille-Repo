# netdcy/FlowVision

> **Waterfall image and video viewer** for macOS, with file management.

## The problem
Browsing large image folders with the Finder is slow and hard to read.

## What it actually does
Waterfall display, right-click gestures to move between folders, recursive mode and video playback with HDR.
Optimisations for very full folders and scaling that reduces moiré.
No Internet connection.

## How it is wired
```mermaid
flowchart TD
  ad["AppDelegate.swift"] --> vc["ViewController.swift"]
  vc --> fsys["FileSystem.swift"]
  vc --> lay["LayoutManagement.swift"]
  lay --> ccv["CustomCollectionView.swift"]
  ccv --> img["ImageProcess.swift"]
  ccv --> vid["VideoProcess.swift"]
  vid --> ff["FFmpegKit.swift"]
```

## Trying it
```bash
brew install flowvision
```

## Cost and gotchas
Free, macOS 11 minimum. Building requires Xcode 15.2 and an ffmpeg-kit binary, a discontinued project of which the author only offers a backup copy.

## What it is not
It is not an image editor or an annotation tool.
It exists only on macOS.

## Alternatives
No alternative named in the README.

## For you
Useful only for flipping through an image set on a Mac; without annotation, it does not help prepare data.
