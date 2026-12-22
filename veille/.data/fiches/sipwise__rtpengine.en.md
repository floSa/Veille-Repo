# sipwise/rtpengine

> **Proxy** for RTP and UDP media streams, for SIP telephony operators using Kamailio.

## The problem
Getting voice and video streams across NAT, encryption and different networks requires a dedicated media relay.

## What it actually does
Relays and rewrites SDP, handles ICE, SRTP/DTLS, RTCP multiplexing and transcoding.
Can delegate forwarding to the kernel, with a userspace fallback.
A separate daemon records and mixes the streams.

## How it is wired
```mermaid
flowchart TD
  CTRL["control_ng.c"] --> CALL["call.c"]
  CALL --> SDP["sdp.c"]
  CALL --> MS["media_socket.c"]
  MS --> CODEC["codec.c"]
  MS --> KRN["daemon/kernel.c"]
  KRN --> KMOD["nft_rtpengine.c"]
  CALL --> REC["recording-daemon/main.c"]
```

## Trying it
No command in the README: see the build and installation documentation on Read-the-Docs.

## Cost and gotchas
Free, but Linux only and designed to sit behind a SIP proxy; the kernel module has to be built.

## What it is not
Not a SIP server or a PBX.
ZRTP is not handled, it only passes through.

## Alternatives
Not named as repos in the README.

## For you
Skip unless you are wiring voice AI onto a SIP infrastructure; in that case, it deserves a second look.
