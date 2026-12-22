---
schema: 1
depot: apache/hadoop
source_readme_sha: f34824f4c820b808
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [matière insuffisante]
verdict: surveiller
---

# apache/hadoop

> **Socle de stockage et calcul distribués** pour les équipes exploitant de gros volumes de données.

## Le problème
Des données trop grosses pour une machine exigent stockage réparti et ordonnancement des tâches.

## Ce que ça fait vraiment
L'arbre du dépôt contient HDFS, l'ordonnanceur YARN, le transport RPC et un client natif.
Des connecteurs ouvrent des stockages objet cloud comme Google, Tencent ou Huawei.
Le README n'énumère pas de fonctionnalités : il ne traite que de cryptographie.

## Comment c'est branché
```mermaid
flowchart TD
  USER["Utilisateur"] --> GCS["GoogleHadoopFileSystem.java"]
  GCS --> ADP["GoogleCloudStorage.java"]
  NN["NameNode"] --> SPS["StoragePolicySatisfyManager.java"]
  NN --> RET["NNStorageRetentionManager.java"]
  RPC["ProtobufRpcEngine2.java"] --> HDR["ProtobufRpcEngine.proto"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site et au wiki.

## Coût et pièges
Besoin réel : Java et un cluster. Exploitation lourde ; le logiciel cryptographique peut être soumis à des restrictions d'export.

## Ce que ce n'est pas
Pas une base de données interactive.
Pas un outil à lancer sur un coin de portable sans configuration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : connaître HDFS et YARN reste utile pour des plateformes existantes, moins pour un nouveau projet.

