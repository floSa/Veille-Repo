# emanuele-f/PCAPdroid

> **Android app** that captures and analyses the traffic of other apps, without root.

## The problem
Without root, you cannot see what the apps on a phone send over the network, or to which servers.

## What it actually does
Simulates a local VPN: the data stays on the device.
Logs connections per app, with DNS, TLS and HTTP, country and ASN.
Exports to PCAP or to Wireshark, decrypts TLS and exports requests as HAR.
The firewall, malware detection and the PCAPng format are paid.

## How it is wired
```mermaid
flowchart TD
  AB["app/build.gradle"] --> SRC["app/src Java et JNI"]
  SRC --> PCAP["submodules/libpcap"]
  SRC --> NDPI["submodules/nDPI"]
  SRC --> MM["MaxMind-DB-Reader-java"]
  MITM["tools/pcapdroid_mitm.py"] --> SRC
```

## Trying it
```bash
git submodule update --init
```
The app installs from F-Droid or the stores.

## Cost and gotchas
Free, with paid features. TLS decryption relies on mitmproxy and does not work with all apps. Building requires Android Studio, the NDK and CMake 3.22.1.

## What it is not
It is not an anonymisation VPN: no remote server is used. Capturing other people's traffic without consent may be illegal.

## Alternatives
No alternative named in the README.

## For you
Handy for checking what a mobile app sends or debugging a call to a model API, but outside your core job.
