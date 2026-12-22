---
schema: 1
depot: neetcode-gh/leetcode
source_readme_sha: 4cd505157245a673
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# neetcode-gh/leetcode

> **Solutions LeetCode de NeetCode** dans de nombreux langages, pour préparer les entretiens.

## Le problème
Après un exercice, on manque d'une solution de référence dans son langage.

## Ce que ça fait vraiment
Un dossier par langage, fichiers nommés par numéro et titre du problème.
Articles et indices en Markdown.
Des scripts Node régénèrent le tableau de couverture et les données du site neetcode.io.
Couverture inégale selon le langage.

## Comment c'est branché
```mermaid
flowchart TD
  PY["python"] --> TAB["updateCompletionTable.js"]
  ART["articles"] --> TAB
  CPP["cpp"] --> SITE["updateSiteData.js"]
  SITE --> VER["verifySiteData.js"]
  TAB --> README["README.md"]
  VER --> DATA[".problemSiteData.json"]
```

## Essayer
Aucune commande documentée dans le README : on consulte les fichiers ou le site NeetCode.io.

## Coût et pièges
Gratuit (MIT). Lire la solution trop tôt annule l'intérêt de l'exercice.

## Ce que ce n'est pas
Ce n'est pas un cours d'algorithmique complet ni un juge de code.
Certaines cases du tableau sont vides.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : utile pour préparer un entretien technique en Python, sans intérêt au quotidien.

