---
schema: 1
depot: jbiaojerry/ebook-treasure-chest
source_readme_sha: d28c840c2ea67a9e
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# jbiaojerry/ebook-treasure-chest

> **Catalogue chinois de liens** de téléchargement de livres numériques, avec recherche en ligne.

## Le problème
Retrouver un titre numérique parmi de nombreux sites prend du temps.

## Ce que ça fait vraiment
Des fichiers Markdown par catégorie listent des liens en epub, mobi et azw3.
Des scripts les convertissent en JSON pour une recherche côté navigateur sur GitHub Pages.
Des workflows GitHub Actions synchronisent et régénèrent le site.

## Comment c'est branché
```mermaid
flowchart TD
  S["sync_all_books.py"] --> M["md/"]
  M --> P["parse_md_to_json.py"]
  P --> J["docs/books.json"]
  G["generate_index.py"] --> H["docs/index.html"]
  H --> Se["docs/search.js"]
  Se --> J
```

## Essayer
Aucune commande documentée : utiliser la page GitHub Pages ou Ctrl+F.

## Coût et pièges
Gratuit, mais aucune licence déclarée. Le README couvre la plupart des livres de plateformes payantes : les droits d'auteur sont très douteux.

## Ce que ce n'est pas
Pas une bibliothèque légale ni un jeu de données autorisé.
Le dépôt n'indique pas l'origine des fichiers liés.

## Alternatives
non documenté

## Pour toi
À ignorer : liens de livres aux droits incertains, à ne pas utiliser ni comme lecture ni comme corpus d'entraînement.

