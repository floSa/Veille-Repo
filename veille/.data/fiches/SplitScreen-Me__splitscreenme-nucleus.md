---
schema: 1
depot: SplitScreen-Me/splitscreenme-nucleus
source_readme_sha: 9612ecc35cf76ce3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SplitScreen-Me/splitscreenme-nucleus

> **Application** Windows qui simule l'écran partagé en lançant plusieurs instances d'un même jeu.

## Le problème
Beaucoup de jeux multijoueurs ne proposent pas d'écran partagé.
Jouer à plusieurs sur un seul PC demande sinon plusieurs machines et copies.

## Ce que ça fait vraiment
Crée des liens symboliques vers les fichiers du jeu et ouvre plusieurs instances, chacune liée à une manette.
Les relie par LAN ou par émulateurs de multijoueur, puis redimensionne et place les fenêtres.
Le README annonce plus de 800 jeux compatibles, via des gestionnaires propres à chaque jeu.

## Comment c'est branché
```mermaid
flowchart TD
  TOOL["Master/NucleusCoopTool"] --> GAMING["Master/NucleusGaming"]
  GAMING --> THIRD["Master/ThirdParty"]
  GAMING --> HOOK["Master/Nucleus.Hook"]
  GAMING --> SHOOK["Master/Nucleus.SHook"]
  SLN["Master/NucleusCoop.sln"] --> TOOL
```

## Essayer
Aucune commande documentée. Télécharger la dernière version publiée et suivre le guide d'installation.

## Coût et pièges
Gratuit. Exige .NET Framework 4.7.2, les redistribuables Visual C++ et parfois WebView2.
S'appuie sur des outils tiers (émulateurs Steam, Steamless) dont l'usage peut heurter les conditions de certains jeux.

## Ce que ce n'est pas
N'ajoute pas de multijoueur à un jeu solo : il faut un mode en ligne ou LAN, ou un mod.
Windows uniquement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est un outil de jeu sous Windows, sans apport pour la donnée ou le ML.

