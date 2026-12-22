---
schema: 1
depot: PSP-Archive/ARK-4
source_readme_sha: de85ae186f4662b6
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, archivé]
verdict: ignorer
---

# PSP-Archive/ARK-4

> **Firmware** personnalisé pour PSP et PS Vita, pour amateurs de consoles et de homebrew.

## Le problème
Le firmware officiel ne permet pas de lancer homebrews et plugins.

## Ce que ça fait vraiment
Des chargeurs modifient le système au démarrage, puis des modules gèrent les images ISO, les correctifs de jeux et le menu. Propose une installation temporaire ou permanente et des mises à jour en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  L["loader/live et perma"] --> R["loader/rebootex"]
  R --> S["core/systemctrl"]
  S --> I["core/inferno"]
  S --> V["core/vshctrl"]
  S --> G["core/stargate"]
  C["common/"] --> S
```

## Essayer
Aucune commande documentée : copier les dossiers ARK sur la carte mémoire puis lancer ARK Loader.

## Coût et pièges
Risque de rendre la console inutilisable, sans garantie. PS Vita requiert les firmwares 3.60 à 3.74 et un accès natif.

## Ce que ce n'est pas
N'est plus maintenu : le développement est passé à ARK-5. Ce n'est pas un émulateur.

## Alternatives
ARK-5 : successeur officiel.

## Pour toi
À ignorer : dépôt archivé sur une console ancienne, sans lien avec la data ou l'IA.

