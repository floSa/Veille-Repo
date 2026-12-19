---
schema: 1
depot: BytePioneer-AI/codex-host
source_readme_sha: 07b8c08ecb4953ef
ecrite_le: 2026-12-19
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# BytePioneer-AI/codex-host

> Interface unique pour piloter Codex, Claude Code et vingt autres agents de code, en local, web et mobile.

## Le problème
Chaque agent de code a sa propre fenêtre, ses sessions et son historique. Déléguer d'un agent à l'autre ou d'une machine à l'autre se fait à la main.

## Ce que ça fait vraiment
Un service local unique synchronise sessions, arbres de délégation et validations entre une appli Tauri, le Codex Desktop officiel (étendu sans modifier son installeur), un client web et un mobile (APK Android, PWA iOS). Fonctions : `#` pour déléguer des sous-tâches à d'autres agents, discussions de groupe avec mémoire partagée et `@mention`, relais entre machines (LAN, Tailscale, relais chiffré auto-hébergeable), revue de diff Git.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Service local codexhost] --> B[App Tauri]
  A --> C[Codex Desktop enrichi]
  A --> D[Web UI]
  A --> E[Mobile APK PWA]
  A --> F[CLI des agents officiels]
  A --> G[Autres machines en maillage]
```

## Essayer
```bash
npm install -g @codexhost/cli
codexhost
codexhost web
codexhost status
```

## Coût et pièges
Gratuit, sans crédits de modèle : il faut tes propres CLI et abonnements déjà connectés. Node 22.19+ ou 24, Rust pour compiler. 139 issues ouvertes.

## Ce que ce n'est pas
Pas un agent ni un revendeur de modèles. Le contrôle à distance Windows est expérimental ; l'accès SSH exige la même version des deux côtés.

## Alternatives
Aucune alternative citée dans le README (Codex Desktop officiel est la base étendue, pas un substitut).

## Pour toi
À surveiller : utile si tu fais tourner plusieurs agents de code sur plusieurs machines, mais projet de cinq mois et LGPL, à tester avant d'en dépendre.

