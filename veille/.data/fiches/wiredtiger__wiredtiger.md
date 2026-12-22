---
schema: 1
depot: wiredtiger/wiredtiger
source_readme_sha: aaa3e133339ed952
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# wiredtiger/wiredtiger

> **Moteur de stockage** clé-valeur embarquable, pour développeurs de bases de données.

## Le problème
Écrire soi-même la gestion des arbres B, de la compression et des connexions est long et risqué.

## Ce que ça fait vraiment
D'après l'architecture : arbres B sur disque, gestion des connexions et outils `wt`.
Des extensions ajoutent compression et chiffrement, avec une liaison Python.
Des suites de tests et de mesures de performance accompagnent le code. Le README annonce la version 12.0.0.

## Comment c'est branché
```mermaid
flowchart TD
  INC["src/include"] --> CONN["src/conn"]
  CONN --> BT["src/btree"]
  COMP["ext/compressors"] --> BT
  ENC["ext/encryptors"] --> BT
  PYL["lang/python"] --> INC
  BENCH["bench/wtperf"] --> CONN
```

## Essayer
Aucune commande documentée dans le README ; paquets et documentation sont sur source.wiredtiger.com.

## Coût et pièges
Gratuit, licence à lire sur le site. Les anomalies se signalent dans le JIRA de MongoDB, pas sur GitHub.

## Ce que ce n'est pas
Pas un serveur de base de données avec requêtes SQL.
Le README ne documente ni l'usage ni l'API.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À suivre si tu veux comprendre les couches de stockage d'une base ; pour un projet data, utilise une base complète.

