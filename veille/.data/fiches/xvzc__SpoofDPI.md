---
schema: 1
depot: xvzc/SpoofDPI
source_readme_sha: 3b3323fd64d61632
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# xvzc/SpoofDPI

> **Proxy local** qui contourne l'inspection de paquets utilisée pour censurer des sites.

## Le problème
Certains réseaux censurent des sites en inspectant le début des connexions TLS.

## Ce que ça fait vraiment
Lance un proxy HTTP, SOCKS5 ou une interface TUN.
Applique des règles et un résolveur DNS à chaque connexion.
Fragmente la poignée de main TLS pour tromper l'inspection.
Disponible sur ordinateur, pas sur iOS ni Android.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["cmd/spoofdpi/main.go"] --> CONF["config/load.go"]
  MAIN --> HTTP["handler_https.go"]
  MAIN --> SOCKS["handler_connect.go"]
  HTTP --> RULE["rule/set.go"]
  RULE --> DNS["dns/resolver.go"]
  HTTP --> DES["desync/tls.go"]
  DES --> PKT["packet/tcp_writer.go"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation officielle.

## Coût et pièges
Gratuit. Ne télécharger que depuis GitHub ou les gestionnaires de paquets officiels, des copies pouvant être malveillantes. Contourner un filtrage peut enfreindre la loi ou le règlement de ton réseau.

## Ce que ce n'est pas
Ce n'est pas un VPN : ni anonymat ni chiffrement ajouté.

## Alternatives
- dilluti0n/DPIBreak : contournement au niveau noyau sous Linux et Windows.
- GoodbyeDPI et Green Tunnel : cités comme inspirations.

## Pour toi
À ignorer : sans usage data ou IA, et risqué sur un réseau d'entreprise.

