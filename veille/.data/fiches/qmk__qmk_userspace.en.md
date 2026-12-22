# qmk/qmk_userspace

> **Template repository for compiling your QMK keymaps without forking the main firmware.**

## The problem
Maintaining your own keyboard layouts required forking the large QMK repository.
The fork becomes heavy to keep in sync.

## What it actually does
You fork this template and store your keymaps in `keyboards/`, `layouts/` or `users/`.
`qmk userspace-add` registers the targets in `qmk.json`.
Compilation is done locally or through GitHub Actions, which publishes the firmware in Releases.

## How it is wired
```mermaid
flowchart TD
  K["keyboards/ keymaps"] --> M["Makefile"]
  L["layouts/ keymaps"] --> M
  U["users/ code partagé"] --> M
  J["qmk.json cibles de build"] --> M
  D[".devcontainer/devcontainer.json"] --> S[".devcontainer/setup.sh"]
```

## Trying it
```bash
qmk config user.overlay_dir="$(realpath qmk_userspace)"
qmk new-keymap
qmk userspace-list
qmk userspace-compile
```

## Cost and gotchas
Free (GPL-2.0). You must first run `qmk setup`; online compilation goes through a GitHub account.
A new keyboard still requires forking the main repository.

## What it is not
It is not the QMK firmware, only an external layer.
Vendor forks that have not been updated do not yet handle the external userspace.

## Alternatives
- qmk/qmk_firmware: the main repository, mandatory for writing the firmware of a new keyboard.

## For you
Skip, unless you customize a QMK keyboard: nothing for data or AI.
