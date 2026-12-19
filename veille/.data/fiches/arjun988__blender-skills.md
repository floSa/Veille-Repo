---
schema: 1
depot: arjun988/blender-skills
source_readme_sha: c53c11f519841990
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# arjun988/blender-skills

> Quatre-vingt-quinze skills d'agent qui pilotent Blender via MCP, pour artistes 3D et développeurs de jeux.

## Le problème
Demander à un agent de modéliser, texturer et exporter un asset exige de lui expliquer chaque étape du pipeline Blender.

## Ce que ça fait vraiment
Un paquet de skills (modélisation, UV, matériaux, rigging, styles, export Unity/Unreal/Godot) orchestrés par le skill blender-director, qui enchaîne les autres. Les actions passent par l'addon BlenderMCP dans un Blender ouvert. Compatible Cursor, Claude Code, Kiro et Codex. Le skill meshy-3d génère des assets via l'API Meshy.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  AG["Agent (Claude Code, Cursor...)"] --> DIR["blender-director"]
  DIR --> SK[".claude/skills/"]
  AG --> MCP[".mcp.json"]
  MCP --> ADD["addon BlenderMCP"]
  ADD --> BL["Blender"]
```

## Essayer
```bash
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/your/project/.claude/skills/
```

## Coût et pièges
Blender, uv et l'addon BlenderMCP sont requis (hors liste de prérequis standard). Meshy demande `MESHY_API_KEY` et consomme des crédits payants. Licence non déclarée ; l'inscription au marketplace est « en cours d'examen ».

## Ce que ce n'est pas
Ce n'est pas un outil de rendu : il faut Blender qui tourne. Le nombre de skills (95) ne dit rien de leur qualité, non mesurée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : domaine 3D et jeu, sans lien avec un profil data / IA / MLOps, et projet d'une seule personne sans licence claire.

