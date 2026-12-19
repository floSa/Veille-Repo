---
schema: 1
depot: wvlet/wvlet
source_readme_sha: e3a2184f9fe2fe6d
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# wvlet/wvlet

> Langage de requête en flux avec moteur colonnaire intégré, qui se compile aussi en SQL.

## Le problème
L'ordre syntaxique de SQL ne suit pas le flux réel des données, ce qui rend les requêtes complexes pénibles à écrire et à déboguer.

## Ce que ça fait vraiment
Les requêtes `.wv` partent de `from table` puis enchaînent `where`, `group by`, `select`, `order by`, `limit`. Le compilateur vérifie les types, puis soit le moteur Wvlet les exécute (JVM, binaire natif, Node.js, navigateur), soit un générateur produit du SQL pour DuckDB, Trino, Snowflake ou Hive. Il propose un REPL avec complétion, des requêtes modulaires et un skill pour agents de code.

## Comment c'est branché
```mermaid
flowchart LR
    A["Requête .wv ou .sql"] --> B["Compilateur : analyse et types"]
    G["Bibliothèque standard"] -.-> B
    B --> C["Moteur Wvlet : JVM, Node, navigateur, natif"]
    B --> D["Générateur SQL"]
    D --> E["DuckDB, Trino, Snowflake, Hive"]
```

## Essayer
```text
/plugin marketplace add wvlet/wvlet
/plugin install wvlet@wvlet
```
Pas d'autre commande d'installation dans ce README : voir la documentation.

## Coût et pièges
Gratuit. Le README annonce une vitesse comparable à DuckDB à l'échelle 10 sur TPC-H et TPC-DS, mais renvoie à la page de mesure. Le moteur natif tourne sur la JVM ou en binaire ; la voie d'installation exacte n'est pas détaillée ici.

## Ce que ce n'est pas
Pas un remplaçant de SQL partout : tes outils et ton équipe parlent SQL. C'est une couche de syntaxe, pas une base de données.

## Alternatives
La syntaxe de pipe de Google SQL, citée comme adoption du même style de flux.

## Pour toi
À surveiller : intéressant pour écrire et tester des pipelines de données dans l'ordre naturel et cibler plusieurs moteurs, mais il faut une équipe prête à adopter un nouveau langage.

