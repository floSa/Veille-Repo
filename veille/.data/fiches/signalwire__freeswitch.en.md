# signalwire/freeswitch

> **Software telephony switch** for building voice over IP services.

## The problem
Proprietary telecom switches are expensive and rigid.

## What it actually does
A core handles sessions, media and events; loadable modules bring SIP, codecs, conferencing, voicemail.
Configuration in XML, scripts in Lua or Python, external control through the Event Socket.
`mod_signalwire` allows pairing with the SignalWire cloud.

## How it is wired
```mermaid
flowchart TD
  core["switch_core.c"] --> loader["switch_loadable_module.c"]
  loader --> sofia["mod_sofia.c"]
  loader --> conf["mod_conference.c"]
  loader --> lua["mod_lua.cpp"]
  loader --> sock["mod_event_socket.c"]
  esl["libs/esl"] --> sock
```

## Trying it
No command documented in the README: it points to tutorials and example Dockerfiles.

## Cost and gotchas
The software is free, but SIP lines and services cost money. Heavy build; commercial support offered.

## What it is not
It is not a ready-to-use phone system.
The link with SignalWire is optional but promoted by its sponsor.

## Alternatives
None named in the README.

## For you
Skip unless you have a voice agent project connected to the telephone network, where it would serve as a SIP gateway.
