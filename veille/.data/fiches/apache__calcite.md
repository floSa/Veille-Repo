---
schema: 1
depot: apache/calcite
source_readme_sha: 6af7c474e197652c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/calcite

> **Cadre Java** d'analyse, de validation et d'optimisation SQL, pour qui construit un moteur.

## Le problème
Écrire un parseur SQL et un optimiseur pour sa propre source de données est un chantier énorme. Sans brique commune, chaque moteur le refait.

## Ce que ça fait vraiment
Fournit un parseur et un validateur SQL, un optimiseur à règles et fonctions de coût, et une algèbre logique et physique.
Traduit du SQL vers l'algèbre et inversement.
Des adaptateurs interrogent en SQL Cassandra, Druid, Elasticsearch, MongoDB, Kafka ou des fichiers.
Il n'inclut pas le stockage des données.

## Comment c'est branché
```mermaid
flowchart TD
  BA["babel/src dialectes"] --> CO["core/src parseur et optimiseur"]
  SV["server/src DDL"] --> CO
  CO --> LQ["linq4j/src"]
  CA["cassandra/"] --> CO
  ES["elasticsearch/"] --> CO
  KF["kafka/"] --> CO
  FL["file/"] --> CO
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site du projet.

## Coût et pièges
Gratuit. Il faut un environnement Java et Gradle pour construire. La prise en main demande de comprendre l'algèbre relationnelle et les règles d'optimisation. Le suivi des tickets passe par JIRA.

## Ce que ce n'est pas
Ce n'est pas une base de données : aucun stockage n'est fourni. Ce n'est pas un outil pour l'utilisateur final, mais une brique à intégrer dans un logiciel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À connaître si tu dois comprendre ou construire une couche SQL fédérée, car beaucoup de moteurs de données reposent sur ce genre de brique, mais tu ne l'utiliseras pas au quotidien.

