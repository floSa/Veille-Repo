---
schema: 1
depot: NuoRan/GameScrcpy
source_readme_sha: 0a0c82b9f96cfe32
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# NuoRan/GameScrcpy

> **Application Windows** pour jouer aux jeux Android au clavier, à la souris et à la manette.

## Le problème
Jouer à un jeu mobile sur grand écran sans mapping de touches est peu praticable.

## Ce que ça fait vraiment
Projette l'écran du téléphone et convertit les entrées en gestes tactiles. Des blueprints ou du TypeScript, avec reconnaissance d'image, automatisent des actions. Une assistance IA avec votre propre API et un serveur MCP local sont proposés.

## Comment c'est branché
```mermaid
flowchart TD
  UI["src/ui"] --> APP["src/app"]
  BP["src/bp"] --> APP
  SC["src/script"] --> APP
  APP --> SRV["android/server"]
  SRV --> PR["android/protocol"]
  APP --> TP["third_party"]
```

## Essayer
Télécharger l'installateur ou l'archive portable. Depuis les sources :
```bash
$env:GS_QT_DIR = 'C:\Qt\6.12.1\msvc2022_64'
. .\tools\dev-env.ps1
cmake --workflow --preset msvc-debug
```

## Coût et pièges
Windows 10 ou 11 et Android 9 ou plus, avec débogage USB activé. Binaire non signé. L'automatisation peut enfreindre les règles d'un jeu.

## Ce que ce n'est pas
Pas un émulateur : le jeu tourne sur le téléphone. L'assistant IA n'est pas gratuit, votre API est facturée.

## Alternatives
scrcpy, référence de conception, et QtScrcpy, base de la version 1.

## Pour toi
À ignorer : outil de jeu, même si l'intégration MCP est un exemple intéressant.

