---
schema: 1
depot: holzschu/a-shell
source_readme_sha: c8599a4206be1204
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# holzschu/a-shell

> Terminal de type Unix pour iPhone et iPad, avec Python, Lua et C.

## Le problème
iOS n'offre pas de terminal pour scripter sur l'appareil.

## Ce que ça fait vraiment
Commandes via ios_system, multi-fenêtres, raccourcis Apple.
C et C++ compilés en WebAssembly, `pip install` pour les paquets Python purs.
Accès aux dossiers d'autres applications avec `pickFolder`.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Utilisateur")) --> CV["ContentView.swift"]
  CV --> SC["SceneDelegate.swift"]
  SC --> IOS["ios_system"]
  SC --> EX["ExtraCommands.swift"]
  SH["Raccourcis"] --> IOS
  SC --> W["wasm_withWorker.js"]
```

## Essayer
```bash
git clone https://github.com/holzschu/a-shell.git
cd a-shell
git submodule update --init SwiftTerm
./downloadFrameworks.sh
```

## Coût et pièges
Gratuit (App Store), BSD-3-Clause. Seul `a-Shell-noPython` se compile depuis le dépôt ; macOS et Xcode requis.

## Ce que ce n'est pas
Pas un Linux complet : pas de `fork` ni de sockets en WebAssembly.
Pas d'extensions Python compilées.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : dépannage sur iPad au mieux, pas un environnement de travail data.

