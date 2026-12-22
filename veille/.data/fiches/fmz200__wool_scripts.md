---
schema: 1
depot: fmz200/wool_scripts
source_readme_sha: 326397aef384df33
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# fmz200/wool_scripts

> **Règles de blocage publicitaire** et scripts pour clients proxy iOS comme Quantumult X ou Loon.

## Le problème
Les applications mobiles affichent des publicités que les réglages système ne bloquent pas.
Écrire soi-même les règles de réécriture est fastidieux.

## Ce que ça fait vraiment
Fournit des configurations, plugins et règles à importer dans Loon, Quantumult X, Surge, Shadowrocket, Stash ou Egern.
Couvre environ 538 applications et mini-programmes, certaines règles pouvant ne plus marcher.
Inclut aussi des scripts de récupération de cookies et de tâches.

## Comment c'est branché
```mermaid
flowchart TD
  T["tools/splitRules"] --> L["Loon/plugin"]
  T --> Q["QuantumultX/rewrite"]
  L --> S["Scripts"]
  Q --> S
  SH["Shadowrocket/module"] --> S
  B["boxjs/fmz200_boxjs.json"] --> S
```

## Essayer
Aucune commande : on importe l'URL d'un fichier de règles dans son client proxy.

## Coût et pièges
Les règles de réponse exigent un MITM : le client déchiffre votre trafic et exécute des scripts tiers, dont des collecteurs de cookies.
L'auteur décline toute responsabilité.

## Ce que ce n'est pas
Pas un bloqueur autonome : il faut un client proxy iOS compatible.
Certaines applications, dont la plupart des banques, ne sont pas couvertes.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : importer des scripts tiers dans un proxy qui déchiffre le trafic est un risque sans rapport avec ton métier.

