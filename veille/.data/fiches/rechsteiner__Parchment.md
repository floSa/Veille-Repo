---
schema: 1
depot: rechsteiner/Parchment
source_readme_sha: 1237febbd3f62afd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# rechsteiner/Parchment

> Bibliothèque iOS de navigation par pages avec menu défilant, en UIKit et SwiftUI.

## Le problème
Construire un menu à onglets synchronisé avec le balayage des pages est fastidieux.

## Ce que ça fait vraiment
Affiche des pages avec un menu à indicateur qui suit le défilement.
N'alloue les contrôleurs qu'au besoin, ce qui permet des sources de données infinies (calendrier).
Menu, indicateur et cellules sont personnalisables.

## Comment c'est branché
```mermaid
flowchart TD
  PROT["Protocols"] --> CL["Classes"]
  ST["Structs Page"] --> CL
  EN["Enums"] --> CL
  EX["Example UIKit"] --> CL
  SUI["ExampleSwiftUI"] --> ST
  TST["ParchmentTests"] --> CL
```

## Essayer
```bash
# Aucune commande shell : ajouter au Podfile
pod 'Parchment', '~> 4.0'
```

## Coût et pièges
Gratuit, iOS 12 et Xcode 14 au minimum. `reloadData()` ne fonctionne pas avec la source infinie.
Dernière mise à jour en 2024.

## Ce que ce n'est pas
Pas un composant Android ni multiplateforme.
C'est uniquement de la navigation entre pages.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS, hors du champ data et IA.

