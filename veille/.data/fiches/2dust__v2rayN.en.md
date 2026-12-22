# 2dust/v2rayN

> A **graphical proxy client** for Windows, Linux and macOS, driving cores such as Xray and sing-box.

## The problem
Managing proxy configurations and several cores by hand is painful.

## What it actually does
A .NET application with a XAML interface and a `ServiceLib` service library.
It manages servers, generates the configuration of external cores, measures speeds and sets the system proxy.
These details come from the code; the README only gives download, wiki and GPG verification.

## How it is wired
```mermaid
flowchart TD
  user["User"] --> views["Views"]
  views --> vm["ViewModels"]
  vm --> service["ServiceLib"]
  service --> models["Models"]
  service --> cores["Xray, sing-box"]
```

## Trying it
No command documented: download from the Releases page.

## Cost and gotchas
Free, but you need your own proxy servers. Check the GPG signature of the downloaded file.

## What it is not
Not a VPN nor a server provider. The mobile version is a separate project.

## Alternatives
- 2dust/v2rayNG: the phone version.

## For you
No link with data, AI or MLOps: it is a personal network tool, not to be followed in your watch.
