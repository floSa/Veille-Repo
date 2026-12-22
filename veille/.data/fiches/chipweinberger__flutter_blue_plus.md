---
schema: 1
depot: chipweinberger/flutter_blue_plus
source_readme_sha: 009d4ddc7bf251f2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# chipweinberger/flutter_blue_plus

> **Plugin** Flutter de Bluetooth basse consommation, pour développeurs d'applications mobiles.

## Le problème
Parler à un appareil Bluetooth LE depuis Flutter demande du code natif différent par plateforme.

## Ce que ça fait vraiment
Le README se réduit à un renvoi vers le paquet principal.
D'après le code, une API Flutter unique passe par une interface commune vers des implémentations Android, Darwin et Linux.
Des fichiers de migration et de simulation (mocking) sont présents.

## Comment c'est branché
```mermaid
flowchart TD
  FBP["packages/flutter_blue_plus"] --> PI["platform_interface"]
  PI --> AND["flutter_blue_plus_android"]
  PI --> DAR["flutter_blue_plus_darwin"]
  PI --> LIN["flutter_blue_plus_linux"]
  MIG["MIGRATION.md"] --> FBP
```

## Essayer
Aucune commande documentée dans le README fourni.

## Coût et pièges
La licence n'est pas reconnue par GitHub : lis le fichier avant tout usage commercial.

## Ce que ce n'est pas
Pas une couche Bluetooth classique : seul le basse consommation est annoncé.
Windows et Web n'apparaissent pas dans les implémentations listées.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf projet mobile avec capteurs : la licence à vérifier s'ajoute à un README qui ne permet pas d'évaluer l'outil.

