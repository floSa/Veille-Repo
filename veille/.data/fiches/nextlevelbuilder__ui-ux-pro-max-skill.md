---
schema: 1
depot: nextlevelbuilder/ui-ux-pro-max-skill
source_readme_sha: 3c089324f7219ccf
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nextlevelbuilder/ui-ux-pro-max-skill

> Skill pour assistants de code qui génère un design system UI/UX complet à partir d'un brief produit.

## Le problème
Les agents de code produisent des interfaces génériques, sans choix cohérent de style, palette, typographie ni garde-fous d'accessibilité.

## Ce que ça fait vraiment
Un script Python (`search.py`) interroge des bases CSV locales (styles, palettes, polices, 194 règles par type de produit) avec un classement BM25. Il sort un design system : pattern de page, style, couleurs, typographie, anti-patterns, checklist. Un CLI npm installe le skill pour une trentaine d'assistants. Il existe aussi une version premium payante, hors dépôt.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Demande UI"] --> B["search.py"]
  B --> C["Bases CSV : styles, palettes, polices"]
  C --> D["Moteur de règles BM25"]
  D --> E["Design system généré"]
  E --> F["Code de l'agent"]
```

## Essayer
```bash
npm install -g ui-ux-pro-max-cli
cd /path/to/your/project
uipro init --ai claude
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"
```

## Coût et pièges
Gratuit, sans clé d'API. Python 3 requis pour le script, Node pour le CLI. Le CLI s'appelle `ui-ux-pro-max-cli` : l'ancien `uipro-cli` est périmé.

## Ce que ce n'est pas
Pas un générateur d'interface : il produit des recommandations, il ne réécrit pas l'application. Les fonctions de marque, logo et assets sont dans l'offre premium. La démo vidéo n'est pas un test du skill.

## Alternatives
- kaankiziltug/logo-design-skill : si le besoin est l'identité visuelle, pas l'interface (autre dépôt de ce bloc, non cité par le README).

## Pour toi
À surveiller : utile si tu prototypes des fronts avec un agent, peu pertinent pour un travail data / MLOps où l'interface n'est pas le sujet.

