# nextcloud/desktop

> Desktop application that syncs the files of a Nextcloud server on Windows, macOS, Linux.

## The problem
Without a client, Nextcloud files are transferred by hand through the browser. Local copies quickly diverge.

## What it actually does
The `libsync` engine detects changes and syncs files with the server. It is driven by a Qt interface or a command-line client. Extensions integrate it into the file explorers of the various systems. The code is C++ built with CMake.

## How it is wired
```mermaid
flowchart TD
  GUI["src/gui"] --> SYNC["src/libsync"]
  CMD["src/cmd"] --> SYNC
  SYNC --> CS["src/csync"]
  SYNC --> COM["src/common"]
  SHI["shell_integration"] --> GUI
```

## Trying it
The client is installed from the official page. For a test server:
```bash
docker run --rm --publish 8080:80 --env SQLITE_DATABASE=nextcloud.sqlite --env NEXTCLOUD_ADMIN_USER=admin --env NEXTCLOUD_ADMIN_PASSWORD=admin nextcloud
```

## Cost and gotchas
You need a Nextcloud server, self-hosted or rented. Building requires Qt6, OpenSSL, SQLite and CMake.

## What it is not
It is not the server. It is not a dataset versioning tool.

## Alternatives
None named in the README.

## For you
Skip it unless your team already uses Nextcloud: then it is just a client to install, not a watch topic.
