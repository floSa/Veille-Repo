---
schema: 1
depot: LTSharpe/OblivionRemasteredPerformanceFix
source_readme_sha: 315fa29a571c1c0f
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# LTSharpe/OblivionRemasteredPerformanceFix

> **Mod de performance** pour Oblivion Remastered, sans baisse des réglages graphiques, pour les joueurs.

## Le problème
Le jeu saccade en ville, en déplacement et aux portes, et connaît des plantages.
Les réglages `.ini` courants ne corrigent pas le code fautif.

## Ce que ça fait vraiment
Chargé comme `version.dll` ou plugin OBSE64, il corrige en mémoire des fonctions du jeu et répartit le travail sur les cœurs.
Plus de 40 correctifs de plantages et bogues, activables un à un.
Mesure de l'auteur : FPS moyen de 51 à 64, 1 % bas de 18 à 46, sur une seule machine.

## Comment c'est branché
```mermaid
flowchart TD
  n2["core/proxy.cpp"] --> n1["core/main.cpp"]
  n3["OblivionPerfFix.ini"] --> n1
  n1 --> n4["render/submit_batch.cpp"]
  n1 --> n5["streaming/parallel_file_reads.cpp"]
  n1 --> n7["guards/trap_guard.cpp"]
  n10["tools/Run-Benchmark.ps1"] --> n9["bench/scenarios/full.json"]
```

## Essayer
Aucune commande documentée pour installer : on extrait le zip dans le dossier du jeu.
Sous Linux ou Steam Deck :
```bash
WINEDLLOVERRIDES="version=n,b" %command%
```

## Coût et pièges
Il faut le jeu. Certains antivirus signalent tout mod `version.dll`.
Une mise à jour du jeu désactive les correctifs qui ne correspondent plus.

## Ce que ce n'est pas
Ce n'est pas un pack de réglages graphiques.
Les gains varient selon le matériel ; l'auteur indique que le travail a été réalisé par Claude.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le métier : mod de jeu, même si son banc de mesure reproductible est un bon exemple de méthode.

