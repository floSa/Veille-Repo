---
schema: 1
depot: Boxingbruin/Pandemonium
source_readme_sha: 1d9061b4e7149b53
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Boxingbruin/Pandemonium

> **Jeu de boss** façon Souls pour Nintendo 64, écrit en C pour une game jam.

## Le problème
Montrer qu'un combat de boss travaillé tient sur une console N64.

## Ce que ça fait vraiment
IA de boss à plusieurs attaques, verrouillage de cible, collisions, cinématiques et dialogues.
`main` lance un contrôleur de scènes qui enchaîne titre, crédits et gardien.
Des scripts construisent la ROM et l'envoient sur SummerCart64.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.c"] --> sc["scene_controller.c"]
  sc --> guard["guardian_scene.c"]
  guard --> boss["boss_ai.c"]
  guard --> chr["character.c"]
  boss --> col["collision_system.c"]
  chr --> col
  dep["deploy.sh Makefile"] --> main
```

## Essayer
```bash
make deploy
make clean && make versioned
```

## Coût et pièges
Il faut libdragon (preview), Tiny3D et une console ou un émulateur. Code GPL-3.0 ; les assets ont une licence séparée.

## Ce que ce n'est pas
Ce n'est pas un moteur réutilisable.
Ce n'est pas un jeu complet : un seul boss.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : homebrew rétro, sans lien avec ton métier.

