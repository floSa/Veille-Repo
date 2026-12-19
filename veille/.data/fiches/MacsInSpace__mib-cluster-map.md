---
schema: 1
depot: MacsInSpace/mib-cluster-map
source_readme_sha: 9b3569ea9dab38d9
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# MacsInSpace/mib-cluster-map

> Affiche la carte du téléphone sur le combiné d'instruments de voitures VW équipées Harman MIB2.

## Le problème
Les voitures du groupe VW à unité MIB2/MIB2.5 High n'affichent pas la carte Android Auto ou CarPlay sur le compteur numérique.

## Ce que ça fait vraiment
Une mise à jour logicielle sur carte SD installe un crochet qui relaie le flux vidéo de la carte du téléphone vers le combiné. Selon le micrologiciel, elle donne la carte réelle ou de simples flèches. Un menu d'ingénierie permet de régler et de désinstaller.

## Comment c'est branché
```mermaid
flowchart LR
    A["Téléphone : Android Auto ou CarPlay"] --> B["Unité MIB2"]
    B --> C["Crochet ClusterMap : SD"]
    C --> D["Combiné d'instruments"]
    C --> E["Menu vert : réglages et logs"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```text
Formater une SD en FAT32, y copier le zip de la release
(ClusterMap/, Custom/, metainfo2.txt, Swdlautorun.txt)
Insérer en SD slot 1, lancer la mise à jour depuis le menu
```

## Coût et pièges
Gratuit, mais il modifie les fichiers système de l'unité : une erreur peut empêcher l'écran central de démarrer. Aucune garantie, à n'utiliser que sur sa propre voiture, jamais en conduisant.

## Ce que ce n'est pas
Pas un outil data ni logiciel général : il ne concerne que certains modèles et micrologiciels. Un seul mainteneur répond quelques fois par semaine.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : bricolage automobile sans lien avec un profil data, IA ou MLOps.

