---
schema: 1
depot: nrfconnect/sdk-zephyr
source_readme_sha: f2bc73e25fd06244
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# nrfconnect/sdk-zephyr

> **Version Nordic** du système temps réel Zephyr pour développeurs d'objets embarqués contraints.

## Le problème
Programmer des microcontrôleurs variés demande des pilotes, des piles réseau et une couche matérielle communes. Les réécrire par puce est intenable.

## Ce que ça fait vraiment
Il fournit un noyau de faible empreinte pour ARM, x86, RISC-V et d'autres architectures. La carte choisie détermine la puce et la description matérielle. Les applications utilisent pilotes et sous-systèmes, dont Bluetooth, réseau et USB, par une API commune.

## Comment c'est branché
```mermaid
flowchart TD
  west["west.yml"] --> cmake["CMakeLists.txt et Kconfig"]
  cmake --> boards["boards/"]
  boards --> soc["soc/"]
  soc --> arch["arch/"]
  drivers["drivers/"] --> api["include/zephyr"]
  subsys["subsys/"] --> api
  samples["samples/"] --> api
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage en ligne.

## Coût et pièges
Il faut une chaîne de compilation croisée et du matériel cible. Licence Apache-2.0.

## Ce que ce n'est pas
Ce n'est pas le Zephyr d'origine, maintenu sur `zephyrproject-rtos/zephyr`, et ce n'est pas un système pour ordinateur classique.

## Alternatives
zephyrproject-rtos/zephyr : le projet amont, à préférer hors matériel Nordic.

## Pour toi
À ignorer sauf projet embarqué sur puce Nordic : l'IA embarquée n'est pas abordée dans le README.

