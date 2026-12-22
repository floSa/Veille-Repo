---
schema: 1
depot: breatheco-de/breatheco-de
source_readme_sha: 46f540e170695e26
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# breatheco-de/breatheco-de

> **Générateur** de CV en ligne et PDF des étudiants de 4Geeks, à partir de fichiers YAML.

## Le problème
Une école doit produire des CV homogènes pour chaque étudiant sans les mettre en page un par un.

## Ce que ça fait vraiment
Le README ne contient qu'un titre.
D'après le code, Gatsby lit les fichiers YAML de `site/resumes`.
Il génère les pages avec les modèles `online-cv` et `pdf`, habillés par des thèmes SCSS.

## Comment c'est branché
```mermaid
flowchart TD
  A["site/resumes/example.yml"] --> E["site/gatsby-node.js"]
  D["site/gatsby-config.js"] --> E
  E --> G["templates/online-cv"]
  E --> I["templates/pdf"]
  G --> H["styles/skins"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit mais sans licence : réutilisation non autorisée par défaut.
Le dépôt contient des données d'étudiants et n'a plus bougé depuis juillet 2025.

## Ce que ce n'est pas
Ni un cours ni un générateur de CV destiné au public.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil interne d'une école, sans licence ni documentation.

