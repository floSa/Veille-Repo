# KhanhNguyen9872/Ninja_Server_Termux

> **Scripts that install** a private server of the mobile game Ninja School under Termux on Android.

## The problem
Hosting a server of this game on a phone requires a manual installation that depends on the architecture.
The repository chains it in a script.

## What it actually does
The installation script picks the 32-bit or 64-bit variant and extracts the files.
A menu then starts the server and its database through native libraries and a `tamp` script.
A key to be requested from the author (Zalo or Facebook) is mentioned.

## How it is wired
```mermaid
flowchart TD
  SI["script_install.sh"] --> IN["install.sh"]
  IN --> B32["bin32/install.sh"]
  IN --> B64["binx64/install.sh"]
  IN --> MN["menu.sh"]
  MN --> NJ["CONF_FILE/ninja.sh"]
  NJ --> LN["lib/libninja.so"]
```

## Trying it
```bash
function install () {
  clear; curl -L --max-redirs 15 --progress-bar "https://khanhnguyen9872.github.io/Ninja_Server_Termux/script_install.sh" --output script_install.sh && bash script_install.sh || echo "Internet ERROR"; unset install
}
install
```

## Cost and gotchas
Termux on Android 7 to 12 (12 may crash). The command runs a remote script without verification.
Native binaries not auditable according to the card; key to be obtained from the author.

## What it is not
Not an official server of the game; rights over the distributed sources are not documented.
Not maintained as a product: the author says he has given up refactoring his code.

## Alternatives
None cited in the README.

## For you
Skip: hobby unrelated to data, with a remote script run blindly and uncertain rights.
