---
schema: 1
depot: jishenghua/jshERP
source_readme_sha: 99bf438bc5847e2e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jishenghua/jshERP

> **ERP de gestion commerciale**, stock et comptabilité, pour petites entreprises, documenté en chinois.

## Le problème
Les petites structures paient cher des logiciels de gestion des achats, ventes et stocks.

## Ce que ça fait vraiment
Backend Java SpringBoot avec MyBatis, frontend Vue 2.7 avec Ant Design Vue.
Couvre détail, achats, ventes, entrepôt, finance, production et rapports.
La base MySQL s'initialise avec `jsh_erp.sql`. Une offre hébergée et des extensions payantes existent.

## Comment c'est branché
```mermaid
flowchart TD
  PUB["public/index.html"] --> MAIN["src/main.js"]
  MAIN --> APP["App.vue"]
  SET["defaultSettings.js"] --> APP
  APP --> BSRC["jshERP-boot/src"]
  SQL["jsh_erp.sql"] --> BSRC
  POM["pom.xml"] --> BSRC
```

## Essayer
Aucune commande documentée ; le README renvoie vers un tutoriel de déploiement en ligne.

## Coût et pièges
Il faut JDK 1.8, Maven, MySQL 8, Redis, Nginx et Node. Les comptes par défaut (mot de passe 123456) sont à changer immédiatement.
La version hébergée est annoncée à 198 yuans par an.

## Ce que ce n'est pas
Pas encore un ERP complet : seuls stock, finance et production sont annoncés.
Socle ancien (SpringBoot 2.0.0).

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors champ, et socle daté ; intéressant seulement pour un jeu de données métier de démonstration.

