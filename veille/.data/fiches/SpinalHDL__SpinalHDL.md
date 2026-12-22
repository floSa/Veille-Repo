---
schema: 1
depot: SpinalHDL/SpinalHDL
source_readme_sha: 878042ee0a103713
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# SpinalHDL/SpinalHDL

> **Langage** en Scala pour décrire du matériel numérique et générer du VHDL ou du Verilog.

## Le problème
VHDL et Verilog sont verbeux et offrent peu d'abstraction pour paramétrer un circuit.

## Ce que ça fait vraiment
Décrit des composants au niveau RTL avec la programmation objet et fonctionnelle de Scala.
Élabore une représentation interne puis émet du VHDL ou du Verilog utilisable par les outils EDA.
Fournit une bibliothèque de bus, flux et périphériques, la simulation et la vérification formelle.

## Comment c'est branché
```mermaid
flowchart TD
  API["Spinal.scala"] --> CM["Component.scala"]
  CM --> EL["Phase.scala"]
  EL --> IR["Expression.scala"]
  IR --> EM["Emetteurs VHDL et Verilog"]
  LIB["spinal.lib (Stream, Pipeline)"] --> CM
  SIM["SimManager.scala"] --> CM
```

## Essayer
Aucune commande documentée. Ajouter les dépendances à un projet SBT :
```bash
libraryDependencies ++= Seq("com.github.spinalhdl" % "spinalhdl-core_2.12" % "latest.release")
```

## Coût et pièges
Gratuit. Java et Scala sont nécessaires ; la ligne ci-dessus va dans `build.sbt`.
La synthèse sur FPGA dépend d'outils EDA à fournir.

## Ce que ce n'est pas
Pas un outil de synthèse de haut niveau (HLS) ni un compilateur de modèles ML vers FPGA.

## Alternatives
Aucune nommée dans le README hormis VHDL, Verilog et SystemVerilog.

## Pour toi
À ignorer sauf si tu conçois des accélérateurs matériels : c'est un métier de conception de circuits, pas de ML.

