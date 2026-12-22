# pppscn/SmsForwarder

> **Android app** that relays SMS, calls and notifications to messaging services, for secondary phones.

## The problem
SMS and codes received on a phone set aside stay invisible.
You have to check it by hand.

## What it actually does
Monitors SMS, incoming calls and app notifications, then forwards them according to rules.
Targets: DingTalk, WeChat Work and Feishu bots, email, Bark, webhook, Server酱, PushPlus, SMS.
A server mode lets you send SMS or check contacts and battery remotely (V3.0).
Automated tasks and shortcuts have been added since v3.3.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle"] --> BLD["app/build.gradle"]
  VER["versions.gradle"] --> BLD
  CHN["app/channel"] --> BLD
  BLD --> SRC["app/src"]
  LIB["app/libs/frpclib.aar"] --> SRC
```

## Trying it
No documented command: download the APK from the GitHub releases or the Gitee mirror.

## Cost and gotchas
Android 4.4 to 13.0 announced. The app sends highly sensitive data (codes received by SMS) to third-party services.
The README restricts use to testing and study, forbids commercial use and mentions version reporting to Umeng.

## What it is not
Not an enterprise SMS gateway, nor a legally guaranteed tool: the author disclaims all liability.
The non-commercial use clause contradicts the spirit of the BSD license.

## Alternatives
- TranspondSms: the prototype the project grew from.

## For you
Skip it: unrelated to data or MLOps, and entrusting SMS to a relay requires a level of trust that nothing here establishes.
