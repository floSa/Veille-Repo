# AdAway/AdAway

> An **ad blocker** for Android, through a hosts file or a local VPN.

## The problem
Ads and trackers show up in mobile apps and browsers.

## What it actually does
Blocks domains from hosts sources that you add yourself.
Works through the hosts file (with root) or a local VPN.
Updates sources, backs up settings, lets you exclude applications.
Native tcpdump and webserver modules as extras.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> SCH["app/schemas"]
  APP --> TCP["tcpdump/jni"]
  APP --> WEB["webserver/jni"]
  APP --> SEN["sentrystub"]
  CERT["Resources/certificate"] --> WEB
```

## Trying it
No command in the README: install the APK from adaway.org or F-Droid.

## Cost and gotchas
Free, Android 8 minimum. Hosts file mode requires a rooted device.
Bug reports and telemetry only on voluntary activation.

## What it is not
Not a VPN that encrypts or hides your traffic. Domain blocking does not remove all ads.

## Alternatives
None named in the README.

## For you
Skip it for your professional watch: personal comfort on a phone, nothing for data.
