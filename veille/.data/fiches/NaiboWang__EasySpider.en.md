# NaiboWang/EasySpider

> Desktop software for designing no-code web scraping robots, for non-developers.

## The problem
Writing a scraper requires code and debugging. Without a visual tool, a non-technical analyst cannot automate collection.

## What it actually does
You select elements in a page, the software detects similar blocks and builds a task flow (loops, clicks, conditions) saved as JSON. Tasks are then launched from the interface or the command line. The README also mentions OCR, rotating IPs, scheduling, MySQL writing and custom JS.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> UI["ElectronJS Interface"]
  UI --> T["Task Files ElectronJS/tasks"]
  T --> E["ExecuteStage easyspider_executestage.py"]
  E --> C["myChrome.py"]
  E --> X["Extension manifest_v3"]
  UI --> EX["Examples"]
```

## Trying it
```bash
# Aucune commande documentée dans l'extrait : télécharger la dernière version
# depuis la page Releases, puis importer un exemple du dossier Examples
# dans le dossier tasks (renommé avec un nombre > 0) et l'ouvrir dans l'application.
```

## Cost and gotchas
Free, including for commercial use. Per-OS binaries to download. Protected targets (captcha, login) require manual tweaks; the README forbids government sites and disclaims all liability.

## What it is not
Not a Python library to import: it is a desktop application with an Electron GUI. The AGPL-3.0 license requires source code disclosure if you expose it as a service. Part of the docs is in Chinese.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful for prototyping data collection without coding, but the AGPL and the visual flow limit integration into a versioned MLOps pipeline.
