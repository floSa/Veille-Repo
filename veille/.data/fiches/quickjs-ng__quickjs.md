---
schema: 1
depot: quickjs-ng/quickjs
source_readme_sha: fe2760de5a674642
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# quickjs-ng/quickjs

> Petit moteur JavaScript embarquable, reprise communautaire de QuickJS, pour développeurs d'applications natives.

## Le problème
Embarquer du JavaScript dans un programme sans traîner un moteur lourd, alors que le QuickJS d'origine s'était endormi.

## Ce que ça fait vraiment
Exécute du JavaScript en visant la spécification ECMAScript la plus récente.
Le noyau `quickjs.c` s'appuie sur ses propres modules pour les expressions régulières, Unicode et les nombres.
`qjs` est l'interpréteur, `qjsc` le compilateur, `run-test262` vérifie la conformité.

## Comment c'est branché
```mermaid
flowchart TD
  QJSM["qjs.c"] --> LIBC["quickjs-libc.c"]
  QJSC["qjsc.c"] --> LIBC
  LIBC --> QJS["quickjs.c"]
  QJS --> LRE["libregexp.c"]
  LRE --> LUNI["libunicode.c"]
  QJS --> DTOA["dtoa.c"]
  T262["run-test262.c"] --> QJS
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site du projet.

## Coût et pièges
Gratuit, MIT. Intégration en C à compiler ; le détail est hors du README.

## Ce que ce n'est pas
Ni un runtime serveur complet ni le projet original de Fabrice Bellard : c'est un fork.
La compatibilité avec l'écosystème Node n'est pas documentée.

## Alternatives
- QuickJS original (bellard.org) : si vous voulez la version des auteurs initiaux.

## Pour toi
À surveiller : utile pour exécuter du JavaScript généré dans un bac embarqué, marginal en data.

