---
schema: 1
depot: karpathy/karpathy.github.io
source_readme_sha: b0418ca248b76938
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: surveiller
---

# karpathy/karpathy.github.io

> **Source du blog** personnel d'Andrej Karpathy, construit avec Jekyll.

## Le problème
L'auteur fuyait un WordPress lourd et lent qui enfermait son contenu.

## Ce que ça fait vraiment
Des articles en Markdown, dont un tutoriel sur les réseaux de neurones (`nntutorial.md`), sont rendus par Jekyll en pages avec flux de syndication.

## Comment c'est branché
```mermaid
flowchart TD
  A["_posts"] --> B["Jekyll"]
  C["about.md"] --> B
  D["nntutorial.md"] --> B
  B --> E["index.html"]
  B --> F["feed.xml"]
  G["_layouts"] --> B
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Aucun coût pour lire. Sans licence, ni le texte ni le code ne sont réutilisables par défaut.

## Ce que ce n'est pas
Pas un thème prêt à l'emploi ni une bibliothèque. Les articles se lisent sur le site publié.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : pour les articles d'apprentissage profond de l'auteur, pas pour le code du site, qui n'apporte rien.

