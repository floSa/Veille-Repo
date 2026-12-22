---
schema: 1
depot: bitaxeorg/ESP-Miner
source_readme_sha: 12563e68e4c0b077
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# bitaxeorg/ESP-Miner

> **Firmware** ESP32 des mineurs Bitcoin Bitaxe, avec interface d'administration AxeOS.

## Le problème
Un mineur ASIC a besoin d'un logiciel pour dialoguer avec le pool, piloter les puces et surveiller la chauffe.

## Ce que ça fait vraiment
Reçoit le travail par Stratum V1 ou V2, le distribue aux puces ASIC et renvoie les parts.
Surveille alimentation et température.
Interface web embarquée et API REST et WebSocket, découverte mDNS.

## Comment c'est branché
```mermaid
flowchart TD
  ST["stratum_task.c"] --> CJ["create_jobs_task.c"]
  CJ --> MJ["components/mining_job"]
  MJ --> AS["components/asic"]
  AS --> AR["asic_result_task.c"]
  AR --> ST
  HS["http_server.c"] --> AX["axe-os"]
```

## Essayer
```bash
pip install --upgrade bitaxetool
bitaxetool --config ./configs/config-401.csv
curl http://YOUR-BITAXE-IP/api/system/info
```

## Coût et pièges
Il faut un Bitaxe et payer l'électricité. L'overclocking sans refroidissement peut endommager l'appareil. Certains routeurs bloquent le minage.

## Ce que ce n'est pas
Pas un logiciel de minage sur PC.
Rien ne garantit un gain : le README ne chiffre aucune rentabilité.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer : le minage matériel n'apporte rien à un travail data ou IA.

