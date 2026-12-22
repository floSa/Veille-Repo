# opengisch/QField

> **Touch version of QGIS** for collecting geographic data in the field.

## The problem
Desktop QGIS is unusable on the move, and paper entry forces re-keying.

## What it actually does
It opens QGIS projects in a touch interface, offline or connected.
Field-to-office synchronisation goes through QFieldCloud, optional, whose server is open.
It includes data entry forms and a 3D view.

## How it is wired
```mermaid
flowchart TD
  app["src/app/"] --> gui["src/gui/"]
  gui --> core["src/core/"]
  gui --> d3["src/3d/"]
  app --> sentry["src/sentry/"]
  vcpkg["vcpkg/"] --> cmake["cmake/"]
  cmake --> app
```

## Trying it
No installation command documented; to verify an APK:
```bash
apksigner verify --print-certs [filename.apk] | grep "5a7dd946a4b700c081a5bd375dbc8f0d11aa89d53832567ce5b8a92088e0e898"
```

## Cost and gotchas
Free application; the hosted QFieldCloud service is not detailed here.
The code contains Sentry error reporting.

## What it is not
It is not a replacement for QGIS for preparation and analysis.

## Alternatives
No alternative named in the README.

## For you
Keep in mind if a data project requires collecting geolocated points in the field.
