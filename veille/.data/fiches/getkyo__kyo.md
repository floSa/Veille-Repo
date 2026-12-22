---
schema: 1
depot: getkyo/kyo
source_readme_sha: f1d7914f7212c5bf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# getkyo/kyo

> **Boîte à outils Scala 3 à effets algébriques pour écrire des applications sûres et concurrentes.**

## Le problème
En Scala classique, rien n'oblige à traiter une erreur, fermer une ressource ou attendre une tâche concurrente.

## Ce que ça fait vraiment
Le type `A < S` liste les effets dont un calcul a besoin, et le compilateur refuse de l'exécuter tant qu'ils ne sont pas traités.
Des modules couvrent concurrence, HTTP, SQL (PostgreSQL, MySQL, SQLite, Dolt), schémas et flux durables.
Un même code cible JVM, JavaScript, Scala Native et WebAssembly.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["kyo-core"] --> DATA["kyo-data"]
  NET["kyo-net"] --> CORE
  HTTP["kyo-http"] --> NET
  SQL["kyo-sql"] --> NET
  MCP["kyo-mcp"] --> HTTP
  TEST["kyo-test"] --> CORE
```

## Essayer
Aucune commande shell documentée dans l'extrait. Dépendance à ajouter à `build.sbt` :
```bash
# "io.getkyo" %% "kyo-core" % "<version>"
```

## Coût et pièges
Gratuit. Il faut un JDK 21 ou plus et des options de compilation strictes. IntelliJ suit mal les fonctions récentes de Scala 3 : un IDE basé sur Metals est conseillé.

## Ce que ce n'est pas
Ce n'est pas une surcouche légère : le modèle d'effets s'apprend. Le WebAssembly reste expérimental et aucun artefact n'est publié pour lui.

## Alternatives
- ZIO : écosystème d'effets établi, avec une table de migration fournie.
- Cats Effect : autre approche courante, aussi couverte par la migration.

## Pour toi
Ignorer, car un profil data travaille surtout en Python et ce n'est utile que sur une base Scala existante.

