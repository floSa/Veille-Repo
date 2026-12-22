---
schema: 1
depot: livinamuk/Hell2025
source_readme_sha: 8485ab0354cb2bfb
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# livinamuk/Hell2025

> **Moteur C++ maison pour un jeu d'horreur à écran partagé, journal de développement.**

## Le problème
Explorer soi-même l'éclairage global en temps réel, que les moteurs tout faits masquent.
Le besoin est avant tout celui de l'auteur.

## Ce que ça fait vraiment
Il rend une scène avec éclairage direct et indirect par nuage de points et shaders de calcul.
Animation squelettique, physique PhysX et éditeur de cartes intégré.
L'éditeur est signalé très instable ; le README n'est plus à jour depuis deux ans, selon l'auteur.

## Comment c'est branché
Schéma décrit d'après la solution et le README.
```mermaid
flowchart TD
  sln["Hell2025.sln"] --> vcx["Hell2025.vcxproj"]
  vcx --> rend["Rendu OpenGL"]
  vcx --> phys["PhysX"]
  vcx --> edit["Éditeur de cartes"]
  vcx --> log["ConsoleLog.txt"]
```

## Essayer
```bash
git clone https://github.com/livinamuk/Hell2025.git
```

## Coût et pièges
Solution Visual Studio, à exécuter en configuration Release ; un GPU est nécessaire.
Les anciens commits utilisaient Git LFS.

## Ce que ce n'est pas
Ce n'est pas un moteur réutilisable ni documenté.
Sans licence, le code ne peut pas être repris.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet personnel de rendu, sans licence ni documentation, hors data / IA.

