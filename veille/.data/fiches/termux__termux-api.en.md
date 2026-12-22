# termux/termux-api

> **Android application** that exposes the phone's APIs to Termux command-line scripts.

## The problem
From an Android terminal, the phone's functions are not accessible to scripts.

## What it actually does
The client binary opens two sockets and passes them to an Android broadcast receiver.
The application connects input and output to the relevant API class.
The client scripts are provided by the `termux-api` package.

## How it is wired
```mermaid
flowchart TD
  CLI["client termux-api"] --> RCV["TermuxApiReceiver"]
  RCV --> SRC["app/src"]
  SRC --> OUT["socket de sortie"]
  OUT --> CLI
  ABG["app/build.gradle"] --> SRC
  KEY["testkey_untrusted.jks"] --> ABG
```

## Trying it
```bash
/system/bin/am broadcast ${BROADCAST_RECEIVER} --es socket_input ${INPUT_SOCKET} --es socket_output ${OUTPUT_SOCKET}
```
This is the internal mechanism as described; the application is installed from F-Droid.

## Cost and gotchas
It must be signed with the same key as Termux; changing installation source requires uninstalling everything.
309 open issues in the catalog.

## What it is not
Not standalone: without the main Termux application, it is useless.
No license declared according to the catalog.

## Alternatives
None named in the README.

## For you
No data or AI interest, unless you automate the sensors of an Android phone.
