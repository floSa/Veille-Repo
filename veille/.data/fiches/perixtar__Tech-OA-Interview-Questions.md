---
schema: 1
depot: perixtar/Tech-OA-Interview-Questions
source_readme_sha: 66e90bd4173f2bfb
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# perixtar/Tech-OA-Interview-Questions

> **Banque de questions** de tests techniques et d'entretiens par entreprise, pour candidats.

## Le problème
Préparer un entretien sans savoir ce qu'une entreprise demande disperse l'effort.
Les annonces d'exercices sont éparpillées.

## Ce que ça fait vraiment
Classe des questions par entreprise et format : code, SQL, conception système, conception bas niveau, codage avec IA.
Trie par fraîcheur, avec marqueurs de récence.
Des scripts Python régénèrent les pages.
Les liens de pratique renvoient vers un site externe.

## Comment c'est branché
```mermaid
flowchart TD
  A["README.md"] --> B["question-bank/page-2.md"]
  A --> E["formats/system-design.md"]
  A --> F["formats/ai-coding.md"]
  J["question_bank_pages.py"] --> B
  K["sync-practice-formats.py"] --> E
  L["refresh-freshness.py"] --> A
```

## Essayer
Aucune commande documentée : on parcourt les tableaux sur GitHub.

## Coût et pièges
Lecture gratuite ; la pratique passe par fastprep.io, dont les conditions ne sont pas documentées ici.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas des énoncés officiels : la provenance n'est pas vérifiable.
Pas de solutions dans le dépôt d'après le README.

## Alternatives
non documenté dans le README.

## Pour toi
À surveiller si tu prépares des entretiens : des sujets de conception ML et LLM y figurent, à prendre comme indicatifs.

