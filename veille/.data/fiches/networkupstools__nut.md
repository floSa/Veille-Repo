---
schema: 1
depot: networkupstools/nut
source_readme_sha: 54f0efe5ca2cf62a
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# networkupstools/nut

> Ensemble de programmes pour surveiller et piloter onduleurs (UPS) et PDU, avec arrêt propre des machines.

## Le problème
Quand le courant saute, les serveurs doivent s'éteindre proprement avant que la batterie du onduleur soit vide.

## Ce que ça fait vraiment
Des pilotes parlent aux équipements et les ramènent à une interface commune. Le serveur `upsd` met ces données en cache et répond aux clients. `upsmon` arrête le système avant la fin de batterie, `upsc` interroge les variables, des CGI affichent l'état sur le web. Plusieurs machines peuvent dépendre d'un même onduleur (mode primaire et secondaire).

## Comment c'est branché
```mermaid
flowchart TD
  UPS["UPS PDU SCD Devices"] --> DRV["Drivers drivers/main.c"]
  DRV --> UPSD["upsd server/upsd.c"]
  UPSD --> LIB["upsclient.c"]
  LIB --> MON["upsmon.c"]
  LIB --> CMD["upscmd.c"]
  CONF["ups.conf upsconf.c"] --> UPSD
```

## Essayer
```bash
/usr/local/ups/sbin/upsdrvctl start
/usr/local/ups/bin/upsc sparky@localhost
```

## Coût et pièges
Gratuit. Il faut un onduleur compatible (liste de compatibilité matérielle) et la configuration dans `ups.conf`. Attention : `upsdrvctl shutdown` coupe l'onduleur et peut corrompre des systèmes de fichiers montés. Le texte du README fourni est tronqué.

## Ce que ce n'est pas
Pas un outil de supervision logicielle : il gère du matériel électrique. Les correctifs ne sont pas rétroportés sur les anciennes versions. La licence est présente mais non identifiée par GitHub.

## Alternatives
Apcupsd : le README cite un pilote passerelle `apcupsd-ups` vers ce démon pour les onduleurs APC.

## Pour toi
À ignorer : utile pour un homelab ou une baie de serveurs GPU sur onduleur, sans rapport avec la veille data/IA.

