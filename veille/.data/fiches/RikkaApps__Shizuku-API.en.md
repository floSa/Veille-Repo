# RikkaApps/Shizuku-API

> **Android API to run code with shell or root rights through Shizuku.**

## The problem
Some Android operations require rights the application does not have.
Launching text commands is fragile.

## What it actually does
The application obtains a Binder from Shizuku or Sui, then asks the user for authorization.
It relays system calls or launches a UserService in Java or native code.
The rights are those of ADB or root depending on how it was started.

## How it is wired
```mermaid
flowchart TD
  aidl["aidl/"] --> api["api/ : Shizuku"]
  sh["shared/"] --> api
  aidl --> srv["server-shared/"]
  api --> prov["provider/"]
  prov --> demo["demo/"]
  aidl --> rish["rish/"]
```

## Trying it
No command documented: add the Gradle dependency `dev.rikka.shizuku:api`.

## Cost and gotchas
The user must install Shizuku or Sui; without root, Shizuku has to be restarted through adb at every boot.
The maintainer warns that you need to know how to read the Android source code.

## What it is not
It is not a way to obtain root.
ADB rights are markedly lower than root rights.

## Alternatives
No alternative named in the README.

## For you
Skip: useful only to the advanced Android developer, outside data / AI.
