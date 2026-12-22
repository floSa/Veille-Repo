# lyqht/mini-qr

> **Web application** to create styled QR codes and read them, for everyone.

## The problem
Many online QR code generators offer little customisation.

## What it actually does
Colours, logo, frame, error correction level, PNG, JPG, SVG or text export.
Scanning by camera or image, batch export from a CSV, templates for Wi-Fi, vCard, SEPA and others.
Installable as a PWA, more than thirty languages, self-hostable.

## How it is wired
```mermaid
flowchart TD
  APP["App.vue"] --> CR["QRCodeCreate.vue"]
  APP --> SC["QRCodeScan.vue"]
  CR --> ST["StyledQRCode.vue"]
  ST --> CORE["core.ts"]
  CORE --> MAT["matrix.ts"]
  MAT --> SVG["render/svg.ts"]
  CR --> CSV["csvBatchProcessing.ts"]
```

## Trying it
No command in the README; an online demo exists and SELF_HOSTING.md describes the Docker installation.

## Cost and gotchas
Free, GPL-3.0: be careful if you integrate the code into a closed product.

## What it is not
Not a dynamic QR code or scan tracking service (not documented).
The internal rendering library is not presented as a separate package.

## Alternatives
None named in the README.

## For you
Occasionally useful for batch-generating QR codes without a third-party service; not a data tool to adopt.
