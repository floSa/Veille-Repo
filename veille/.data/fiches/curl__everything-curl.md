---
schema: 1
depot: curl/everything-curl
source_readme_sha: 5c2a155231633cbc
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# curl/everything-curl

> **Livre ouvert sur curl**, l'outil et libcurl, pour débutants comme développeurs confirmés.

## Le problème
Les options de curl sont nombreuses, et la page de manuel n'explique ni le contexte ni le projet.

## Ce que ça fait vraiment
Documente l'outil en ligne de commande, la bibliothèque libcurl, les internes et le projet.
Se lit par chapitres, dans le désordre.
Disponible en ligne, PDF et ePUB ; le rendu utilise mdBook.

## Comment c'est branché
```mermaid
flowchart TD
  A["SUMMARY.md"] --> B["usingcurl/"]
  A --> C["libcurl/"]
  B --> F["Makefile"]
  C --> F
  F --> G["template.html"]
  F --> I["epub.txt et pdf.txt"]
  J["checkmd et spellcheck.sh"] --> F
```

## Essayer
Aucune commande documentée : lire en ligne sur https://everything.curl.dev.

## Coût et pièges
Gratuit, licence CC-BY-4.0 : attribution obligatoire en cas de réutilisation.

## Ce que ce n'est pas
Pas curl lui-même ni une référence exhaustive des options.
L'auteur indique que le livre n'est jamais terminé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder sous la main : curl sert à tester les API de modèles et de services, et ce livre répond aux questions au-delà du manuel.

