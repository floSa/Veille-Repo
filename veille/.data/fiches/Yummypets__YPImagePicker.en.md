# Yummypets/YPImagePicker

> **Instagram-style photo and video picker** in Swift, for iOS application developers.

## The problem
Choosing, capturing, cropping and filtering media is tedious to rewrite in every application.

## What it actually does
Provides a controller with library, photo and video.
Offers cropping, filters, albums, multiple selection, video trimming and cover selection.
A single `didFinishPicking` callback handles all cases.
Configuration goes through `YPImagePickerConfiguration`, and about twenty languages are provided.

## How it is wired
```mermaid
flowchart TD
  EX["ExampleViewController.swift"] --> YPI["Source/YPImagePicker.swift"]
  CFG["Source/Configuration"] --> YPI
  YPI --> PAG["Source/Pages"]
  PAG --> FIL["Source/Filters"]
  PAG --> HLP["Source/Helpers"]
  PAG --> RSC["Source/Resources"]
```

## Trying it
```bash
pod repo update
pod try YPImagePicker
```

## Cost and gotchas
You need a Mac and an iOS 12 or later project, with CocoaPods or Swift Package Manager.
Three `plist` keys (camera, photo library, microphone) are mandatory.

## What it is not
Not cross-platform: iOS only. No model-based image processing is described.

## Alternatives
- Fusuma: the original project, more limited according to the README.

## For you
Skip it: an iOS interface component, unrelated to your data and AI scope.
