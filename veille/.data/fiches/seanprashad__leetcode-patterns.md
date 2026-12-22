---
schema: 1
depot: seanprashad/leetcode-patterns
source_readme_sha: 0ae457aae2bbfa76
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# seanprashad/leetcode-patterns

> **Liste de questions** LeetCode classées par motif, pour préparer les entretiens techniques.

## Le problème
Résoudre des questions au hasard fait mal progresser.

## Ce que ça fait vraiment
Regroupe les problèmes par thème et liste les structures et algorithmes à connaître.
Une application web affiche la liste, mise à jour via l'API LeetCode, avec progression et notes stockées localement puis synchronisées.
Solutions Java sur une branche dédiée.

## Comment c'est branché
```mermaid
flowchart TD
  CR["update_questions.py"] --> Q["questions.json"]
  Q --> QT["QuestionsTable.tsx"]
  QT --> ST["storage.ts"]
  ST --> SY["sync.ts"]
  SY --> SB["supabase.ts"]
```

## Essayer
Aucune commande documentée ; consulter seanprashad.com/leetcode-patterns.

## Coût et pièges
Certaines questions exigent LeetCode Premium.

## Ce que ce n'est pas
Pas un cours d'algorithmique.
Les solutions sont en Java, pas en Python.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : à sortir seulement avant un entretien avec épreuve de code.

