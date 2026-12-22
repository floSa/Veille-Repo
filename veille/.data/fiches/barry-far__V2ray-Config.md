---
schema: 1
depot: barry-far/V2ray-Config
source_readme_sha: 711f00a42119eab0
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# barry-far/V2ray-Config

> **Listes publiques** de configurations V2ray gratuites, à importer dans un client de proxy.

## Le problème
Sans serveur à soi, il est difficile de trouver des points de sortie pour contourner un filtrage.

## Ce que ça fait vraiment
Des scripts collectent et trient des liens, publiés en fichiers d'abonnement.
Classement par protocole : VMess, VLESS, Trojan, Shadowsocks, ShadowSocksR.
Mise à jour annoncée toutes les 15 minutes.

## Comment c'est branché
```mermaid
flowchart TD
  A["Files/app.py"] --> S["Files/sort.py"]
  S --> SUB["Sub1.txt à Sub8.txt et suivants"]
  SUB --> ALL["All_Configs_Sub.txt"]
  ALL --> B64["version base64"]
  S --> P["Splitted-By-Protocol"]
```

## Essayer
Aucune commande documentée. Copier une URL d'abonnement dans un client comme Hiddify ou v2rayNG.

## Coût et pièges
Gratuit, mais les serveurs sont tenus par des inconnus qui peuvent observer le trafic.

## Ce que ce n'est pas
Ce n'est pas un service fiable ni une garantie d'anonymat, malgré la promesse du README.
La légalité dépend du pays.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car faire passer des données par des proxys anonymes est un risque inacceptable.

