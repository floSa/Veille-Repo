---
schema: 1
depot: opnsense/core
source_readme_sha: 0df745e2136f60b0
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# opnsense/core

> **Interface et gestion système** du pare-feu OPNsense, basé sur FreeBSD.

## Le problème
Administrer un pare-feu en ligne de commande est lent et risqué.

## Ce que ça fait vraiment
Code de l'interface web MVC en PHP, des services et gabarits de configuration, avec scripts Python et cibles Makefile pour empaqueter, mettre à jour et vérifier le style.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["src/opnsense/mvc"] --> LIB["mvc/app/library"]
  LIB --> SV["src/opnsense/service"]
  CF["service/conf"] --> SV
  TP["service/templates"] --> SV
  T["mvc/tests"] --> GUI
```

## Essayer
```bash
make package
make lint
make style
```

## Coût et pièges
Le build complet passe par le dépôt opnsense/tools. Une machine virtuelle OPNsense est conseillée pour développer.

## Ce que ce n'est pas
Pas l'image d'installation ni une application autonome : c'est le cœur d'un système dédié.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : administration réseau ; utile seulement pour sécuriser une infrastructure personnelle.

