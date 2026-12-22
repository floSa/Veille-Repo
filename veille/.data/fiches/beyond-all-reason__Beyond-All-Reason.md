---
schema: 1
depot: beyond-all-reason/Beyond-All-Reason
source_readme_sha: fe37ab52c553571a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# beyond-all-reason/Beyond-All-Reason

> **Jeu de stratégie temps réel libre** sur le moteur Recoil, pour joueurs et contributeurs.

## Le problème
Les jeux de stratégie à grande échelle ouverts à la contribution sont rares.

## Ce que ça fait vraiment
Ce dépôt contient le code Lua du jeu ; le lobby Chobby est dans un autre dépôt.
Le développement passe par un clone dans le dossier `games` avec un suffixe `.sdd`.
Des tests automatisés Lua tournent avec Busted et Lux.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  PL["Joueur"] --> LOB["BAR lobby"]
  LOB --> ENG["Recoil engine"]
  ENG --> CODE["BAR game code"]
  TB["Terraform Brush"] --> MAP["map_library.py"]
  MAP --> GH["Dépôt GitHub"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/beyond-all-reason/Beyond-All-Reason.git BAR.sdd
busted
lx test
```

## Coût et pièges
Il faut d'abord installer le jeu complet ; Lua 5.1 et Lux pour les tests.
831 issues ouvertes ; licence à vérifier.

## Ce que ce n'est pas
Pas un moteur de jeu : Recoil est séparé.
Pas jouable depuis ce seul dépôt.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu vidéo, sans application data ou IA documentée.

