---
schema: 1
depot: apache/incubator-seata
source_readme_sha: fd4d38efdadc0a11
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/incubator-seata

> **Coordination de transactions distribuées** pour microservices Java, destinée aux équipes backend.

## Le problème
Avec une base par service, une opération à cheval sur plusieurs services peut rester à moitié faite.

## Ce que ça fait vraiment
Un coordinateur (TC) suit les transactions globales et pilote commit ou rollback.
Le gestionnaire de transaction les délimite, les gestionnaires de ressources inscrivent les branches.
Un identifiant XID se propage le long des appels.

## Comment c'est branché
```mermaid
flowchart TD
  SP["spring/"] --> TX["integration-tx-api/"]
  TX --> C["core/"]
  RM["rm-datasource/"] --> C
  SG["saga/"] --> C
  C --> S["server/"]
  RM --> P["sqlparser/"]
```

## Essayer
Aucune commande documentée : le README donne une dépendance Maven (`org.apache.seata:seata-all`, version 2.5.0) et renvoie au guide.

## Coût et pièges
Java requis et un serveur coordinateur à exploiter en plus des bases.
Projet encore en incubation Apache.

## Ce que ce n'est pas
Pas un bus de messages ni un orchestrateur de tâches.
Il n'élimine pas le coût de concevoir des services cohérents.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : problème de microservices Java transactionnels, éloigné des pipelines data et ML.

