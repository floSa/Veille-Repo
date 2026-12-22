---
schema: 1
depot: vuejs/vitepress
source_readme_sha: dc3dc2c3e4e0acf5
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# vuejs/vitepress

> **Générateur de sites statiques** basé sur Vue et Vite, pour rédiger de la documentation.

## Le problème
Publier une documentation propre en Markdown demande sinon un outillage de build et un thème à assembler.

## Ce que ça fait vraiment
La commande `bin/vitepress.js` lance le code de `src/node`, qui lit la configuration et construit les pages avec Vite.
Le code de `src/client` est servi dans le navigateur.
Un thème par défaut et un gabarit de projet sont inclus, avec des tests unitaires et de bout en bout.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/vitepress.js"] --> NOD["src/node"]
  DOCS["docs/config.ts"] --> NOD
  TPL["template/.vitepress/config.js"] --> NOD
  NOD --> CLI["src/client"]
  NOD --> SHA["src/shared/shared.ts"]
  CLI --> SHA
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à vitepress.dev.

## Coût et pièges
Gratuit, sous licence MIT. Il faut Node ; personnaliser le thème suppose de connaître Vue.

## Ce que ce n'est pas
Pas un CMS ni un serveur applicatif : la sortie est statique.
Successeur spirituel de VuePress, sans que le README promette une compatibilité.

## Alternatives
- VuePress : le prédécesseur, à garder pour un site déjà construit avec lui.

## Pour toi
À surveiller, car c'est une option raisonnable pour documenter un projet interne en Markdown, mais MkDocs ou un équivalent Python peut t'éviter la chaîne Node.

