# xupefei/Locale-Emulator

> A **Windows launcher** that makes an application believe it is running in another region.

## The problem
Some software, often Japanese or Chinese, displays unreadable text or refuses to start on a Windows set up differently.
Changing the whole system language for a single program is a pain.

## What it actually does
It launches a given program with a simulated system language and region, profile by profile.
You go through a WPF interface or the Explorer context menu.
The launch notably redirects the registry for the targeted application.
The native core lives in a separate repository, Locale-Emulator-Core.

## How it is wired
```mermaid
flowchart TD
  gui["LEGUI/App.xaml.cs"] --> prof["LECommonLibrary/LEProfile.cs"]
  ctx["LEContextMenuHandler/FileContextMenuExt.cs"] --> prof
  prof --> cfg["LECommonLibrary/LEConfig.cs"]
  ctx --> proc["LEProc/Program.cs"]
  proc --> ldr["LEProc/LoaderWrapper.cs"]
  proc --> reg["LEProc/LERegistryRedirector.cs"]
```

## Trying it
No command documented. Building goes through Visual Studio 2015 or 2017, by opening `LocaleEmulator.sln`, then copying the DLLs from the Core repository.

## Cost and gotchas
Windows only. The repository is archived and has received no code since 2022; 212 issues remain open.
Building also requires building the Core repository separately.

## What it is not
It is not an interface translator or a virtual machine.
It is not a maintained project: expect no fixes for recent versions of Windows.

## Alternatives
None cited in the README.

## For you
Skip: an archived Windows desktop utility, unrelated to data, AI or MLOps.
