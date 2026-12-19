---
schema: 1
depot: kaankiziltug/logo-design-skill
source_readme_sha: 061930d95979ed8e
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kaankiziltug/logo-design-skill

> Skill pour agents qui conçoit des logos en SVG, du brief jusqu'aux fichiers de marque.

## Le problème
Un agent livre des logos génériques, sans méthode ni contrôle de lisibilité ou de construction.

## Ce que ça fait vraiment
Le skill suit un parcours : brief, recherche dans une bibliothèque de plus de 1 400 logos SVG classés, concepts (3 construits en SVG), tests, puis un point d'arrêt où l'utilisateur choisit avant de produire le kit. Des scripts Python sans dépendance auditent un SVG, font les planches de test (16 px, une couleur, inversé), exportent favicons et icônes d'appli. L'audit note la qualité de production sur 100.

## Comment c'est branché
```mermaid
flowchart LR
  A["Brief"] --> B["Recherche dans la bibliothèque"]
  B --> C["Concepts SVG"]
  C --> D["Tests : audit, 16 px, une couleur"]
  D --> E{"Point d'arrêt"}
  E --> F["Kit : couleurs, icônes, guide"]
```

## Essayer
```bash
/plugin marketplace add kaankiziltug/logo-design-skill
/plugin install logo-design@logo-design-skill
python3 scripts/svg_audit.py my-logo.svg
```

## Coût et pièges
Gratuit, Python 3.8 ou plus. L'export PNG demande un moteur : cairosvg, rsvg-convert, Inkscape, un navigateur Chromium ou macOS Quick Look. Mieux avec un modèle qui lit les images.

## Ce que ce n'est pas
Pas une copie de logos : la bibliothèque sert à étudier et éviter les ressemblances. Pas de vérification juridique de marque.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : identité visuelle et logos, sans rapport avec un travail data, IA ou MLOps, sauf besoin ponctuel de marque pour un projet.

