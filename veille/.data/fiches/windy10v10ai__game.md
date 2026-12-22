---
schema: 1
depot: windy10v10ai/game
source_readme_sha: a92944bd03481525
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# windy10v10ai/game

> **Jeu personnalisé PVE** pour Dota 2, développé en TypeScript avec des agents IA.

## Le problème
Développer un mode Dota 2 en Lua brut est fragile et lent.

## Ce que ça fait vraiment
TypeScript compilé en Lua pour la logique, React pour l'interface, types partagés.
Le README décrit un flux où l'IA écrit, teste en jeu, ouvre et relit les PR ; l'humain décide et joue.
Règles et skills dans `.claude/` et `AGENTS.md`, un `CLAUDE.md` par couche.

## Comment c'est branché
```mermaid
flowchart TD
CO["src/common"] --> VS["src/vscripts"]
CO --> PAN["src/panorama"]
VS --> G["game/scripts"]
PAN --> CP["content/panorama"]
CP --> G
CLA[".claude/skills"] --> VS
```

## Essayer
```bash
npm install
npm run start
```

## Coût et pièges
Windows 10/11, Dota 2 et Workshop Tools, Node 24 ; dépôt sur la même partition que Dota 2.
GPL-3.0 ; les agents IA facultatifs ont leur propre coût.

## Ce que ce n'est pas
Pas un framework d'agents ni un bot d'apprentissage.

## Alternatives
- ModDota TypeScriptAddonTemplate : modèle de départ dont le projet est issu, plus nu.

## Pour toi
Surveiller pour ses règles et skills d'agents sur un projet réel ; le jeu lui-même ne t'apporte rien.

