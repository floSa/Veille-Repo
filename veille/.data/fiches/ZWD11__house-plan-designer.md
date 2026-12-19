---
schema: 1
depot: ZWD11/house-plan-designer
source_readme_sha: c030f8404ee8b54e
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [version de Python, Node]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# ZWD11/house-plan-designer

> Skill d'agent qui transforme un plan d'appartement en page HTML de design 2D et 3D.

## Le problème
Mesurer des murs sur un plan, placer meubles et réseaux, puis vérifier les cotes à la main prend des heures.

## Ce que ça fait vraiment
Un agent (Claude Code, etc.) suit `SKILL.md` : les scripts Python lisent image, PDF ou DXF et extraient murs et cotes dans une spec. `build.py` génère un HTML unique, vérifié ensuite par des contrôles automatiques (murs, chaînes de cotes, placement des meubles) et une recette `qa.mjs` avec un vrai navigateur. Sorties : 2D/3D, devis, export DXF.

## Comment c'est branché
```mermaid
flowchart TD
  A["SKILL.md"] --> B["scripts/analyze.py"]
  A --> C["scripts/cadvec.py"]
  B --> D["reference/spec-format.md"]
  C --> D
  D --> E["scripts/build.py"]
  E --> F["scripts/wallaudit.py"]
  E --> G["scripts/check.mjs"]
```

## Essayer
```bash
git clone https://github.com/ZWD11/house-plan-designer ~/.claude/skills/house-plan-designer
pip install numpy pillow opencv-python pymupdf ezdxf pypdf
cd scripts && npm install
```

## Coût et pièges
Il faut un agent compatible skills : ses appels sont à ta charge. Python, Node et un Chrome/Chromium local pour les contrôles. La recette complète prend environ 20 minutes et demande une vraie carte graphique.

## Ce que ce n'est pas
Pas une appli clé en main : c'est un flux piloté par un agent. Les plans sans cotes donnent un brouillon médiocre, et les murs porteurs restent à confirmer auprès d'un bureau d'étude. README en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : hors métier, mais le schéma « skill + scripts + contrôles automatiques avant livraison » est un bon modèle de fiabilisation d'un agent.

