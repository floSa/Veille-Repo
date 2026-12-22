---
schema: 1
depot: markterence/discord-quest-completer
source_readme_sha: db4b434db3f48f10
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# markterence/discord-quest-completer

> **Application** Windows qui simule un jeu pour valider les quêtes Discord sans l'installer.

## Le problème
Certaines quêtes exigent de lancer un jeu volumineux pendant quinze minutes.

## Ce que ça fait vraiment
Crée de petits exécutables factices portant le nom attendu par la détection de Discord.
La liste des jeux vérifiés vient de l'API Discord ou d'une copie embarquée.
Interface Vue, commandes Tauri en Rust, et activité Rich Presence.

## Comment c'est branché
```mermaid
flowchart TD
  HOME["HomeView.vue"] --> CAT["fetch-gamelist.ts"]
  HOME --> TAURI["lib.rs"]
  TAURI --> RUN["runner.rs"]
  RUN --> DUMMY["src-win/main.cpp"]
  TAURI --> RPC["rpc.rs"]
  RPC --> DISCORD["Client Discord"]
```

## Essayer
```bash
pnpm install
pnpm build:runner:win && pnpm copy:runner:win
pnpm tauri dev
```

## Coût et pièges
Gratuit, mais cela trompe la détection de Discord : risque de suspension du compte, que l'auteur ne couvre pas. WebView2 requis avant Windows 11.

## Ce que ce n'est pas
Pas un moyen de jouer : aucun jeu n'est lancé.
Les quêtes par diffusion ne sont pas testées.

## Alternatives
Non documenté dans le texte visible du README.

## Pour toi
À ignorer : il contourne les règles d'un service, expose ton compte et n'apporte rien à un travail data ou IA.

