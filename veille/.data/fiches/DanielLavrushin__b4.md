---
schema: 1
depot: DanielLavrushin/b4
source_readme_sha: e4fa835243f662cb
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# DanielLavrushin/b4

> **Service** Linux contournant le blocage par inspection de paquets, pour routeurs, serveurs et postes.

## Le problème
Certains fournisseurs bloquent des sites en inspectant le trafic (DPI), sans solution simple pour tout le réseau.

## Ce que ça fait vraiment
Réécrit les paquets via NFQUEUE (fragmentation, faux paquets) pour que le DPI ne classe pas la connexion. Les « sets » associent domaines ou IP à des stratégies, du DNS et un routage. Une découverte automatique teste les stratégies, et l'interface web écoute sur le port 7000.

## Comment c'est branché
```mermaid
flowchart TD
  UI["hub/ui"] --> HT["src/http"]
  HT --> CF["src/config"]
  DV["src/discovery"] --> CF
  CF --> NF["src/nfq"]
  TB["src/tables"] --> NF
  IM["installer/main.sh"] --> IP["installer/platforms"]
```

## Essayer
```bash
docker run -d --name b4 --network host \
  --cap-add NET_ADMIN --cap-add NET_RAW --cap-add SYS_MODULE \
  -v /etc/b4:/etc/b4 \
  lavrushin/b4:latest
```

## Coût et pièges
Exige root et un hôte Linux avec `--network host`. L'interface et l'API sont sans authentification tant qu'identifiant et mot de passe ne sont pas définis.

## Ce que ce n'est pas
Ni un VPN ni un outil d'anonymat. Le DoH propre aux appareils contourne sa gestion DNS, et la légalité dépend du pays.

## Alternatives
zapret : techniques DPI dont B4 s'inspire.
byedpi : contournement fondé sur un proxy.
GoodbyeDPI : pour Windows.

## Pour toi
À ignorer : outil réseau contre la censure, sans usage data ou MLOps, et qui demande des privilèges root étendus.

