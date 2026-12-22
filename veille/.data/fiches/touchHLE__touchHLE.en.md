# touchHLE/touchHLE

> High-level emulator in Rust for early iOS applications, mostly games.

## The problem
Early iOS games no longer run on current hardware and systems.

## What it actually does
Replaces iOS with its own implementations of Foundation, UIKit, OpenGL ES and OpenAL.
Only the application's code is emulated by the CPU.
Runs on desktop and Android; most applications do not work yet.

## How it is wired
```mermaid
flowchart TD
  bin["src/bin.rs"] --> dyld["dyld.rs"]
  dyld --> cpu["src/cpu"]
  cpu --> objc["objc/messages.rs"]
  objc --> fnd["frameworks/foundation"]
  fnd --> ui["frameworks/uikit"]
  cpu --> libc["src/libc"]
  ui --> win["window.rs"]
```

## Trying it
```bash
./touchHLE --help
```
On Windows, `.\touchHLE.exe "YourAppNameHere.ipa"`.

## Cost and gotchas
Free, MPL-2.0. You need a decrypted, legally obtained application binary.

## What it is not
Not a hardware emulator of the iPhone.
No 64-bit support, ever, according to the author.

## Alternatives
No alternative named in the README.

## For you
Skip it: retro gaming, with no professional use.
