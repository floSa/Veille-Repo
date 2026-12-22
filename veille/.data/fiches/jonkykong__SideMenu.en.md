# jonkykong/SideMenu

> **Swift side menu** for iOS applications, configurable in the storyboard without writing code.

## The problem
Building a side menu with transitions and gestures requires a lot of custom presentation code.

## What it actually does
Presents the menu as an ordinary controller, with eight animation styles, left and right gestures, rotation handling and global configuration. Several navigation styles between screens, and custom styles by subclass.

## How it is wired
```mermaid
flowchart TD
  mgr["SideMenuManager.swift"] --> nav["SideMenuNavigationController.swift"]
  style["SideMenuPresentationStyle.swift"] --> nav
  nav --> trans["SideMenuTransitionController.swift"]
  trans --> anim["SideMenuAnimationController.swift"]
  trans --> inter["SideMenuInteractionController.swift"]
  nav --> push["SideMenuPushCoordinator.swift"]
```

## Trying it
```bash
gem install cocoapods
pod install
```
Add `pod 'SideMenu'` to the Podfile beforehand.

## Cost and gotchas
Free. The announced prerequisites are old (Xcode 11, Swift 5, iOS 10); last push in February 2023.

## What it is not
Not a documented SwiftUI component. Displaying menus directly on top of one another is not supported.

## Alternatives
None named in the README.

## For you
Skip: iOS interface unrelated to your job, and a repository with little activity.
