---
schema: 1
depot: dortania/OpenCore-Legacy-Patcher
source_readme_sha: 6aab912127306864
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# dortania/OpenCore-Legacy-Patcher

> **Outil Python** installant des macOS récents sur des Mac qu'Apple ne prend plus en charge.

## Le problème
Des Mac fonctionnels, jusqu'à ceux de 2007, sont privés des nouvelles versions du système.

## Ce que ça fait vraiment
Génère une configuration OpenCore et applique des correctifs système : graphismes, wifi, USB et autres, avec mises à jour OTA natives. Une interface wx pilote la construction EFI et les correctifs à partir de jeux de données et de fichiers fournis.

## Comment c'est branché
```mermaid
flowchart TD
  E["application_entry.py"] --> G["wx_gui/"]
  G --> EFI["efi_builder/"]
  G --> SP["sys_patch/"]
  EFI --> D["datasets/"]
  SP --> D
  EFI --> K["payloads/Kexts"]
  CI["ci_tooling"] --> E
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide et à la compilation depuis les sources.

## Coût et pièges
Gratuit. Processeur Penryn minimum, uniquement installation propre ou mise à niveau. Support officiel de Big Sur à Sonoma selon la note, Sequoia étant aussi listé.

## Ce que ce n'est pas
Pas une solution prise en charge par Apple : les correctifs système peuvent casser à une mise à jour. Les installations déjà patchées par d'autres outils ne sont pas reprises.

## Alternatives
- dosdude1 (correctifs) : recommandés par le README pour Mojave et Catalina.

## Pour toi
À ignorer sauf vieux Mac à prolonger, car aucun lien avec la data ou l'IA.

