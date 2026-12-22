---
schema: 1
depot: facebookincubator/muse-gadget-sdk
source_readme_sha: 6d2133c8f1dfd2a0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: ignorer
---

# facebookincubator/muse-gadget-sdk

> **SDK et firmwares pour fabriquer des objets connectés à l'assistant Muse.**

## Le problème
Relier une carte électronique à un assistant demande d'écrire soi-même firmware, audio, appairage et protocole.

## Ce que ça fait vraiment
SDK pour ESP32, Raspberry Pi ou Linux, Zephyr (XIAO nRF54L15 Sense) et Beken BK7258. Code C partagé dans `xplat/`, protocoles documentés dans `protocols/`, applications de test mobiles et flasheur web pour ESP32.

## Comment c'est branché
```mermaid
flowchart TD
  XP["xplat/"] --> ESP["esp32/main"]
  XP --> BEK["beken/projects"]
  XP --> ZEP["zephyr/src"]
  PRO["protocols/"] --> ESP
  PRO --> LIN["linux/src"]
  FL["web-flasher/flasher-core.js"] --> ESP
```

## Essayer
Aucune commande documentée dans le README racine. Chaque SDK a son `README.md`, et le Web Flasher s'utilise sous Chrome ou Edge.

## Coût et pièges
Matériel à acheter, jeton SDK obligatoire avec conditions à accepter, et application Muse avec les appareils communautaires activés. Le README avertit des risques de carte brickée et de garantie annulée.

## Ce que ce n'est pas
Pas un assistant local : les gadgets dépendent de Muse. L'en-tête du README mentionne Apache 2.0, mais le catalogue ne relève aucune licence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu utilises Muse et bricoles de l'embarqué, car rien ne sert hors de cet écosystème.

