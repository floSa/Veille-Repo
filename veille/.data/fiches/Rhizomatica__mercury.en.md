# Rhizomatica/mercury

> **HF software modem that carries files and messages by radio without a network.**

## The problem
Without internet, telephony or a reliable power grid, exchanging data over long distances remains difficult with a radio alone.

## What it actually does
Turns an SSB radio into a data link: waveform, error correction, retransmissions and transmit control. The application sees a TCP connection, with a VARA-compatible interface. Speed adapts to channel quality; a broadcast mode exists.

## How it is wired
```mermaid
flowchart TD
  AU["audioio/audioio.c"] --> MD["modem/freedv"]
  MD --> FR["modem/framer.c"]
  FR --> AR["datalink_arq/arq.c"]
  FR --> BC["datalink_broadcast/bcast_carousel.c"]
  AR --> TCP["data_interfaces/tcp_interfaces.c"]
  BC --> TCP
  TCP --> WS["gui_interface/websocket"]
  WS --> UI["gui_interface/fyne-ui"]
```

## Trying it
```bash
git clone https://github.com/Rhizomatica/mercury.git
cd mercury
make
sudo make install
```

## Cost and gotchas
You need a radio and an audio interface. Versions 1.9.20 and later do not connect to 1.9.19 or earlier ones. The graphical interface requires Go.

## What it is not
It is not a messaging client: you need software on top. The iOS and Android versions are pre-releases; the Apple arm64 builds have not been tested by the authors with a radio on real hardware.

## Alternatives
No comparison in the README.

## For you
Skip: a very specialised emergency radio field, far from a data or AI profile, even though the project is serious.
