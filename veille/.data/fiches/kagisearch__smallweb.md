---
schema: 1
depot: kagisearch/smallweb
source_readme_sha: d6e58c0a9d019081
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# kagisearch/smallweb

> **Liste ouverte de flux** de blogs personnels, chaînes YouTube et bandes dessinées, pour lecteurs curieux.

## Le problème
Les billets personnels passent à peu près inaperçus dans les moteurs de recherche classiques.

## Ce que ça fait vraiment
Trois fichiers texte recensent les flux, avec des règles d'inclusion (contenu en anglais, humain, sans publicité, récent).
Des scripts les parcourent, une application Flask affiche les billets de moins de sept jours, et une extension de navigateur donne le même flux. Un fichier OPML et un RSS sont disponibles.

## Comment c'est branché
```mermaid
flowchart TD
  SW["smallweb.txt"] --> CR["crawl.sh"]
  YT["smallyt.txt"] --> CR
  CR --> PR["process.sh"]
  PR --> SWP["sw.py"]
  SWP --> TPL["river.html"]
  BG["background.js"] --> SWP
```

## Essayer
```bash
awk -F/ '{print $3}' smallweb.txt | sort | uniq -d
```
Le README ne documente pas le lancement de l'application.

## Coût et pièges
Gratuit. Pour proposer son propre site, il faut ajouter au moins deux autres sites au même commit.

## Ce que ce n'est pas
Ce n'est pas un agrégateur multilingue : seul l'anglais est accepté.
La liste n'est pas exhaustive et l'affichage exclut les sites qui refusent l'iframe.

## Alternatives
- outcoldman/hackernews-personal-blogs : cité comme source, plus centré sur Hacker News.
- rushter/data-science-blogs : cité comme source, ciblé data science.

## Pour toi
À surveiller comme source de veille et comme corpus de billets humains pour un test de RAG, en respectant les droits des auteurs.

