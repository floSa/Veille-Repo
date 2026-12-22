# wikimedia/wikipedia-ios

> The official Wikipedia iOS app, open to contributors.

## The problem
Reading Wikipedia on iPhone in good conditions calls for a dedicated, maintained app.

## What it actually does
Screens and logic in `Wikipedia/Code`, cache and notifications in WMF Framework.
Interface in WMFComponents, data in WMFData.
Widgets and stickers as extensions; unit and interface tests.
Several schemes target production, staging or local services.

## How it is wired
```mermaid
flowchart TD
  PROJ["Wikipedia.xcodeproj"] --> CODE["Wikipedia/Code"]
  CODE --> FW["WMF Framework"]
  CODE --> UI["WMFComponents"]
  UI --> DATA["WMFData"]
  WG["Widgets"] --> FW
  UT["WikipediaUnitTests"] --> CODE
```

## Trying it
```bash
./scripts/setup
```

## Cost and gotchas
Free. You need Xcode 16 or later, hence a Mac; the script installs homebrew, SwiftLint and ClangFormat.
The tests assume a device set to `en-US`.

## What it is not
Not a way to access Wikipedia data for analysis: it is a mobile reader.
The server and the APIs live elsewhere.

## Alternatives
No alternative named in the README.

## For you
Skip: Swift and Objective-C mobile code, of no use for working with Wikipedia content.
