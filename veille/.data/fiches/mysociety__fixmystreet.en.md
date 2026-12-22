# mysociety/fixmystreet

> **Reporting platform** for street problems, for associations and local authorities.

## The problem
A resident does not know which authority to notify about a pothole or a broken streetlight.

## What it actually does
The user locates the problem on a map, the platform determines the authority and sends the report by email or Open311.
Reports are public, open to comments, with email or RSS alerts.
Per-authority adaptations add their asset layers to the map.

## How it is wired
```mermaid
flowchart TD
  R["Habitant"] --> UI["fixmystreet.js"]
  R --> Map["map-OpenLayers.js"]
  Map --> Rt["Routage vers l'autorité"]
  UI --> Rt
  Rt --> Send["Envoi e-mail ou Open311"]
  A["assets.js"] --> Map
```

## Trying it
```bash
vagrant up
script/server
script/test
```
`script/update` updates the working copy.

## Cost and gotchas
Free, but an installation requires hosting, administrative boundary data and authority contacts. License to be checked.

## What it is not
Not a turnkey tool for any country without configuration. Does not solve problems, it forwards them. The README does not describe the server architecture.

## Alternatives
None named in the README.

## For you
Watch: its geolocated reports and Open311 are a good model of civic data, without any AI component.
