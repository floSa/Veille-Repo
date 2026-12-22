---
schema: 1
depot: jaywcjlove/DevHub
source_readme_sha: efdffce4da0fc333
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# jaywcjlove/DevHub

> **Boîte** à outils hors ligne pour développeurs sous macOS, en une seule application.

## Le problème
Formater un JSON ou décoder un JWT pousse vers des sites web à qui l'on confie des données sensibles.

## Ce que ça fait vraiment
Regroupe encodage, formatage, JWT, regex, hachage, QR codes, images, requêtes API et dates.
S'intègre à Raycast ou au terminal par schéma d'URL.
Le dépôt ne contient pas le code de l'application, seulement sa présentation et ses textes légaux.

## Comment c'est branché
Schéma simplifié d'après le contenu du dépôt.
```mermaid
flowchart TD
  R["README.md"] --> RZ["README.zh.md"]
  R --> CH["CHANGELOG.md"]
  R --> FB["feedback.md"]
  R --> PP["privacy-policy.md"]
  RN["renovate.json"] --> R
```

## Essayer
```bash
open "devhub://qrCodeEventGenerator"
```

## Coût et pièges
Le README ne documente ni prix ni procédure d'installation.
macOS seulement, application à installer au préalable ; code non auditable.

## Ce que ce n'est pas
Pas un projet open source malgré sa présence sur GitHub.
Ne remplace pas un IDE.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire propriétaire réservé au Mac, dont le code ne peut pas être vérifié.

