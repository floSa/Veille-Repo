---
schema: 1
depot: psiberx/cp2077-archive-xl
source_readme_sha: e6bd461c60ff9ddf
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# psiberx/cp2077-archive-xl

> **Plugin de modding** Cyberpunk 2077 qui charge des ressources sans modifier les fichiers du jeu.

## Le problème
Des mods qui écrasent les mêmes fichiers originaux entrent en conflit.

## Ce que ça fait vraiment
Charge des fabriques d'entités et des textes de localisation personnalisés.
Modifie des textes et la visibilité de sous-maillages, ajoute des tags visuels.
Déclare les ajouts dans des fichiers `xl` et installe des hooks mémoire.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.cpp"] --> AP["Application.cpp"]
  AP --> ES["ExtensionService.cpp"]
  ES --> GA["Garment/Extension.cpp"]
  ES --> AS["ArchiveService.cpp"]
  AP --> HK["HookingAgent.cpp"]
  AS --> XL["PlayerBaseScope.xl"]
```

## Essayer
Aucune commande documentée : installer RED4ext 1.31.0+ puis extraire l'archive de la version dans le dossier du jeu.

## Coût et pièges
Demande Cyberpunk 2077 2.5 et redscript 0.5.32+.
Les mises à jour du jeu peuvent casser les hooks.

## Ce que ce n'est pas
Pas un mod de contenu : c'est un socle pour d'autres mods.
Pas officiel.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : modding de jeu en C++, sans application à la data ou à l'IA.

