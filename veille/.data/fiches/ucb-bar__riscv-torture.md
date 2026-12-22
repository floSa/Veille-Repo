---
schema: 1
depot: ucb-bar/riscv-torture
source_readme_sha: 545b0730024dac5b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# ucb-bar/riscv-torture

> **Générateur de tests aléatoires** RISC-V pour vérifier un processeur contre le simulateur Spike.

## Le problème
Les tests écrits à la main couvrent mal les enchaînements d'instructions d'un processeur.

## Ce que ça fait vraiment
`generator` mélange des séquences écrites à la main avec allocation aléatoire des registres.
`testrun` compare la signature d'un simulateur à celle de Spike et isole le segment fautif.
`overnight` répète la campagne pendant une durée donnée.

## Comment c'est branché
```mermaid
flowchart TD
  A["config/default.config"] --> B["generator main.scala"]
  B --> C["Prog.scala et InstSeq.scala"]
  C --> D["HWRegPool.scala"]
  D --> E["output/Makefile"]
  E --> F["testrun main.scala"]
  G["overnight main.scala"] --> F
```

## Essayer
```bash
git submodule update --init
make igentest
./sbt generator/run
```

## Coût et pièges
Scala, sbt et la chaîne RISC-V avec Spike requis ; la torture du RTL est limitée par la bibliothèque de processus Scala.

## Ce que ce n'est pas
Ce n'est pas une preuve formelle ni une couverture mesurée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf vérification matérielle, hors champ data.

