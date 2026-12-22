# KieronQuinn/Smartspacer

> Customisable Android widget that replaces or enhances "At a Glance", without root.

## The problem
The "At a Glance" banner on Pixel phones is barely configurable and reserved for the stock launcher.
Information from other applications does not get into it.

## What it actually does
Provides a widget compatible with any launcher, which displays the At a Glance content.
Aggregates data from plugins, installable from a repository built into the application.
Shows or hides information according to context conditions (gym, shop).
Offers an expanded screen with widgets and shortcuts. An SDK lets you write plugins and clients.

## How it is wired
```mermaid
flowchart TD
  AP["app/src"] --> SC["sdk-core"]
  AP --> SP["sdk-plugin"]
  AP --> SCL["sdk-client"]
  AP --> SS["systemstubs"]
  SP --> SC
  SCL --> SC
  SM["sdk-sample"] --> SP
```

## Trying it
No documented command. Installation goes through GitHub releases or Obtainium.

## Cost and gotchas
Free. Enhancing the native banner on a Pixel's home and lock screens requires Shizuku.
The GPL-3.0 licence applies to any reuse of the code.

## What it is not
It is neither a launcher nor a root system modification.
The deep integration remains specific to Pixels; elsewhere, you use the widget.

## Alternatives
No alternative named in the README.

## For you
Skip for a data / AI profile: it is Android customisation, with no reusable data processing.
