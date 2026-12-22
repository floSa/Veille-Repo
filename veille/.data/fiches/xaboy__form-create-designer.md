---
schema: 1
depot: xaboy/form-create-designer
source_readme_sha: ab0cf17a5ed34d9b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# xaboy/form-create-designer

> Concepteur visuel de formulaires Vue générant des règles JSON, en trois variantes d'interface.

## Le problème
Coder à la main chaque formulaire et sa validation est lent et répétitif.

## Ce que ça fait vraiment
Composant de conception pour Element Plus, Ant Design Vue ou Vant (mobile).
Produit des formulaires pilotés par JSON : plus de 40 composants, sous-formulaires, événements, styles, validation, multilingue.
Un assistant IA séparé génère des règles à partir du langage naturel.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["package.json"] --> PNPM["pnpm-workspace.yaml"]
  PNPM --> EL["packages/element-ui"]
  PNPM --> ANT["packages/ant-design-vue"]
  PNPM --> VANT["packages/vant"]
  LERNA["lerna.json"] --> PNPM
```

## Essayer
```bash
npm install @form-create/designer@next
npm install @form-create/element-ui@next
npm install element-plus
```

## Coût et pièges
Application Vue requise. Les exemples utilisent le tag `@next` : figer les versions. Documentation en chinois.

## Ce que ce n'est pas
Pas un backend de stockage des réponses.
L'assistant IA est un dépôt distinct.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : utile pour bâtir vite des interfaces d'annotation ou de saisie en Vue, sinon sans intérêt.

