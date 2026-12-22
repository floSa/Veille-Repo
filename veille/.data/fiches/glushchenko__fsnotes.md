---
schema: 1
depot: glushchenko/fsnotes
source_readme_sha: 02ce7919800e93b6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# glushchenko/fsnotes

> **Application de notes Markdown native pour macOS et iOS, sur fichiers texte ordinaires.**

## Le problème
Les applications de notes enferment le contenu dans une base propriétaire.

## Ce que ça fait vraiment
Garde chaque note en Markdown ou texte, avec recherche sur plus de 10 000 notes.
Gère tags, liens `[[ ]]`, chiffrement AES-256, Mermaid et MathJax.
Synchronise via iCloud Drive ou Dropbox, avec sauvegardes Git optionnelles.

## Comment c'est branché
```mermaid
flowchart TD
  mvc["ViewController.swift"] --> stor["Storage.swift"]
  mvc --> mev["EditTextView.swift"]
  stor --> note["Note.swift"]
  stor --> proj["Project.swift"]
  mev --> ntp["NotesTextProcessor.swift"]
  proj --> git["Repository.swift"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Code sous MIT ; la version avec mises à jour régulières s'achète sur l'App Store.

## Ce que ce n'est pas
Pas disponible hors de l'écosystème Apple, ni un outil collaboratif.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Bon choix sur Mac pour des notes techniques en Markdown versionnées par Git ; inutile ailleurs.

