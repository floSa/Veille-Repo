---
schema: 1
depot: ant-design/ant-design
source_readme_sha: e3be56edb4952920
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ant-design/ant-design

> **Bibliothèque de composants React** et langage de design pour applications web d'entreprise.

## Le problème
Construire tables, formulaires et sélecteurs de dates cohérents à la main prend des semaines.

## Ce que ça fait vraiment
Des composants React en TypeScript prêts à l'emploi : boutons, tableaux, sélecteurs, tiroirs, alertes.
Un fournisseur de configuration règle le thème en CSS-in-JS et l'internationalisation.
On importe depuis `antd` et on passe des propriétés.

## Comment c'est branché
```mermaid
flowchart TD
  dev(("Application Developer")) --> exports["components/index.ts"]
  exports --> provider["config-provider"]
  provider --> theme["cssinjs.js"]
  exports --> button["Button.tsx"]
  exports --> table["table"]
  provider --> appshell["App.tsx"]
```

## Essayer
```bash
npm install antd
```

## Coût et pièges
Gratuit sous MIT. Il faut un projet React ; l'apparence « entreprise » est marquée et demande un travail de thème pour s'en éloigner.

## Ce que ce n'est pas
Pas un outil pour Python ni un constructeur de tableaux de bord sans code. Les graphiques sont dans un projet séparé (Ant Design Charts).

## Alternatives
- ant-design/ant-design-pro : un gabarit d'application plus complet, s'il faut partir d'une base.

## Pour toi
Choix raisonnable pour une interface interne d'outil ML riche en tableaux ; inutile tant que Streamlit ou Gradio suffisent.

