---
schema: 1
depot: jacoco/jacoco
source_readme_sha: b211afe5e4b801a8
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

# jacoco/jacoco

> **Outil de couverture de code Java**, pour les équipes qui veulent mesurer leurs tests.

## Le problème
Sans mesure, on ignore quelles parties du code les tests n'exécutent jamais.

## Ce que ça fait vraiment
Un agent d'exécution instrumente le bytecode, le cœur analyse les données recueillies.
Produit des rapports HTML, XML ou CSV.
S'intègre par un plugin Maven, des tâches Ant ou une ligne de commande.

## Comment c'est branché
```mermaid
flowchart TD
  AG["org.jacoco.agent.rt"] --> CORE["org.jacoco.core"]
  CORE --> REP["org.jacoco.report"]
  MVN["jacoco-maven-plugin"] --> AG
  MVN --> REP
  ANT["org.jacoco.ant"] --> REP
  CLI["org.jacoco.cli"] --> REP
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux pages Maven, Ant et CLI.

## Coût et pièges
Gratuit, réservé à la JVM. Le README annonce la licence Eclipse Public, que GitHub n'identifie pas.

## Ce que ce n'est pas
Une couverture élevée ne prouve pas que les tests vérifient quelque chose.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si tu as du code Java ou Scala à tester ; inutile pour Python.

