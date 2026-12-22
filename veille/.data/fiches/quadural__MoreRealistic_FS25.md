---
schema: 1
depot: quadural/MoreRealistic_FS25
source_readme_sha: 63e4186e571a8eba
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# quadural/MoreRealistic_FS25

> **Mod de physique** réaliste pour Farming Simulator 25, destiné aux joueurs exigeants sur la conduite.

## Le problème
La conduite du jeu de base est jugée irréaliste par l'auteur : boîtes, traction, masses.
Les vitesses de travail et de moisson ne reflètent pas la réalité.

## Ce que ça fait vraiment
Remplace par des scripts Lua la mécanique du jeu : résistance au roulement, pneus, gravité, transmissions.
Fournit des XML de pneus, cultures et véhicules.
Fait dépendre la vitesse des moissonneuses du débit de récolte et de la puissance.
La CI vérifie que le ZIP livré correspond aux sources.

## Comment c'est branché
```mermaid
flowchart TD
  desc["modDesc.xml"] --> scripts["scripts Lua"]
  desc --> data["data XML"]
  scripts --> data
  help["help/tractorConversion.xml"] --> data
  test["tools/Test-ModPackage.ps1"] --> desc
```

## Essayer
Aucune commande documentée : télécharger `MoreRealistic.zip`, le copier sans l'extraire dans le dossier `mods` du jeu, puis le sélectionner.

## Coût et pièges
Demande Farming Simulator 25. Le ZIP « Download ZIP » de GitHub n'est pas installable.
Ne pas renommer le fichier : des intégrations tierces s'en servent comme identifiant.

## Ce que ce n'est pas
Pas un mod fini : version alpha, sans promesse de mises à jour.
Ne convertit pas tout le matériel du jeu ni des extensions.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : mod de jeu sans licence déclarée, rien à reprendre pour un travail data ou IA.

