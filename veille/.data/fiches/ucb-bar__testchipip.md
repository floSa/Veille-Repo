---
schema: 1
depot: ucb-bar/testchipip
source_readme_sha: 5e8819149bd2973a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# ucb-bar/testchipip

> **Composants matériels Chisel** pour puces de test, issus de Berkeley et utilisés avec Chipyard.

## Le problème
Amorcer, simuler et faire communiquer une puce de test demande des blocs que chaque projet referait.

## Ce que ça fait vraiment
Amorçage et registres de reset, horloges, sérialisation TileLink, liaisons puce à puce.
Mémoires simulées (DRAMSim), bloc de stockage pour FireSim, interfaces TSI, UART et SPI.
Une bootrom et l'outil hôte `uart_tsi` dialoguent avec un FPGA ou une puce.

## Comment c'est branché
```mermaid
flowchart TD
A1["scala/boot"] --> C1["bootrom"]
A2["scala/serdes"] --> A4["scala/soc"]
A3["scala/tsi"] --> A4
A5["scala/ctc"] --> A2
B3["scala/dram"] --> B2["resources/csrc"]
C2["uart_tsi"] --> A3
```

## Essayer
Aucune commande shell documentée ; en `build.sbt` :
```bash
# libraryDependencies += "edu.berkeley.cs" %% "testchipip" % "1.0-020719-SNAPSHOT"
```

## Coût et pièges
Chaîne Scala et sbt avec rocket-chip.
La version citée est un snapshot ancien : vérifier la dernière sur Sonatype. Dromajo et TLNetwork sont dépréciés.

## Ce que ce n'est pas
Pas un processeur ni un SoC complet.
Pas un accélérateur d'IA.

## Alternatives
- Constellation NoC : recommandé par le README à la place de `TLNetwork` pour un réseau sur puce.

## Pour toi
Ignorer sauf conception de puces avec Chipyard, car c'est du matériel pur.

