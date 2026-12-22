---
schema: 1
depot: HarbourMasters/PaperBoat
source_readme_sha: ba755ac57e0982a1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# HarbourMasters/PaperBoat

> Portage PC de Paper Mario 64 issu de la décompilation, pour joueurs possédant le jeu.

## Le problème
Le jeu d'origine ne tourne que sur console ou émulateur.

## Ce que ça fait vraiment
Exécute le jeu nativement sous Windows, Linux et macOS avec DirectX 11, OpenGL ou Metal.
Extrait les ressources d'une copie fournie par le joueur.
Accepte des ressources personnalisées `.o2r` ou `.otr`.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> PT["src/port"]
  OS["src/os"] --> PT
  PT --> WO["src/world"]
  WO --> IN["include"]
  VER["ver"] --> TO["tools/splat_ext"]
  TO --> WO
```

## Essayer
Aucune commande documentée : télécharger la version publiée, puis fournir sa copie du jeu (`chmod +x` sur l'AppImage au besoin).

## Coût et pièges
Il faut une ROM US dont l'empreinte SHA1 correspond à celle indiquée.

## Ce que ce n'est pas
Ce n'est pas une distribution du jeu : aucun contenu protégé n'est inclus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : portage de jeu rétro, sans rapport avec la data ou l'IA.

