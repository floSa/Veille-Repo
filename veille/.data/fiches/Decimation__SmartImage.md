---
schema: 1
depot: Decimation/SmartImage
source_readme_sha: ba129fa7c70bc2c5
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# Decimation/SmartImage

> **Recherche d'image inversée** sur plusieurs moteurs, en console ou avec interface graphique.

## Le problème
Retrouver la source d'une image oblige à la soumettre moteur par moteur.

## Ce que ça fait vraiment
Envoie l'image à un service d'hébergement, puis interroge les moteurs de recherche et agrège les résultats.
Entrée par texte, glisser-déposer, presse-papiers, menu contextuel ou ligne de commande.
Trois interfaces : console, WPF et Avalonia.

## Comment c'est branché
```mermaid
flowchart TD
  RDX["SmartImage.Rdx console"] --> SC["SearchClient.cs"]
  UI["SmartImage.UI WPF"] --> SC
  SC --> UP["Engines/Upload"]
  UP --> SE["Engines/Search"]
  SE --> RES["SearchResult.cs"]
  SE --> FS["FlareSolverrClient.cs"]
```

## Essayer
Aucune commande documentée ; le README renvoie au wiki.

## Coût et pièges
L'image est téléversée chez un tiers : à éviter pour des images confidentielles.
Aucune licence déclarée, la réutilisation du code n'est pas autorisée par défaut.

## Ce que ce n'est pas
Ce n'est pas un moteur de recherche local ni un modèle de similarité d'images.
Il dépend de la disponibilité des moteurs externes.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car ce n'est pas réutilisable dans un pipeline sans licence et cela repose sur des services tiers.

