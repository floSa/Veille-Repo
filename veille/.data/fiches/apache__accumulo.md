---
schema: 1
depot: apache/accumulo
source_readme_sha: e12fc59311cba552
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/accumulo

> **Base clé/valeur** triée et distribuée au-dessus de Hadoop, pour de grands volumes en cluster.

## Le problème
Stocker et relire de très grands jeux de données triés dépasse une seule machine.
HDFS seul n'offre pas d'accès par clé.

## Ce que ça fait vraiment
Les données sont découpées en tablets, réparties par un manager et servies par des tablet servers.
HDFS assure le stockage et ZooKeeper le consensus.
Des clients, un shell et une intégration MapReduce y accèdent, avec une interface de supervision.

## Comment c'est branché
```mermaid
flowchart TD
  SH["shell/"] --> CORE["core/src"]
  MR["hadoop-mapreduce/"] --> CORE
  CORE --> BASE["server/base"]
  BASE --> MGR["server/manager"]
  BASE --> TS["server/tserver"]
  BASE --> MON["server/monitor"]
  MINI["minicluster/"] --> BASE
```

## Essayer
```bash
mvn package
```
Ajouter `-DskipTests` pour sauter les tests.

## Coût et pièges
Gratuit, mais il faut exploiter un cluster HDFS et ZooKeeper, avec Java et Maven. Le logiciel contient de la cryptographie soumise à des règles d'exportation.

## Ce que ce n'est pas
Pas une base relationnelle ni une base embarquée.
Sans infrastructure Hadoop existante, le coût d'exploitation est disproportionné.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller seulement si ta plateforme data repose déjà sur Hadoop, sinon le cluster à maintenir pèse trop lourd.

