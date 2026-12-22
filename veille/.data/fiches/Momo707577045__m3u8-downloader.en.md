# Momo707577045/m3u8-downloader

> **A web page that downloads m3u8 videos**, segment by segment, directly in the browser.

## The problem
An HLS stream video is split into many `.ts` segments that a simple link cannot save.

## What it actually does
Reads the `.m3u8`, downloads the segments ten at a time in parallel and assembles them into one file.
Lets you retry failed segments, decrypts standard AES and converts to MP4.
A Tampermonkey script injects the tool into the video page to get around CORS restrictions.

## How it is wired
```mermaid
flowchart TD
  user["m3u8-downloader.user.js"] --> idx["index.html"]
  idx --> vue["vue.js"]
  idx --> aes["aes-decryptor.js"]
  idx --> mux["mux-mp4.js"]
  idx --> ss["StreamSaver.js"]
  ss --> sw["serviceWorker.js"]
```

## Trying it
No command: open the tool's page (Chrome recommended), paste the m3u8 link found in the network tab.

## Cost and gotchas
Free, with no declared license. Encryption schemes specific to the big platforms are not handled.
Pasting code into a site's console is a risk, and downloading may infringe copyright.

## What it is not
It is not a DRM bypass nor a command-line tool.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: no license, and poorly suited to automated, traceable data collection.
