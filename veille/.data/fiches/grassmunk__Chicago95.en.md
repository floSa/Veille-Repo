# grassmunk/Chicago95

> Complete **Windows 95 theme** for the XFCE desktop on Linux.

## The problem
Existing retro themes were inconsistent from one graphical toolkit to another.
This one aims for a uniform look.

## What it actually does
Provides GTK2, 3 and 4 themes, icons, cursors, fonts, sounds and a Plymouth boot theme.
An installer copies the elements into the system.
The Chicago95 Plus! tool installs Windows 95, 98, ME and XP themes.
Theme for oh-my-zsh and partial LibreOffice icons.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> INS["installer.py"]
  INS --> THM["Theme/Chicago95"]
  INS --> ICO["Icons"]
  INS --> CUR["Cursors"]
  INS --> SND["sounds/Chicago95"]
  PLUS["ChicagoPlus.py"] --> THM
```

## Trying it
No command in the README: see INSTALL.md, with an automatic installer.

## Cost and gotchas
Free; requires Xfce 4.12 to 4.16, GTK 3.22 or 3.24 and a compositor.
No license declared at repository level.

## What it is not
Not for GNOME or KDE, apart from login elements.
HiDPI support is partial.

## Alternatives
not documented in the README.

## For you
Skip: nostalgic desktop skinning, with no effect on your work.
