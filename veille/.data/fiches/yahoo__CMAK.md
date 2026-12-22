---
schema: 1
depot: yahoo/CMAK
source_readme_sha: 65f02ee9f854d25f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# yahoo/CMAK

> **Interface web** d'administration de clusters Apache Kafka, anciennement Kafka Manager.

## Le problème
Gérer topics, partitions et réassignations en ligne de commande sur plusieurs clusters est laborieux.

## Ce que ça fait vraiment
Inspecte brokers, topics, consommateurs et offsets de plusieurs clusters.
Crée et modifie des topics, lance élections et réassignations de partitions.
Des acteurs Akka lisent l'état via ZooKeeper et JMX ; authentification LDAP possible.

## Comment c'est branché
```mermaid
flowchart TD
  R["conf/routes"] --> C["controllers/Topic.scala"]
  C --> KM["KafkaManager.scala"]
  KM --> CMA["ClusterManagerActor.scala"]
  CMA --> ST["KafkaStateActor.scala"]
  CMA --> CMD["KafkaCommandActor.scala"]
  ST --> JMX["KafkaJMX.scala"]
```

## Essayer
```bash
./sbt clean dist
bin/cmak -Dconfig.file=/path/to/application.conf -Dhttp.port=8080
```

## Coût et pièges
Java 11+ et ZooKeeper obligatoires. Versions de Kafka annoncées : 0.8 à 0.11 seulement.
Sans SSL, les identifiants circulent en clair.

## Ce que ce n'est pas
Pas compatible d'après le README avec les Kafka récents, ni maintenu activement : dernier push en 2023.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un nouveau projet, à cause de la dépendance à ZooKeeper et des versions anciennes visées.

