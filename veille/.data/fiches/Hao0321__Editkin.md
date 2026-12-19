---
schema: 1
depot: Hao0321/Editkin
source_readme_sha: cbbee8857a14d737
ecrite_le: 2026-12-19
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# Hao0321/Editkin

> Éditeur vidéo local avec timeline éditable et commandes structurées pilotables par un agent IA.

## Le problème
Un agent IA peut décider d'un montage mais n'a pas de moteur d'édition local, éditable et auditable pour l'appliquer.

## Ce que ça fait vraiment
Éditeur vidéo « local-first » avec timeline, graphe d'édition partagé (EditGraph) et outils MCP locaux. Un agent (Codex, Claude Code) lit le Video Autopilot Kit, prépare, audite puis applique un plan v4 et lance le rendu. La version web ne rend pas la vidéo : elle exporte seulement le JSON. Le rendu, Whisper et FFmpeg exigent le build desktop.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Agent MCP"] --> B["npm run mcp"]
  K["Video Autopilot Kit SKILL.md"] --> A
  B --> C["EditGraph"]
  C --> D["Timeline UI"]
  C --> E["Rendu desktop"]
```

## Essayer
```bash
npm ci
npm test
npm run build
npm run dev
```

## Coût et pièges
Node.js 22.13 ou plus. Le build desktop demande en plus Rust stable et des runtimes média non fournis. Les sources s'arrêtent à 0.15.0 : dès la 0.16.0, Editkin devient propriétaire (gratuit), installeur dans Releases.

## Ce que ce n'est pas
Pas un éditeur prêt à l'emploi : ni installeur signé ni runtimes média ne sont dans ce dépôt. Les packs créatifs privés du mainteneur sont absents. Le dépôt est gelé, sans mises à jour.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : le pilotage d'un éditeur par MCP est une bonne illustration d'agent outillé, mais le code libre est figé et le suivi est propriétaire.

