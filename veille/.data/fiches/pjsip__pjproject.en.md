# pjsip/pjproject

> **C library** for audio and video communication over SIP, for telephony developers.

## The problem
Implementing SIP, RTP and NAT traversal yourself is long and tricky.

## What it actually does
Implements SIP, SDP, RTP, STUN, TURN and ICE.
High-level API in C, C++, Java, C# and Python.
Runs from desktop to embedded and mobile.

## How it is wired
```mermaid
flowchart TD
  PL["pjlib"] --> UT["pjlib-util"]
  UT --> NAT["pjnath"]
  UT --> SIP["pjsip"]
  NAT --> MED["pjmedia"]
  TP["third_party codecs"] --> MED
  SIP --> APP["pjsip-apps"]
  MED --> APP
```

## Trying it
No command in the README, which points to docs.pjsip.org for per-platform builds.

## Cost and gotchas
Free under GPL-2.0: check compatibility before integrating it into a closed product. Expect a native build.

## What it is not
It is not a ready-to-use telephone server or a speech recognition engine.

## Alternatives
None named in the README.

## For you
Watch it if you need to connect a voice agent to SIP telephony, thanks to its Python API.
