---
schema: 1
depot: bellard/quickjs
source_readme_sha: 085333753fa9c977
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# bellard/quickjs

> **Petit moteur JavaScript embarquable** écrit en C, avec interpréteur et compilateur.

## Le problème
Embarquer un moteur JavaScript de navigateur dans un programme est lourd.

## Ce que ça fait vraiment
Le cœur est `quickjs.c` ; `qjs` interprète et `qjsc` compile.
Bibliothèques internes pour les expressions régulières et l'Unicode.
Des tests et du fuzzing l'accompagnent.

## Comment c'est branché
```mermaid
flowchart TD
  qjs["qjs.c"] --> core["quickjs.c"]
  qjsc["qjsc.c"] --> core
  qjs --> libc["quickjs-libc.c"]
  core --> re["libregexp.c"]
  core --> uni["libunicode.c"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à `doc/quickjs.html`.

## Coût et pièges
Gratuit ; licence à confirmer dans les sources. Compilation C à prévoir.

## Ce que ce n'est pas
Pas un environnement d'exécution comme Node, sans écosystème de paquets intégré.
Pas un bac à sable de sécurité garanti : rien ne le dit.

## Alternatives
Aucune citée dans le README.

## Pour toi
À garder en tête si un agent doit exécuter de petits scripts JavaScript dans un processus léger, à condition d'ajouter soi-même l'isolation.

