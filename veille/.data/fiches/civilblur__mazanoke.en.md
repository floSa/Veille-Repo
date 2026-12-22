# civilblur/mazanoke

> **Image optimizer** running in the browser, self-hostable, so that nothing is sent online.

## The problem
Free image compression services receive your files, along with their metadata.

## What it actually does
Compresses, resizes and converts between JPG, PNG, WebP and ICO, and from HEIC, AVIF, TIFF, GIF, SVG.
On-device processing, EXIF data removal, works offline.

## How it is wired
```mermaid
flowchart TD
  H["index.html"] --> SW["service-worker.js"]
  M["manifest.json"] --> SW
  CO["compose.yaml"] --> D["Dockerfile"]
  D --> NG["config/nginx.conf"]
  BA["basicauth.sh"] --> NG
  NG --> H
```

## Trying it
The README gives a Compose file with the `ghcr.io/civilblur/mazanoke:latest` image on port 3474, or opening `index.html` directly.

## Cost and gotchas
Free. Docker is optional.

## What it is not
It is not command-line batch processing nor a library for a pipeline.
GPL-3.0 license.

## Alternatives
None named in the README as a replacement.

## For you
Worth watching to convert sensitive images without exposing them; for a dataset, prefer a script.
