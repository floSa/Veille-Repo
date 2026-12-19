---
schema: 1
depot: skydive-project/skydive
source_readme_sha: b542f37ed9ee856e
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# skydive-project/skydive

> Analyseur de topologie et de flux réseau en temps réel, pour opérateurs d'infrastructures virtualisées et Kubernetes.

## Le problème
Comprendre ce qui se passe dans un réseau de VM et conteneurs demande de recoller topologie, flux et historique à la main.

## Ce que ça fait vraiment
Des agents collectent topologie et flux et les envoient à un analyseur central ; tout est stocké dans Elasticsearch. Requêtes en langage Gremlin, API REST, interface web et ligne de commande. Connecteurs OpenStack, Docker, OpenContrail, Kubernetes, sans dépendre d'un SDN particulier. On peut suivre un flux le long d'un chemin, avec historique complet.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Agents Skydive] --> B[Analyzer]
  B --> C[Elasticsearch]
  B --> D[Interface web 8082]
  B --> E[API REST Gremlin]
  A --> F[Connecteurs Docker K8s OpenStack]
```

## Essayer
```console
curl -Lo - https://github.com/skydive-project/skydive-binaries/raw/jenkins-builds/skydive-latest.gz | gzip -d > skydive && chmod +x skydive && sudo mv skydive /usr/local/bin/
SKYDIVE_ETCD_DATA_DIR=/tmp SKYDIVE_ANALYZER_LISTEN=0.0.0.0:8082 sudo -E /usr/local/bin/skydive allinone
```

## Coût et pièges
Gratuit. Le mode all-in-one se lance avec sudo ; l'historique complet demande Elasticsearch (via Docker Compose). Le dernier push date de septembre 2025, soit plus d'un an, avec 133 issues ouvertes.

## Ce que ce n'est pas
Pas un outil de supervision de modèles ni d'ordonnancement. Pas de signe d'activité récente à la date du catalogue.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer : observabilité réseau pour infra, délaissée depuis plus d'un an ; pour du MLOps sur Kubernetes, un outil activement maintenu sera plus sûr.

