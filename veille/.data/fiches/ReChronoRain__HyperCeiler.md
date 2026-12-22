---
schema: 1
depot: ReChronoRain/HyperCeiler
source_readme_sha: 1848dc95b786d564
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ReChronoRain/HyperCeiler

> **Module LSPosed** qui modifie le comportement de HyperOS sur les téléphones Xiaomi rootés.

## Le problème
HyperOS n'offre pas de réglages pour changer le comportement de ses applications système.

## Ce que ça fait vraiment
Injecte des hooks dans une longue liste d'applications système (interface, bureau, réglages, sécurité, appareil photo et autres). L'application permet d'activer les fonctions une à une puis de redémarrer la portée concernée. Cible HyperOS 3.0 sous Android 16.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/src"] --> core["library/core"]
  core --> hook["library/libhook"]
  core --> common["library/common"]
  hook --> hidden["library/hidden-api"]
  app --> prov["library/provision"]
  tests["tests"] --> hook
```

## Essayer
Aucune commande documentée : activer le module dans LSPosed, puis les fonctions dans l'application, et redémarrer la portée.

## Coût et pièges
Gratuit, mais il faut le root et LSPosed, donc un risque pour le téléphone et sa garantie. Couverture incomplète selon les auteurs ; ROM tierces ou très modifiées non prises en charge.

## Ce que ce n'est pas
Pas compatible avec Android 11 à 13, ni maintenu à terme pour HyperOS 2. Les fonctions diminuent au fil des mises à jour du système.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer : personnalisation d'un téléphone précis, sans lien avec ton travail.

