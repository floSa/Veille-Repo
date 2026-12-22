---
schema: 1
depot: openfootmanager/openfootmanager
source_readme_sha: 62948886315ee68a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# openfootmanager/openfootmanager

> **Jeu libre** de gestion de club de football, pour amateurs du genre et contributeurs.

## Le problème
Les jeux de management de football sont fermés et liés à des bases de données sous licence.
On ne peut pas façonner son propre univers.

## Ce que ça fait vraiment
Il simule des matchs commentés en texte, gère effectif, transferts, entraînement et recrutement.
La sauvegarde est locale en SQLite, avec une interface de bureau Tauri et React.
Le monde est constitué de données que l'on écrit et partage.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/App.tsx"] --> COMP["src/components"]
  COMP --> HOOK["src/hooks"]
  HOOK --> STORE["src/store"]
  HOOK --> SERV["src/services"]
  SERV --> TAU["src-tauri/src"]
  TAU --> CR["src-tauri/crates"]
```

## Essayer
```bash
git clone https://github.com/openfootmanager/openfootmanager.git
cd openfootmanager
npm install
npm run tauri dev
```

## Coût et pièges
Gratuit, mais il faut Rust, Node 18 et les dépendances Tauri. Sous Linux, le pilote NVIDIA propriétaire peut donner une fenêtre vide.

## Ce que ce n'est pas
Pas un jeu terminé : développement précoce.
Pas de base de joueurs réels sous licence ni de mode en ligne obligatoire.

## Alternatives
Aucune citée comme dépôt ; le README évoque Football Manager, Championship Manager et Bygfoot comme inspirations.

## Pour toi
À ignorer pour la data et l'IA, car c'est un jeu, à regarder seulement si la simulation sportive t'amuse.

