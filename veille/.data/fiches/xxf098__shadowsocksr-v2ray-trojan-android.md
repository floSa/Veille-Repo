---
schema: 1
depot: xxf098/shadowsocksr-v2ray-trojan-android
source_readme_sha: 06307b93d5d53bd8
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# xxf098/shadowsocksr-v2ray-trojan-android

> Client Android de proxy ShadowsocksR, V2Ray et Trojan, pour qui possède un serveur.

## Le problème
Utiliser ces protocoles sur Android demande un client qui les gère ensemble.

## Ce que ça fait vraiment
Il stocke profils et abonnements, puis fait passer le trafic par un service VPN local.
La couche tun2socks en Go et des binaires natifs transportent les flux.
Les abonnements se mettent à jour par une tâche dédiée.

## Comment c'est branché
```mermaid
flowchart TD
  act["Shadowsocks.scala"] --> db["database/"]
  sub["SubscriptionService.scala"] --> db
  act --> base["BaseService.scala"]
  base --> vpn["ShadowsocksVpnService.scala"]
  vpn --> v2["V2RayVpnThread.scala"]
  v2 --> t2s["tun2socks/"]
```

## Essayer
```bash
git submodule update --init
./build.sh
sbt clean android:package-release
```

## Coût et pièges
Il faut un serveur proxy ; la compilation exige JDK 1.8, SBT 0.13, le NDK r20b ou r21e et une clé de signature, et échoue sous Windows.

## Ce que ce n'est pas
Pas un fournisseur de proxy ni de VPN.
Chaîne de compilation ancienne et sans push depuis février 2024.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : client réseau Android vieillissant, sans rapport avec la data ou le MLOps.

