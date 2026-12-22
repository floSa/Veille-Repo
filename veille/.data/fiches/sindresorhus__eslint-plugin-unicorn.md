---
schema: 1
depot: sindresorhus/eslint-plugin-unicorn
source_readme_sha: 6b89dceb89a2e45e
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# sindresorhus/eslint-plugin-unicorn

> **Plus de 300 règles ESLint** supplémentaires pour projets JavaScript et TypeScript.

## Le problème
Les règles de base d'ESLint laissent passer des maladresses et des styles incohérents.

## Ce que ça fait vraiment
Ajoute des règles, dont beaucoup corrigeables automatiquement, avec des préréglages `recommended` et `unopinionated`.
Certaines visent aussi CSS, HTML, JSON, Markdown, TOML et YAML avec le plugin de langage adapté.

## Comment c'est branché
```mermaid
flowchart TD
  idx["index.js"] --> cfg["configs/flat-config-base.js"]
  idx --> rules["rules"]
  rules --> utils["rules/utils"]
  rules --> fix["rules/fix"]
  gen["scripts/create-rule.js"] --> tpl["scripts/template"]
  test["test"] --> rules
```

## Essayer
```bash
npm install --save-dev eslint eslint-plugin-unicorn
```

## Coût et pièges
Exige ESLint 10.4 ou plus, configuration plate et ESM. Le préréglage est strict et peut produire beaucoup d'alertes.

## Ce que ce n'est pas
Ce n'est pas un formateur ni un analyseur Python.
Le projet n'accepte pas les pull requests.

## Alternatives
XO : outil de lint qui inclut déjà ce plugin.

## Pour toi
À ignorer si ton code est en Python ; à retenir seulement pour un front TypeScript.

