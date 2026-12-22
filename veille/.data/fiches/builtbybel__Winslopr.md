---
schema: 1
depot: builtbybel/Winslopr
source_readme_sha: 7d70ef5f994282ee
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

# builtbybel/Winslopr

> Outil Windows qui règle le système par des ajustements lisibles et réversibles.

## Le problème
Régler Windows passe par le registre, les stratégies de groupe ou des scripts trouvés sur des forums.
Les optimiseurs en un clic changent tout sans le dire.

## Ce que ça fait vraiment
Présente des réglages classés et inspectables : interface, barre des tâches, vie privée, IA, explorateur, jeu.
Chaque réglage est réversible.
Des fichiers ini et des scripts PowerShell dans `plugins/` et `store/` étendent les fonctions.
Le README servi ici parle de FluentTweaker, le successeur.

## Comment c'est branché
```mermaid
flowchart TD
  APP["App.xaml.cs"] --> VIEWS["Views"]
  VIEWS --> FEAT["FeatureLoader"]
  INI["Wintweak2.ini"] --> FEAT
  PLUG["plugins ps1"] --> FEAT
  STORE["store"] --> PLUG
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, interface WinUI 3 sous Windows. Le code du dépôt est rangé dans un dossier nommé « Archived ».
Relire les scripts avant de les appliquer : ils modifient le système.

## Ce que ce n'est pas
Pas un accélérateur de jeux : l'auteur refuse les promesses de FPS.
Aucune licence déclarée, donc pas de droit de réutilisation du code.

## Alternatives
FluentCleaner, projet frère du même auteur, orienté nettoyage plutôt que réglage.

## Pour toi
À ignorer : confort de poste Windows, et la suite du projet se passe ailleurs.

