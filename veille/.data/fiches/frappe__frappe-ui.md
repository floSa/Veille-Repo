---
schema: 1
depot: frappe/frappe-ui
source_readme_sha: 00c830cb91d4ce38
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# frappe/frappe-ui

> Composants Vue 3 et Tailwind avec accès aux données, pour frontends branchés sur Frappe.

## Le problème
Construire une interface métier demande de recoder composants, thème sombre, pagination et appels au backend.

## Ce que ça fait vraiment
Plus de cinquante composants sur Reka UI, des tokens de design avec mode sombre, des composables `useList`, `useDoc` ou `useCall` pour un backend Frappe, des entrées séparées pour éditeur riche, listes et graphiques ECharts, et des plugins Vite. Une skill d'agent documente la bibliothèque pour les assistants de code.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/index.ts"] --> CMP["src/components"]
  IDX --> CH["src/charts"]
  IDX --> DF["src/data-fetching"]
  CMP --> MOL["src/molecules"]
  TW["tailwind/tokens"] --> CMP
  VT["vite plugins"] --> IDX
  SK["skills/frappe-ui"] --> DOCS["docs/.vitepress"]
```

## Essayer
```bash
npm install frappe-ui
npx skills add https://github.com/frappe/frappe-ui/tree/main/skills/frappe-ui
```

## Coût et pièges
Gratuit, MIT. Exige Node 20.19 minimum, Vue 3.5 et Tailwind 3.4, mais pas encore Tailwind 4.

## Ce que ce n'est pas
Ce n'est pas un backend : les composables de données supposent un serveur Frappe. Hors de cet écosystème, seuls les composants restent utiles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu montes des outils internes en Vue ; sans backend Frappe, une bibliothèque Vue généraliste évite le couplage.

