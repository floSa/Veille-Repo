# sindresorhus/Defaults

> Typed **Swift library** around UserDefaults, for Apple application developers.

## The problem
UserDefaults handles keys as strings and default values scattered through the code.
Type errors only show up at runtime.

## What it actually does
Each key is declared once with its type and default value.
It handles Codable and NSSecureCoding, change observation, iCloud sync and SwiftUI wrappers.
Data is serialised as JSON, so it is readable when debugging. The author uses it in his own apps.

## How it is wired
```mermaid
flowchart TD
  DEF["Defaults.swift"] --> PROT["Defaults+Protocol.swift"]
  PROT --> BR["Defaults+Bridge.swift"]
  DEF --> UD["UserDefaults.swift"]
  DEF --> OBS["Observation.swift"]
  DEF --> ICL["Defaults+iCloud.swift"]
  DEF --> SUI["SwiftUI.swift"]
```

## Trying it
No documented command: add `https://github.com/sindresorhus/Defaults` in Swift Package Manager in Xcode, then declare a key with `Key<Double>("quality", default: 0.8)`.

## Cost and gotchas
Free, MIT. Requires at least macOS 11, iOS 14, tvOS 14, watchOS 9 or visionOS 1.

## What it is not
Not a database or a secrets vault: it is a facade over UserDefaults.
Not usable outside Apple platforms according to the README.

## Alternatives
No competing repo named in the README; the comparison is with `@AppStorage`, provided by SwiftUI.

## For you
Skip in data / AI: the library is only for Apple application development.
