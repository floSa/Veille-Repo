---
schema: 1
depot: byoungd/English-level-up-tips
source_readme_sha: db533e585922c59b
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# byoungd/English-level-up-tips

> **Livre ouvert bilingue** d'apprentissage : anglais, usage de l'IA, projets et équilibre de vie.

## Le problème
Les apprenants accumulent ressources et plans sans passer à une action vérifiable.

## Ce que ça fait vraiment
Chapitres Markdown et fiches de travail autour d'une boucle : problème, base, petite tâche, preuve, nouveau test.
Couvre compétences en anglais, apprentissage avec l'IA, création d'activité et récupération personnelle.
Des scripts génèrent EPUB et PDF, VitePress construit le site.

## Comment c'est branché
```mermaid
flowchart TD
  zh["docs/threads"] --> vp["docs/.vitepress/config.mts"]
  en["docs/en"] --> vp
  templates["docs/templates"] --> sync["sync-worksheets.mjs"]
  zh --> epub["build-epub.mjs"]
  zh --> pdf["build-pdf.py"]
  check["check-content.mjs"] --> zh
```

## Essayer
Aucune commande documentée : lecture en ligne ou téléchargement EPUB/PDF.

## Coût et pièges
Gratuit, mais le texte est sous CC BY-NC 4.0 (pas d'usage commercial), seul le code est sous MIT. L'auteur dirige une société et mentionne son offre.

## Ce que ce n'est pas
Pas une méthode validée ni un conseil médical ou juridique. Une large part relève du récit personnel.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Trop généraliste et personnel pour un profil technique ; seules les fiches d'évaluation d'anglais pourraient servir ponctuellement.

