---
schema: 1
depot: internetarchive/openlibrary
source_readme_sha: 7197a74faddf39f4
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# internetarchive/openlibrary

> **Le catalogue de livres** de l'Internet Archive, application web complète et auto-hébergeable.

## Le problème
Cataloguer des millions de livres demande import de notices, dédoublonnage, recherche et édition collaborative.

## Ce que ça fait vraiment
Application sur le framework Infogami, avec plugins et gabarits dans `openlibrary/`.
Import de notices (dont MARC) et validation via `openlibrary/catalog`.
Recherche par Solr ; traitements par lots dans `scripts/`.
La documentation du dépôt est une base de connaissances en Markdown, écrite aussi pour les agents IA.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["compose.yaml"] --> APP["openlibrary/app.py"]
  APP --> INF["infogami"]
  PLG["openlibrary/plugins"] --> APP
  CAT["openlibrary/catalog"] --> PLG
  SOLR["conf/solr"] --> PLG
  SCR["scripts"] --> CAT
  TPL["openlibrary/templates"] --> PLG
```

## Essayer
Aucune commande dans le README fourni : l'installation est décrite dans `ai-coding-guide.md`.

## Coût et pièges
Gratuit, sous AGPL-3.0 : un service modifié exposé en ligne doit publier son code. Pile lourde à lancer (Docker Compose, base, Solr).

## Ce que ce n'est pas
Ce n'est pas un logiciel de bibliothèque personnelle clé en main.
Le texte fourni est l'index de la base de connaissances, pas un guide d'utilisation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller pour la base de connaissances vérifiée contre le code, un modèle réutilisable de documentation destinée aux agents.

