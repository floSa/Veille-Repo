# Taiizor/Sucrose

> Animated and interactive **wallpaper engine** for Windows.

## The problem
Windows does not natively animate the desktop with videos, web pages or applications.

## What it actually does
Wallpapers as GIF, video, URL, web, YouTube or application, across several screens.
Audio and system API to react to sound or show machine status.
Pauses in full screen or on battery, creation and sharing through a built-in store.

## How it is wired
```mermaid
flowchart TD
  S["Sucrose.slnx"] --> L["src/Library"]
  S --> P["src/Project"]
  L --> SH["src/Shared"]
  P --> L
  PS[".build/Sucrose.ps1"] --> B["src/Bundle"]
  B --> PK[".packages"]
  LOC[".localize"] --> SH
```

## Trying it
No command documented in the README: install through the Microsoft Store or GitHub.

## Cost and gotchas
Free, Windows with .NET or .NET Framework 4.8. Third-party web or application wallpapers consume resources and execute code.

## What it is not
Not a cross-platform tool. The advertised performance optimization is not quantified.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: desktop customization, no professional use.
