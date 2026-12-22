---
schema: 1
depot: nelvko/clash-for-linux-install
source_readme_sha: 7d054352a0a6be4b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nelvko/clash-for-linux-install

> **Ancien nom de clashctl** : installation et pilotage du proxy Mihomo sous Linux.

## Le problème
Installer et administrer un client proxy sur un serveur Linux à la main est répétitif.

## Ce que ça fait vraiment
Même arborescence et même README que `nelvko/clashctl`.
`install.sh` prépare le service, `clashctl.sh` répartit les commandes : activation, abonnements, mode TUN, mise à jour.

## Comment c'est branché
```mermaid
flowchart TD
  INST["install.sh"] --> SD["scripts/init/systemd.sh"]
  CTL["clashctl.sh"] --> ON["on.sh et off.sh"]
  CTL --> SUB["sub.sh"]
  ON --> SVC["lib/service.sh"]
  SUB --> CONV["lib/convert.sh"]
  SVC --> LOCK["lib/operation-lock.sh"]
```

## Essayer
```bash
clashctl on
clashctl update
clashctl upgrade
```

## Coût et pièges
Gratuit ; abonnement proxy à ta charge. Installation par `curl | bash` via un accélérateur tiers.

## Ce que ce n'est pas
Ce n'est pas un projet distinct de clashctl : c'est un doublon dans le catalogue.
Aucun serveur proxy fourni.

## Alternatives
nelvko/clashctl : nom actuel du même projet.

## Pour toi
À ignorer : doublon d'un outil réseau déjà sans intérêt data.

