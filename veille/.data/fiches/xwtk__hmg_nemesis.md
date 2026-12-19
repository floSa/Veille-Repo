---
schema: 1
depot: xwtk/hmg_nemesis
source_readme_sha: dc94106cb896159e
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# xwtk/hmg_nemesis

> Interface root et gestionnaire de paquets pour autoradios Android Hyundai, Kia et Genesis.

## Le problème
Les autoradios Gen5W du constructeur n'offrent pas les fonctions que leurs propriétaires voudraient ajouter.

## Ce que ça fait vraiment
Installe des paquets et exécute des commandes privilégiées sur les unités S5W_M, version 250818 ou plus. Une appli Manager pilote un démon natif en C qui installe, vérifie les signatures et applique les paquets. LivePatch monte des fichiers modifiés sur `/data` sans écrire dans `/system`. Boutique de paquets et installeur USB.

## Comment c'est branché
```mermaid
flowchart TD
  A["MainActivity.java"] --> B["StoreActivity.java"]
  A --> C["PackageManagerActivity.java"]
  C --> D["native/pkg.c"]
  D --> E["native/verify.c"]
  F["native/main.c"] --> G["native/livepatch.c"]
  H["porter/src/porter/Main.java"] --> G
```

## Essayer
Aucune commande : télécharger la dernière release et suivre le guide d'installation du wiki (non reproduit dans le README).

## Coût et pièges
Gratuit, mais risqué : le README dit que tu es seul responsable de ce que tu fais à ta voiture. Matériel précis requis (S5W_M, pas S5W_L). Un `/data` plein peut effacer les données de toutes les applis.

## Ce que ce n'est pas
Pas un outil généraliste : il ne vise qu'une famille d'autoradios. Le README avertit d'ailleurs de ne pas utiliser les pages « Internals » du wiki avec des LLM avancés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : modding automobile sans lien avec la data, l'IA ou le MLOps, avec un risque matériel réel.

