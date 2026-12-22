---
schema: 1
depot: yakimka/python_interview_questions
source_readme_sha: 2e0e8011d6c212b0
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# yakimka/python_interview_questions

> **Recueil en russe** de questions d'entretien Python avec réponses, pour candidats et recruteurs.

## Le problème
Les listes de questions trouvées en ligne ont rarement des réponses.
Préparer un entretien oblige alors à tout rechercher.

## Ce que ça fait vraiment
`questions.md` couvre Python, Django, web, HTTP, patrons de conception, algorithmes, SQL, Git et conception de systèmes.
`generate_toc.py`, lancé par le Makefile, refait le sommaire du README.
Une version livre électronique est proposée dans les releases.

## Comment c'est branché
```mermaid
flowchart TD
  Q["questions.md"] --> G["generate_toc.py"]
  M["Makefile"] --> G
  G --> R["README.md"]
  T["metadata.txt"] --> M
  S["book_res/style.css"] --> M
```

## Essayer
```bash
make toc
```

## Coût et pièges
Gratuit, mais tout est en russe.
L'auteur avertit que certaines réponses peuvent être inexactes, surtout sur les bases de données.

## Ce que ce n'est pas
Ce n'est pas une référence vérifiée : les sources n'ont pas été triées avec rigueur.
Aucun contenu spécifique à la data science ou au machine learning n'apparaît au sommaire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller comme aide-mémoire Python avant un entretien, à condition de lire le russe et de recouper les réponses.

