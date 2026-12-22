---
schema: 1
depot: KieronQuinn/Smartspacer
source_readme_sha: eeab7d76ff05f9e2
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

# KieronQuinn/Smartspacer

> Widget Android personnalisable qui remplace ou enrichit « At a Glance », sans root.

## Le problème
Le bandeau « At a Glance » des Pixel est peu configurable et réservé au lanceur d'origine.
Les informations venant d'autres applications n'y entrent pas.

## Ce que ça fait vraiment
Fournit un widget compatible avec tout lanceur, qui affiche le contenu d'At a Glance.
Agrège les données de plugins, installables depuis un dépôt intégré à l'application.
Affiche ou masque des informations selon des conditions de contexte (salle de sport, magasin).
Propose un écran étendu avec widgets et raccourcis. Un SDK permet d'écrire plugins et clients.

## Comment c'est branché
```mermaid
flowchart TD
  AP["app/src"] --> SC["sdk-core"]
  AP --> SP["sdk-plugin"]
  AP --> SCL["sdk-client"]
  AP --> SS["systemstubs"]
  SP --> SC
  SCL --> SC
  SM["sdk-sample"] --> SP
```

## Essayer
Aucune commande documentée. L'installation passe par les releases GitHub ou Obtainium.

## Coût et pièges
Gratuit. Améliorer le bandeau natif de l'écran d'accueil et de verrouillage d'un Pixel exige Shizuku.
La licence GPL-3.0 s'impose à toute réutilisation du code.

## Ce que ce n'est pas
Ce n'est pas un lanceur ni une modification système avec root.
L'intégration poussée reste propre aux Pixel ; ailleurs, on utilise le widget.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est une personnalisation d'Android, sans traitement de données réutilisable.

