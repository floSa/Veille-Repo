---
schema: 1
depot: egoist/mygo
source_readme_sha: d76dae5291d6eeb4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: surveiller
---

# egoist/mygo

> **Framework Go pour des applications de bureau et mobiles, en interface web ou native.**

## Le problème
Emballer une application dans un navigateur complet pèse en mémoire. Les interfaces natives en Go demandent souvent cgo et compliquent la compilation croisée.

## Ce que ça fait vraiment
Chaque fenêtre affiche soit une page web dans la webview du système, soit une interface native dessinée sur le GPU en Go pur, sans cgo. Un client TypeScript typé est généré depuis le code Go. Il produit des installateurs, des paquets Linux et des mises à jour signées, et vise aussi iOS et Android.

## Comment c'est branché
```mermaid
flowchart TD
  ex["examples"] --> app["app.go et bridge.go"]
  ui["ui"] --> app
  cmd["cmd/mygo CLI"] --> app
  pkg["packages/bridge et cli"] --> app
  ui --> gpu["internal/gpu"]
  app --> plat["internal/darwin linux windows"]
  gpu --> plat
```

## Essayer
```bash
bunx mygo-cli init my-app      # or: npx mygo-cli init my-app
cd my-app
bun run dev
```
Interface native seule :
```bash
go run github.com/egoist/mygo/cmd/mygo@v1.0.0-beta.14 init -template native my-app
cd my-app
go tool mygo dev
```

## Coût et pièges
Go 1.27.3 ou plus récent, et Bun pour le frontend web. La version citée est une bêta, et le dépôt date de septembre 2026.

## Ce que ce n'est pas
Pas un navigateur embarqué : le rendu web dépend de la webview de chaque système, qui peut différer. Pas encore une version stable.

## Alternatives
Aucune alternative nommée dans le README (Sparkle n'est cité que comme modèle de mise à jour).

## Pour toi
À surveiller : utile pour habiller un outil interne en application légère, mais la bêta est trop jeune pour y engager un projet.

