---
schema: 1
depot: alibaba/arthas
source_readme_sha: a3d0ea624218f30d
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# alibaba/arthas

> **Diagnostic à chaud** d'applications Java en production, sans redémarrage ni modification du code.

## Le problème
En production, on ne peut ni brancher un débogueur ni redéployer juste pour ajouter des logs.

## Ce que ça fait vraiment
S'attache à une JVM en marche et observe paramètres, retours et exceptions des méthodes.
Trace les appels lents, décompile, recharge des classes et génère des flame graphs.
Accès par ligne de commande, console web ou serveur MCP présent dans le dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  B["Bootstrap.java"] --> A["ArthasAgent.java"]
  A --> J["JVM cible"]
  T["TelnetConsole.java"] --> C["CommandExecutorImpl.java"]
  M["McpServer.java"] --> C
  C --> I["TransformerManager.java"]
  I --> R["résultats"]
```

## Essayer
```bash
curl -O https://arthas.aliyun.com/arthas-boot.jar
java -jar arthas-boot.jar
```

## Coût et pièges
Java 8 ou plus requis. La console distante et le rechargement de classes donnent un fort pouvoir sur le processus : restreindre l'accès.

## Ce que ce n'est pas
Pas une solution de supervision continue, et rien pour Python. L'instrumentation a un coût sur les méthodes observées.

## Alternatives
Aucune nommée dans le README hors dérivés (Bistoury).

## Pour toi
À surveiller : précieux seulement si tu exploites des services JVM, par exemple autour de Spark ou Kafka.

