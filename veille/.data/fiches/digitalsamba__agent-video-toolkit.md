---
schema: 1
depot: digitalsamba/agent-video-toolkit
source_readme_sha: c13292181e6da087
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [Node, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# digitalsamba/agent-video-toolkit

> Boîte à outils qui laisse un agent de code produire une vidéo complète : script, voix, images, rendu.

## Le problème
Fabriquer une vidéo d'explication demande de jongler entre script, voix off, visuels, montage et publication. Chaque étape est manuelle.

## Ce que ça fait vraiment
Un agent (Claude Code, Codex, OpenCode) pilote des modèles, des templates Remotion et des skills dans ce dossier. Voix, images et musique viennent de modèles ouverts déployés sur ton propre GPU cloud (Modal, RunPod). Des contrôles qualité (`qc.py`) vérifient le rendu. Une doc de Blender 3D est optionnelle.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["/video"] --> B["Script"]
  B --> C["Assets"]
  C --> D["Audio"]
  D --> E["Preview (npm run studio)"]
  E --> F["Render (npm run render)"]
  F --> G["Publish"]
```

## Essayer
```bash
git clone https://github.com/digitalsamba/agent-video-toolkit.git
cd agent-video-toolkit
uv sync
claude
# puis dans Claude Code : /setup puis /video
# rendu sans clé d'API :
cd examples/hello-world && npm install && npm run render
```

## Coût et pièges
Node.js 22+ requis, uv recommandé. Les modèles tournent sur ton compte Modal (30 $/mois offerts sur le plan Starter) ou RunPod, à ta charge au-delà. Le README annonce 0,33 $ pour une vidéo de 90 s.

## Ce que ce n'est pas
Pas un logiciel de montage ni un service hébergé. Conçu d'abord pour Claude Code ; Codex et Kiro passent par des scripts de migration expérimentaux. Les cas d'usage de l'auteur sont des revues de sprint.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu produis des démos ou vidéos de projet avec un agent, mais le coût GPU cloud et le mainteneur unique demandent un essai avant adoption.

