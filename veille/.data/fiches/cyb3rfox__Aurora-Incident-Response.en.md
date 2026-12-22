# cyb3rfox/Aurora-Incident-Response

> Desktop application that documents incident response investigations, for security analysts.

## The problem
Tracking an investigation in a large spreadsheet makes you lose sight of findings, tasks and gaps.

## What it actually does
An Electron application in JavaScript that records findings and tasks, shows a timeline and lateral movements, imports and exports CSV, and integrates with MISP and VirusTotal. Shared files are handled with a lock and automatic saving.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.js"] --> IDX["src/index.html"]
  IDX --> GUI["gui_definitions.js"]
  GUI --> CTRL["controller.js"]
  CTRL --> DATA["data.js"]
  IMP["import.js"] --> DATA
  CTRL --> MISP["misp.js"]
  CTRL --> VT["virustotal.js"]
```

## Trying it
```bash
git clone https://github.com/cyb3rfox/Aurora-Incident-Response
cd Aurora-Incident-Response/src
npm install electron@4.0.6
node_modules/.bin/electron .
```

## Cost and gotchas
Free, Apache-2.0. The project is run in spare time, on Electron 4.0.6, very old, and without updates since 2023.

## What it is not
It is neither an evidence collection tool nor a SIEM: you enter what you found elsewhere.

## Alternatives
None named in the README.

## For you
Skip: outside a data profile, and the aged Electron base poses a risk for investigation data.
