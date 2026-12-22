# connectbot/connectbot

> SSH client for Android, for connecting to remote servers over an encrypted link.

## The problem
From a phone, acting on a server requires a reliable SSH client.
Without it, you have to wait until you get back to a computer.

## What it actually does
Opens remote shell sessions in a terminal emulator maintained by the same author.
Relies on Kotlin libraries for SSH (authentication, SFTP, port forwarding) and Telnet.
Handles security keys through CTAP2 modules and includes a mosh module.
Two variants: `google` with Google Play Services, `oss` which bundles the cryptographic provider.

## How it is wired
```mermaid
flowchart TD
  AS["app/src"] --> SCH["app/schemas"]
  AS --> CM["app/CMakeLists.txt"]
  AS --> C2A["ctap2-android"]
  C2A --> C2["ctap2"]
  AS --> MO["mosh"]
  BL["build-logic"] --> AS
```

## Trying it
```bash
./gradlew build
```

## Cost and gotchas
Free. Compiling requires the Android SDK (`ANDROID_SDK_HOME`).
After an update through Google Play, you can no longer go back to the GitHub APKs because of key rotation.

## What it is not
It is neither a desktop client nor an SSH server.
The `main` branch develops 1.12, in alpha; fixes go to 1.11.

## Alternatives
No alternative named in the README.

## For you
Keep it handy to monitor a training run or a server from Android, of no interest beyond that.
