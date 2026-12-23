# bol-van/zapret-win-bundle

> **Windows package bringing together zapret and zapret2 to get around network filtering by inspection.**

## The problem
On Windows, iptables and NFQUEUE are missing: running zapret requires a capture driver, a shell environment and launch scripts assembled by hand.

## What it actually does
The repository ships `winws.exe` and `winws2.exe`, which modify the packets intercepted by the WinDivert driver and then reinject them.
`.cmd` files launch example strategies or install a Windows service.
`blockcheck` tests which circumvention methods work on the connection. A minimal cygwin makes it possible to run these shell scripts.

## How it is wired
```mermaid
flowchart TD
    T["Trafic Windows"] --> D["WinDivert64.sys"]
    P["preset1_example.cmd / preset2_example.cmd"] --> W["winws.exe / winws2.exe"]
    D --> W
    L["zapret-antidpi.lua"] --> W
    W --> T
    B["blockcheck.cmd"] --> C["cygwin"]
```

## Trying it
No command to copy in the README: you run the provided files, for example `preset1_example.cmd` or `blockcheck\blockcheck.cmd`, as administrator.

## Cost and gotchas
Free, but administrator rights required. Antivirus software may flag WinDivert. ARM64 imposes testsigning mode, and some configurations require disabling secure boot.
No declared license. The `service*.cmd` scripts must be modified before use.

## What it is not
Not a one-click solution: the README states that there is no ready-made strategy or button, and that you need to understand zapret.
Neither a VPN nor an anonymity tool.

## Alternatives
- zapret: main repository of the first generation, for the code and documentation.
- zapret2: main repository of the second generation.

## For you
Skip for a data or AI profile: a highly specialized Windows network tool, whose driver and system settings add a risk unrelated to your job.
