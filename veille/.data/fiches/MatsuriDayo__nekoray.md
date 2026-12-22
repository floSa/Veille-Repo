---
schema: 1
depot: MatsuriDayo/nekoray
source_readme_sha: 30715444d4c68d6f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, archivé, dernier commit ancien]
verdict: ignorer
---

# MatsuriDayo/nekoray

> **Interface Qt** de gestion de proxys pour Windows et Linux, avec sing-box comme moteur.

## Le problème
Configurer sing-box à la main en JSON est fastidieux.
Gérer plusieurs profils et abonnements l'est encore plus.

## Ce que ça fait vraiment
L'interface Qt édite des profils (SOCKS, Shadowsocks, VMess, VLESS, Trojan, TUIC, etc.) et importe des abonnements.
`ConfigBuilder.cpp` génère la configuration, envoyée par gRPC au cœur Go `nekobox_core` qui pilote sing-box.

## Comment c'est branché
```mermaid
flowchart TD
  MW["ui/mainwindow.cpp"] --> ED["dialog_edit_profile.cpp"]
  ED --> DB["db/Database.cpp"]
  SUB["sub/GroupUpdater.cpp"] --> FMT["fmt/Link2Bean.cpp"]
  FMT --> DB
  DB --> CB["db/ConfigBuilder.cpp"]
  MW --> GRPC["rpc/gRPC.cpp"]
  GRPC --> CORE["nekobox_core/core_box.go"]
```

## Essayer
```bash
scoop install nekoray
```

## Coût et pièges
Gratuit. Sous Windows, le runtime C++ de Microsoft peut manquer. Dépôt archivé : aucun correctif de sécurité à attendre pour un outil qui fait passer ton trafic.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur n'est fourni.
Le dépôt ne sera plus maintenu.

## Alternatives
Aucune nommée comme alternative dans le README.

## Pour toi
À ignorer : archivé et sans lien avec la data ou le MLOps.

