---
schema: 1
depot: zensical/zensical
source_readme_sha: 94573dec23da572c
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# zensical/zensical

> **Générateur de sites statiques** de documentation en Markdown, par les créateurs de Material for MkDocs.

## Le problème
Publier une documentation propre et cherchable à partir de Markdown demande un outillage.
Les projets MkDocs existants veulent un successeur sans tout réécrire.

## Ce que ça fait vraiment
Construit un site cherchable, personnalisable, en plus de 60 langues, depuis des fichiers Markdown.
Le cœur en Rust orchestre navigation, modèles et plugins compatibles MkDocs ; le rendu Markdown reste en Python.
Serveur local avec reconstruction à la modification.

## Comment c'est branché
```mermaid
flowchart TD
  PM["main.py"] --> PC["config.py"]
  PC --> WF["workflow.rs"]
  WF --> ST["structure/nav.rs"]
  WF --> PR["markdown/render.py"]
  WF --> TP["template.rs"]
  WT["zensical-watch"] --> WF
  SV["zensical-serve"] --> WF
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation en ligne. Des paquets PyPI et des images Docker sont publiés.

## Coût et pièges
Gratuit, MIT. Studio et Spark, proposés à côté, sont optionnels ; Spark vend accès anticipé et support.
Projet jeune (2025).

## Ce que ce n'est pas
Pas un générateur de référence d'API à lui seul.
La compatibilité avec MkDocs ne garantit pas tous les plugins.

## Alternatives
MkDocs : écosystème établi dont Zensical vise la compatibilité.

## Pour toi
À surveiller : candidat naturel pour la doc d'un projet ML, surtout si tu utilises déjà MkDocs.

