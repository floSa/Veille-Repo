---
schema: 1
depot: samuelgursky/davinci-resolve-mcp
source_readme_sha: f84a917f0613541c
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [version de Python, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# samuelgursky/davinci-resolve-mcp

> Serveur MCP qui laisse un assistant IA piloter DaVinci Resolve via son API de script officielle.

## Le problème
Monter, trier les médias, régler le rendu ou l'étalonnage dans Resolve se fait à la main. Un assistant IA n'a aucun moyen d'agir dans le logiciel.

## Ce que ça fait vraiment
Expose l'API de script de Resolve en outils MCP, avec des assistants protégés pour le montage, la media pool, le rendu, les marqueurs, Fusion et Fairlight. Une analyse de médias sans toucher aux sources et un panneau de contrôle local dans le navigateur s'y ajoutent. L'installeur configure Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI et d'autres.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Client MCP] --> B[Serveur MCP Python]
  B --> C[API de script Resolve]
  C --> D[DaVinci Resolve Studio]
  B --> E[Panneau de contrôle local]
  B --> F[ffmpeg et extras optionnels]
```

## Essayer
```bash
npx davinci-resolve-mcp setup
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git
cd davinci-resolve-mcp
python install.py
python scripts/doctor.py
```

## Coût et pièges
Le serveur est gratuit, mais il faut DaVinci Resolve Studio (payant) ; sur l'édition gratuite, un pont fragile existe pour la 21.0.x seulement. Python, ffmpeg requis ; Whisper, librosa, open_clip en option, avec leurs propres licences de poids de modèles.

## Ce que ce n'est pas
Pas un monteur automatique : il ne choisit pas la meilleure prise (limite écrite dans le README). Il n'embarque aucun modèle.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À surveiller : l'architecture MCP sur une API de script est un bon exemple de pilotage d'outil métier par agent, mais il ne sert que si tu montes de la vidéo sous Resolve Studio.

