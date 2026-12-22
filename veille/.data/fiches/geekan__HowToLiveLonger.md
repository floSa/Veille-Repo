---
schema: 1
depot: geekan/HowToLiveLonger
source_readme_sha: 6fadec85081a3bd0
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# geekan/HowToLiveLonger

> **Guide de longévité** résumant des études sur alimentation, exercice et sommeil.

## Le problème
Les conseils de santé circulent sans source vérifiable.

## Ce que ça fait vraiment
64 résumés d'études avec conseils pratiques et liens vers les publications, en plusieurs langues.
Les données JSON sont assemblées en une page `index.html` lisible hors ligne.
Une skill permet à un agent de répondre en citant les études.

## Comment c'est branché
```mermaid
flowchart TD
  E["data/evidence.json"] --> B["scripts/build.py"]
  L["locales"] --> B
  T["index.template.html"] --> B
  B --> I["index.html"]
  V["validate.py"] --> E
  E --> S["SKILL.md"]
```

## Essayer
```bash
npx skills add geekan/HowToLiveLonger --skill howtolivelonger
```

## Coût et pièges
Gratuit, sous Unlicense. La lecture hors ligne demande seulement de télécharger le dépôt.

## Ce que ce n'est pas
Pas un avis médical. Des résumés ne remplacent pas la lecture des études ni leur évaluation critique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour le travail, mais le montage JSON sourcé plus skill est un exemple simple à imiter.

