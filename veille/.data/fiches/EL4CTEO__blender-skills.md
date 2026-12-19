---
schema: 1
depot: EL4CTEO/blender-skills
source_readme_sha: 41e0135d252ec9f8
ecrite_le: 2026-12-19
nature: extension
deploiement: npm
prerequis: [Node, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# EL4CTEO/blender-skills

> 28 skills et 45 outils headless pour qu'un agent de code construise, anime et exporte des scènes Blender.

## Le problème
Un agent qui écrit du Python Blender seul produit souvent des scènes cassées, sans vérification de l'export ni du rendu.

## Ce que ça fait vraiment
Chaque skill décrit comment aborder une tâche Blender (modélisation, matériaux, rig, simulation, rendu, export GLB/FBX/USD) et quels outils lancer. Un exécuteur `run_in_blender.py` lance Blender en arrière-plan sur un `.blend` et renvoie un JSON avec un statut de réussite. Le README annonce une comparaison avec et sans skills sur six tâches.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  AG["Agent de code"] --> SK["skills/ (28 skills)"]
  SK --> RUN["run_in_blender.py"]
  RUN --> BL["Blender 5.2 LTS / 5.3 en arrière-plan"]
  BL --> RES["JSON : pass, saved, erreurs"]
```

## Essayer
```bash
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
python skills/blender-core/scripts/run_in_blender.py --list
python skills/blender-core/scripts/run_in_blender.py --tool qa_check --require-pass -- --objects Cube
```

## Coût et pièges
Gratuit, mais il faut Blender installé, Python 3.9+ et Node 18+ pour la voie npm. La version npm peut retarder sur le dépôt. Les splats gaussiens exigent Blender 5.3.

## Ce que ce n'est pas
Ce n'est pas un générateur de modèles 3D : l'agent fait le travail, les skills le guident et le vérifient. Les comparaisons visuelles viennent de l'auteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : la 3D Blender est hors de ton périmètre, sauf si tu veux étudier la façon d'écrire des skills vérifiés.

