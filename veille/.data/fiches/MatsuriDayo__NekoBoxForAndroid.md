---
schema: 1
depot: MatsuriDayo/NekoBoxForAndroid
source_readme_sha: 47c54a262571f4b7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, archivé]
verdict: ignorer
---

# MatsuriDayo/NekoBoxForAndroid

> **Client proxy Android** basé sur sing-box, pour utilisateurs qui disposent de leurs propres serveurs.

## Le problème
Configurer plusieurs protocoles de proxy sur Android demande une interface unique.

## Ce que ça fait vraiment
Une interface Kotlin gère profils et abonnements et pilote un service VPN.
Le moteur `libcore`, en Go sur sing-box, achemine le trafic.
Un tableau de bord web est embarqué.

## Comment c'est branché
```mermaid
flowchart TD
  U["MainActivity"] --> A["ISagerNetService.aidl"]
  A --> P["ProxyService.kt"]
  D["Room database"] --> P
  S["SubscriptionUpdater.kt"] --> D
  P --> C["libcore (Go)"]
  V["VpnService.kt"] --> C
  C --> N["réseau"]
```

## Essayer
Aucune commande documentée : télécharger l'APK depuis les GitHub Releases.

## Coût et pièges
Le dépôt est archivé. La version Google Play est contrôlée par un tiers et non libre : ne pas l'installer.
Il faut ses propres nœuds ou abonnements.

## Ce que ce n'est pas
Pas un fournisseur de VPN : aucun serveur inclus.
Plus de maintenance attendue sur ce dépôt.

## Alternatives
- SagerNet/SagerNet : l'interface Android dont il reprend des éléments.
- shadowsocks/shadowsocks-android : client plus ciblé.

## Pour toi
À ignorer : client proxy archivé, risqué à adopter et sans rapport avec la data ou l'IA.

