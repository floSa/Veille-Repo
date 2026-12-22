---
schema: 1
depot: mob-sakai/UIEffect
source_readme_sha: b6a24c1afe5372cf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# mob-sakai/UIEffect

> **Paquet Unity d'effets visuels pour les interfaces, destiné aux développeurs de jeux.**

## Le problème
Ajouter des effets à une interface Unity demande d'écrire ses propres shaders et scripts.

## Ce que ça fait vraiment
Le README racine renvoie seulement vers `Packages/src/README.md`.
D'après le code : composants d'exécution, extensions d'éditeur, shaders et préréglages.
Des scènes de démonstration et des tests accompagnent le paquet.

## Comment c'est branché
```mermaid
flowchart TD
  ED["Editor"] --> RTE["Runtime"]
  RTE --> SH["Shaders"]
  RTE --> PS["UIEffectPresets"]
  RTE --> UT["Utilities"]
  DM["Assets/Demos"] --> RTE
  TS["Assets/Tests"] --> RTE
```

## Essayer
Aucune commande documentée dans le README fourni.

## Coût et pièges
Gratuit sous MIT ; il faut Unity.

## Ce que ce n'est pas
Pas un outil autonome : il n'a de sens que dans un projet Unity.
L'installation et l'usage ne sont pas documentés dans la matière fournie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : effets graphiques Unity, sans rapport avec un travail data ou IA.

