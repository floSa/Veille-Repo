# anmaped/openfang

> **Alternative firmware for cameras with an Ingenic T20 chip, for tinkerers.**

## The problem
These cheap cameras depend on the manufacturer's firmware and cloud.

## What it actually does
Builds with Buildroot a kernel, a U-Boot and a patched file system.
At boot, launches a lighttpd web server, CGIs and motion detection.
Includes an RTSP server.

## How it is wired
```mermaid
flowchart TD
  dk["Dockerfile"] --> bs["buildopenfang.sh"]
  bs --> bc["buildroot.config"]
  bc --> kc["kernel.config"]
  bs --> ri["fs/etc/init.d/rcS"]
  ri --> lt["lighttpd.conf"]
  lt --> cg["cgi-bin/api.cgi"]
```

## Trying it
No command in the README; it points to the installation and Docker build guides.

## Cost and gotchas
T20 hardware required; flashing can render the camera unusable.
Last push in June 2022.

## What it is not
Not T10 compatible at this stage, nor with the old ARM XiaoFang.
Not recently maintained.

## Alternatives
- EliasKotlyar/Xiaomi-Dafang-Hacks: recommended for T10 cameras.
- samtap/fang-hacks: for the classic XiaoFang with an ARM processor.

## For you
Skip: old firmware for specific hardware; an RTSP stream can be obtained otherwise for vision work.
