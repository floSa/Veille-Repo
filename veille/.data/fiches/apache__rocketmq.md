---
schema: 1
depot: apache/rocketmq
source_readme_sha: 059527d7884b317b
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/rocketmq

> **Plateforme distribuée de messagerie et de streaming** Java, pour systèmes à fort débit.

## Le problème
Découpler des services avec des messages ordonnés, transactionnels et rejouables est difficile à bâtir soi-même.

## Ce que ça fait vraiment
NameServer assure la découverte des routes, les brokers persistent les messages dans un CommitLog.
Publication, abonnement, requête-réponse, messages transactionnels, ordre FIFO, rejeu par temps ou offset.
Proxy gRPC, MQTT et JMS, avec authentification et filtrage SQL.

## Comment c'est branché
```mermaid
flowchart TD
  C["clients Java"] --> N["NameServer"]
  C --> B["BrokerController"]
  B --> N
  B --> M["DefaultMessageStore"]
  M --> L["CommitLog"]
  P["Proxy"] --> B
  K["Controller"] --> B
```

## Essayer
```bash
nohup sh mqnamesrv &
nohup sh mqbroker -n localhost:9876 &
docker run -it --net=host apache/rocketmq ./mqnamesrv
```

## Coût et pièges
Gratuit sous Apache-2.0. JDK 8 ou plus, plusieurs processus à exploiter en cluster ; Kubernetes via un opérateur séparé.

## Ce que ce n'est pas
Pas un moteur de calcul de flux complet ni une base de données.
Un seul broker de test n'est pas une installation à haute disponibilité.

## Alternatives
non documenté

## Pour toi
À surveiller : option solide pour alimenter des pipelines temps réel, à retenir seulement si l'écosystème est déjà Java.

