# securing/IOSSecuritySuite

> **Swift library** for jailbreak and tampering detection, for iOS app developers.

## The problem
A sensitive app running on a compromised device can be inspected or modified.

## What it actually does
Detects jailbreak, attached debugger, emulator, reverse-engineering tools, proxy and lockdown mode.
Checks app integrity and, experimentally, detects hooks.
Returns a boolean or the list of failed checks.

## How it is wired
```mermaid
flowchart TD
  APP["FrameworkClientApp"] --> F["IOSSecuritySuite.swift"]
  F --> JB["JailbreakChecker"]
  F --> DB["DebuggerChecker"]
  F --> IC["IntegrityChecker"]
  F --> PX["ProxyChecker"]
  JB --> FC["FailedChecks.swift"]
```

## Trying it
No shell command documented. Add `pod 'IOSSecuritySuite'` to the Podfile, then:
```swift
if IOSSecuritySuite.amIJailbroken() { print("This device is jailbroken") }
```

## Cost and gotchas
Free up to 99 employees, EUR 3,000 per year from 100 to 1,000, EUR 10,000 beyond. Declare the URL schemes in `Info.plist`.

## What it is not
It is not infallible protection: detection is local and can be bypassed, as the README says.
Not made for Apple Silicon Macs.

## Alternatives
None named in the README as a replacement.

## For you
Skip, since it serves iOS app security and the license becomes paid in large companies.
