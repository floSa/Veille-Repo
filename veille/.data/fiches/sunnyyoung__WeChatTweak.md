---
schema: 1
depot: sunnyyoung/WeChatTweak
source_readme_sha: 0acb1a3f73d68609
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# sunnyyoung/WeChatTweak

> **Outil en ligne de commande qui modifie le client WeChat sur macOS.**

## Le problème
Le client WeChat officiel n'offre ni multi-instance ni conservation des messages retirés.

## Ce que ça fait vraiment
Applique un correctif au client installé selon sa version, à partir de `config.json` : blocage du retrait de messages, blocage des mises à jour automatiques, plusieurs instances.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.swift"] --> CMD["Command.swift"]
  CMD --> CONF["Config.swift"]
  CMD --> PATCH["Patcher.swift"]
  CONF --> JSON["config.json"]
  PKG["Package.swift"] --> MAIN
```

## Essayer
```bash
brew install sunnyyoung/tap/wechattweak
wechattweak versions
wechattweak patch
```

## Coût et pièges
Gratuit. Modifier le binaire peut enfreindre les conditions de WeChat et exposer le compte ; seules certaines versions sont prises en charge.

## Ce que ce n'est pas
Pas un client alternatif ni un produit officiel. Le README très court ne décrit ni les risques ni le mécanisme.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Aucun intérêt data ou IA, et un risque réel pour le compte utilisé.

