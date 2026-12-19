---
schema: 1
depot: majidmanzarpour/threejs-game-skills
source_readme_sha: 7964cac05945100f
ecrite_le: 2026-12-19
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# majidmanzarpour/threejs-game-skills

> Dix skills pour Codex, Claude Code et Antigravity qui construisent et vérifient des jeux Three.js dans le navigateur.

## Le problème
Un agent livre vite un prototype de jeu 3D, mais sans direction artistique, ni tests visuels, ni preuves que ça tourne.

## Ce que ça fait vraiment
Un skill directeur (`threejs-game-director`) qui route vers des spécialistes : gameplay, graphismes, effets, interface, débogage, QA, et génération de modèles, images, sons. Il fournit un squelette Vite + TypeScript + Three.js, un kit d'effets, des tests Playwright, un RNG à graine fixe et des vérifications par captures et pixels du canevas.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Agent] --> B[threejs-game-director]
  B --> C[gameplay-systems]
  B --> D[aaa-graphics et aaa-vfx]
  B --> E[game-ui-designer]
  B --> F[qa-release et debug-profiler]
  B --> G[Générateurs Tripo Gemini ElevenLabs]
```

## Essayer
```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y
./install.sh --claude
bash ~/.claude/skills/threejs-game-director/scripts/probe_asset_credentials.sh
```

## Coût et pièges
Gratuit, sans clé obligatoire. Les clés Tripo, Gemini et ElevenLabs sont optionnelles et facturées par ces services si tu génères des assets. Node et Playwright pour les vérifications.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu : c'est un paquet d'instructions pour agents. Aucune preuve de qualité visuelle chiffrée n'est donnée au-delà des démos de l'auteur.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer pour ton métier : le domaine est le jeu web 3D ; seule la structure « skill directeur + preuves vérifiables » est transposable.

