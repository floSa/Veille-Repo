# dcloudio/uni-app

> **Vue framework** to compile a single application to mobile, web and mini-programs.

## The problem
Maintaining separate versions for iOS, Android, HarmonyOS, web and each mini-program multiplies the work.

## What it actually does
A single Vue codebase targets many platforms, Chinese mini-programs included.
The main branch, uni-app x, renders natively on mobile.
The uts language, close to TypeScript, compiles to Kotlin, Swift, ArkTS or JavaScript for native plugins.

## How it is wired
```mermaid
flowchart TD
  M["src/uni_modules"] --> P["src/pages"]
  C["src/components"] --> P
  M --> U["examples/hello-uts"]
  P --> V["examples/hello-uvue"]
  V --> B["benchmark/"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Ecosystem tied to DCloud and documentation in Chinese. Mini-programs assume accounts with each provider.

## What it is not
The announced performance gains come from the vendor's measurements. uni-app and uni-app x are two distinct generations, on different branches.

## Alternatives
None named in the README.

## For you
Skip it: cross-platform mobile development centred on the Chinese market, far from data needs.
