# zhanghai/MaterialFiles

> **Open-source Android file manager** in Material Design style.

## The problem
Widespread file managers are often proprietary, even when you give them root.

## What it actually does
Breadcrumb navigation, archives, root access.
FTP, SFTP, SMB and WebDAV servers.
Handles symbolic links, permissions and SELinux context through Linux system calls.

## How it is wired
```mermaid
flowchart TD
  G["app/build.gradle"] --> SRC["app/src"]
  C["app/CMakeLists.txt : natif"] --> SRC
  M["mime/generate-code.sh"] --> SRC
  A["art/generate-png.sh"] --> SRC
  U["utils : thèmes"] --> SRC
  F["fastlane/metadata"] --> G
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, Android 5.0 minimum.

## What it is not
Not a replacement for Android's DocumentsUI, which it depends on for SD card access.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a mobile utility, unrelated to your job.
