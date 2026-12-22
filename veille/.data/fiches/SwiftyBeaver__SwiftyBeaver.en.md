# SwiftyBeaver/SwiftyBeaver

> Swift **logging library** with several destinations, for Apple applications and Swift servers.

## The problem
Scattered `print` calls give logs with no levels, colors or file.
Diagnosing an app or server becomes painful.

## What it actually does
Offers five log levels, customizable formats, including JSON, and a per-message context.
Writes to the Xcode console (OSLog or print), a file or Google Cloud; you can create your own destinations.
Filters apply per destination.

## How it is wired
```mermaid
flowchart TD
  A["SwiftyBeaver.swift"] --> B["BaseDestination.swift"]
  B --> E["ConsoleDestination.swift"]
  B --> F["FileDestination.swift"]
  B --> G["GoogleCloudDestination.swift"]
  B --> C["Filter.swift"]
```

## Trying it
```bash
docker run --rm -it -v $PWD:/app swiftybeaver /bin/bash -c "cd /app ; swift build ; swift test"
```
Installation through Swift Package Manager, CocoaPods or Carthage.

## Cost and gotchas
Free, MIT. Swift Package Manager only supports Swift 4 and 5.
Last push in November 2024.

## What it is not
Not an observability platform: no metrics or traces.
Unusable outside Swift.

## Alternatives
not documented in the README.

## For you
Skip it: reserved for Swift development, no use in a data or Python stack.
