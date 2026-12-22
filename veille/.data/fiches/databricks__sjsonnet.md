---
schema: 1
depot: databricks/sjsonnet
source_readme_sha: f4d4325f7e431336
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# databricks/sjsonnet

> **Interpréteur Jsonnet en Scala, pour générer de grosses configurations JSON ou YAML.**

## Le problème
Évaluer de gros fichiers Jsonnet avec les implémentations de référence devient lent dans une chaîne de configuration.

## Ce que ça fait vraiment
Évalue du Jsonnet sur JVM, GraalVM, Scala Native et JavaScript, en ligne de commande ou comme bibliothèque Java et Scala. Met en cache l'analyse et les valeurs paresseuses ; la bibliothèque standard est écrite en Scala. Un mode client-serveur réduit le démarrage de la JVM.

## Comment c'est branché
```mermaid
flowchart TD
  MILL["build.mill"] --> SRC["sjsonnet/src"]
  SRC --> JVM["src-jvm-native"]
  SRC --> JS["src-js"]
  SRC --> CLI["sjsonnet/client"]
  JS --> PLAY["playground"]
  BENCH["bench/src"] --> SRC
```

## Essayer
```bash
chmod +x sjsonnet.jar
./sjsonnet.jar foo.jsonnet
./mill playground.start
```

## Coût et pièges
Java requis pour le JAR. Le démarrage de la JVM ajoute environ une seconde ; la récursion profonde demande d'augmenter la pile.

## Ce que ce n'est pas
Ce n'est pas un moteur de déploiement : il produit seulement la configuration. Le gain de vitesse annoncé repose sur un benchmark de 2023 avec JVM chaude.

## Alternatives
- google/go-jsonnet : implémentation en Go, sans JVM.
- jrsonnet : autre implémentation native citée par le README.

## Pour toi
Surveiller, car il sert si tes manifestes de déploiement sont en Jsonnet et lents à générer ; sinon rien à changer.

