---
schema: 1
depot: lammps/lammps
source_readme_sha: 4882d77e4b18cb6a
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# lammps/lammps

> Simulateur parallèle de dynamique moléculaire classique, pour physiciens, chimistes et science des matériaux.

## Le problème
Simuler le mouvement d'un très grand nombre d'atomes demande un code qui passe à l'échelle.

## Ce que ça fait vraiment
Il exécute des simulations de dynamique moléculaire sur machines parallèles.
Des paquets optionnels visent KOKKOS, OpenMP, GPU ou Intel.
Il fournit potentiels, exemples, jeux de mesure et interfaces Python et Fortran.

## Comment c'est branché
```mermaid
flowchart TD
  cm["cmake"] --> src["src"]
  src --> lib["lib"]
  src --> pot["potentials"]
  ex["examples"] --> src
  py["python"] --> src
  ut["unittest"] --> src
```

## Essayer
```bash
cd doc
make html
```

## Coût et pièges
Gratuit sous GPL-2.0 ; la compilation et le choix des paquets sont décrits dans le manuel en ligne.

## Ce que ce n'est pas
Pas un outil d'apprentissage automatique ni de chimie quantique.
Le README n'explique pas la mise en route, qui est dans le manuel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller seulement si tu produis des données de simulation pour des modèles de matériaux ; sinon hors périmètre.

