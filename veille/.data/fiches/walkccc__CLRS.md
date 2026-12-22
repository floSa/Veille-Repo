---
schema: 1
depot: walkccc/CLRS
source_readme_sha: 71d893ae423d782f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# walkccc/CLRS

> **Solutions rédigées** des exercices d'Introduction to Algorithms, troisième édition, pour étudiants.

## Le problème
Le manuel de Cormen propose beaucoup d'exercices sans corrigé. S'entraîner seul devient difficile.

## Ce que ça fait vraiment
Un fichier Markdown par section et par problème, avec les formules en KaTeX.
MkDocs et le thème Material en font un site lisible sur mobile.
Des scripts vérifient les formules, le format et les messages de commit.
Contributions de nombreuses personnes, relues par l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  MK["mkdocs.yml"] --> IDX["docs/index.md"]
  IDX --> C1["docs/Chap01"]
  IDX --> C15["docs/Chap15"]
  MK --> KJ["docs/js/katex.js"]
  CM["check_math.py"] --> C15
  AG["AGENTS.md"] --> SK["skills/triage"]
```

## Essayer
Aucune commande documentée : consulter le site publié.

## Coût et pièges
Gratuit. Les solutions sont presque complètes, pas totalement, et le dépôt compte des tickets sur leur justesse. L'auteur réécrit l'historique, un ancien fork doit être refait.

## Ce que ce n'est pas
Ce n'est pas le livre ni un cours. Ce n'est pas un corrigé officiel des auteurs, et la quatrième édition n'est pas couverte.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile comme corrigé pour réviser l'algorithmique avant un entretien, à condition de vérifier les preuves, car le travail est collaboratif et non officiel.

