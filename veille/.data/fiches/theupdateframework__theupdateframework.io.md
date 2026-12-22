---
schema: 1
depot: theupdateframework/theupdateframework.io
source_readme_sha: f1c5e26f8426219e
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [matière insuffisante]
verdict: ignorer
---

# theupdateframework/theupdateframework.io

> **Sources du site de The Update Framework**, spécification de mises à jour logicielles sécurisées.

## Le problème
Le projet TUF a besoin d'un site pour sa documentation, ses adoptions et ses ressources.

## Ce que ça fait vraiment
Génère le site avec Hugo et le thème Docsy, hébergé sur Netlify.
Contient présentation, FAQ, métadonnées, liste des adoptants et publications.
lychee et cspell contrôlent liens et orthographe.

## Comment c'est branché
```mermaid
flowchart TD
  HUGO["hugo.yaml"] --> DOCS["content/en/docs"]
  HUGO --> COMM["content/en/community"]
  ADOPT["data/adoptions.yaml"] --> SHORT["shortcodes"]
  SHORT --> COMM
  HUGO --> NET["netlify.toml"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Lecture gratuite en ligne.

## Ce que ce n'est pas
Ce n'est pas une implémentation de TUF.
Ce n'est pas un outil de signature.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme dépôt : pour sécuriser la distribution de modèles, lis la documentation publiée.

