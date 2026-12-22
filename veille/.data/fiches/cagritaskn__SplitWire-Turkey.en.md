# cagritaskn/SplitWire-Turkey

> **Windows application** that automates bypassing DPI filtering for internet users in Turkey.

## The problem
Services such as Discord are restricted by packet inspection at Turkish providers.
Installing and tuning the bypass tools by hand is tedious.

## What it actually does
From a single interface, it installs WireSock, ByeDPI, Zapret, Zapret2 or GoodbyeDPI as services.
It sets up encrypted DNS system-wide and offers Discord repair tools.
Uninstalling is said to restore the original settings.

## How it is wired
```mermaid
flowchart TD
  BLD["src/build_simple.bat"] --> SWT["src/SplitWireTurkey"]
  SWT --> LANG["LanguageManager.cs"]
  SWT --> PRE["src/Prerequisites"]
  SWT --> WS["deploy/wiresock exe"]
  ISS["SplitWire-Turkey-Setup.iss"] --> PRE
  ISS --> WS
```

## Trying it
No command documented: you download the installer from the releases.

## Cost and gotchas
Windows only; system privileges, installed services and modified DNS.
Unsigned binary (SmartScreen warning) and Kaspersky blocks WinDivert. The legality of bypassing depends on the country.

## What it is not
It is not an anonymity VPN: the goal is to lift access restrictions.
Some methods can break other sites or applications.

## Alternatives
- a-mertdincer/SplitWire-Turkey-macOS: for macOS.
- SplitCord-Turkey: a project by the same author, in case of problems with the Discord client.

## For you
Skip: a very local tool that modifies the machine's network and has no data use.
