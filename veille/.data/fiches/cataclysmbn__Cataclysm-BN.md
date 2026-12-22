---
schema: 1
depot: cataclysmbn/Cataclysm-BN
source_readme_sha: 3d066e2a36069f6a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# cataclysmbn/Cataclysm-BN

> **Roguelike de survie** post-apocalyptique, fork de Cataclysm: Dark Days Ahead.

## Le problème
Les joueurs voulant une autre direction que l'original ont besoin d'une branche distincte.

## Ce que ça fait vraiment
Monde persistant généré, survie, véhicules et monstres.
Moteur C++, données en JSON, mods et scripts Lua.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["src/"]
  J["data/json"] --> SRC
  MODS["data/mods"] --> J
  SRC --> LUA["src/lua"]
  TST["tests/"] --> SRC
  AND["android/app"] --> SRC
```

## Essayer
Aucune commande documentée dans le README ; télécharger un exécutable ou suivre la documentation de compilation.

## Coût et pièges
Gratuit. Sauvegarder les dossiers de données utilisateur avant mise à jour ; le tutoriel peut ne pas fonctionner.

## Ce que ce n'est pas
Ce n'est pas Dark Days Ahead.
Les lanceurs tiers ne sont pas pris en charge.

## Alternatives
Cataclysm: Dark Days Ahead : le projet d'origine, avec sa propre direction.

## Pour toi
À ignorer, car c'est un jeu sans apport pour un profil data ou IA.

