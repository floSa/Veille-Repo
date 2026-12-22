---
schema: 1
depot: Taiizor/Sucrose
source_readme_sha: 71e061bcdb136f4d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Taiizor/Sucrose

> **Moteur de fonds d'écran** animés et interactifs pour Windows.

## Le problème
Windows n'anime pas nativement le bureau avec des vidéos, des pages web ou des applications.

## Ce que ça fait vraiment
Fonds en GIF, vidéo, URL, web, YouTube ou application, sur plusieurs écrans.
API audio et système pour réagir au son ou afficher l'état de la machine.
Pause en plein écran ou sur batterie, création et partage via une boutique intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  S["Sucrose.slnx"] --> L["src/Library"]
  S --> P["src/Project"]
  L --> SH["src/Shared"]
  P --> L
  PS[".build/Sucrose.ps1"] --> B["src/Bundle"]
  B --> PK[".packages"]
  LOC[".localize"] --> SH
```

## Essayer
Aucune commande documentée dans le README : installation par Microsoft Store ou GitHub.

## Coût et pièges
Gratuit, Windows avec .NET ou .NET Framework 4.8. Des fonds web ou applicatifs tiers consomment des ressources et exécutent du code.

## Ce que ce n'est pas
Pas un outil multiplateforme. L'optimisation de performance annoncée n'est pas chiffrée.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : personnalisation de bureau, sans usage professionnel.

