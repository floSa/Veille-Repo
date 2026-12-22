---
schema: 1
depot: zabbix/community-templates
source_readme_sha: 0e3ede49185d7d6a
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# zabbix/community-templates

> **Catalogue communautaire** de modèles de supervision Zabbix, pour administrateurs système et réseau.

## Le problème
Écrire à la main les métriques et alertes pour chaque équipement ou application prend beaucoup de temps.

## Ce que ça fait vraiment
Regroupe des modèles par catégorie puis par constructeur : réseau, serveurs, stockage, systèmes, bases de données, virtualisation, onduleurs, imprimantes. On télécharge un modèle, on l'importe dans la version de Zabbix visée et on configure l'hôte. On y trouve aussi des cas comme Kafka, Kubernetes, Docker ou les capteurs GPU NVIDIA et Intel.

## Comment c'est branché
```mermaid
flowchart TD
  A["Network_Devices"] --> E["README.md index"]
  B["Server_Hardware"] --> E
  C["Databases"] --> E
  D["Virtualization"] --> E
  F["Power_(UPS)"] --> E
  E --> G["Import dans Zabbix"]
```

## Essayer
Aucune commande documentée : télécharger le fichier du modèle, l'importer dans Zabbix, suivre ses prérequis puis l'associer à un hôte.

## Coût et pièges
Il faut un serveur Zabbix. La qualité, la version visée et la documentation varient d'un modèle à l'autre, avec des doublons et des noms en plusieurs langues : teste avant production.

## Ce que ce n'est pas
Pas les modèles officiels livrés avec Zabbix, ni un outil de supervision autonome. Aucune garantie de maintenance par modèle.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : utile si ton infrastructure ou tes serveurs de calcul sont supervisés par Zabbix, sinon sans intérêt puisque les modèles ne servent qu'à lui.

