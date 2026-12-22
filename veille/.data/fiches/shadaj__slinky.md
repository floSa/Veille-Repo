---
schema: 1
depot: shadaj/slinky
source_readme_sha: b9d60dfe556d09ab
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# shadaj/slinky

> **Framework** pour écrire des applications React en Scala, pour développeurs Scala.

## Le problème
Utiliser React depuis Scala.js demande des façades et des conversions de types.
Sans outil, l'écriture diffère fortement de l'ES6.

## Ce que ça fait vraiment
Il permet d'écrire des composants React en Scala avec une API proche de React.
Il convertit automatiquement les types vers d'autres bibliothèques React.
Il vise le web, React Native, React 360 et Electron, avec rechargement à chaud.

## Comment c'est branché
```mermaid
flowchart TD
  CO["Component.scala"] --> RE["facade/React.scala"]
  WEB["ReactDOM.scala"] --> CO
  NAT["native/View.scala"] --> CO
  HOT["ReactProxy.scala"] --> RW["readWrite"]
  GEN["Generator.scala"] --> WEB
  TS["tests"] --> CO
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à slinky.dev.

## Coût et pièges
Gratuit, MIT. Dernier push en mars 2025.
La prise en main passe par le site externe.

## Ce que ce n'est pas
Ce n'est pas un remplacement de React : il s'appuie dessus.
Ce n'est pas un framework serveur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sauf si une interface doit être écrite en Scala, ce qui est rare en data.

