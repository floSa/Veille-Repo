# Finb/Bark

> **iOS application** that receives push notifications sent with a simple HTTP request.

## The problem
Being alerted on your phone when a script finishes otherwise requires a messaging service.

## What it actually does
You copy the test URL and call it with GET or POST: the notification arrives through APNs.
Title, group, icon, sound, urgent or critical levels, encrypted message.
An extension processes then stores the messages in Realm; watch and widget read them back.

## How it is wired
```mermaid
flowchart TD
  S["Requête HTTP"] --> R["Serveur relais APNs"]
  R --> N["NotificationService.swift"]
  N --> P["Processor"]
  P --> DB["RealmConfiguration.swift"]
  W["Widget.swift"] --> DB
  VM["HomeViewModel.swift"] --> API["BarkApi.swift"]
```

## Trying it
```bash
curl "https://api.day.app/yourkey/url?url=https://www.google.com"
```
URL taken from the README examples; the key comes from the application.

## Cost and gotchas
iPhone required. By default the message goes through the public server: self-host or encrypt for sensitive content.

## What it is not
No Android application here, nor monitoring with escalation or acknowledgements.

## Alternatives
None named in the README.

## For you
Worth watching: handy for signalling the end of a training run or a pipeline failure, if you are on iPhone.
