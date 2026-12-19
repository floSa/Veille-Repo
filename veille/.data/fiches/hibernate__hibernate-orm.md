---
schema: 1
depot: hibernate/hibernate-orm
source_readme_sha: 99ddb1c1800a7378
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# hibernate/hibernate-orm

> Mapping objet-relationnel pour Java, implémentation de Jakarta Persistence, pour développeurs JVM.

## Le problème
Écrire à la main le SQL et la synchronisation entre objets Java et tables relationnelles est répétitif et fragile.

## Ce que ça fait vraiment
Expose les données relationnelles sous forme d'objets typés, synchronise les changements en mémoire avec la base, respecte les transactions ACID et gère données temporelles, audit, multi-tenance. Le code montre un moteur de requêtes, des dialectes par base, un cache de requêtes et des fournisseurs de connexions (Agroal, C3P0).

## Comment c'est branché
```mermaid
flowchart TD
  APP["Java application"] --> QA["QueryEngine.java"]
  QA --> QE["Query engine"]
  QE --> DT["Dialect translators"]
  DT --> DB["Relational database"]
  SF["Session factory builder"] --> EV["EventEngine.java"]
  CP["Agroal et C3P0 providers"] --> DB
```

## Essayer
```bash
./gradlew test
./db.sh postgresql
./gradlew test -Pdb=postgresql
```

## Coût et pièges
Gratuit. Pour compiler : JDK 25 minimum (bytecode Java 17), Gradle via wrapper ; les tests contre d'autres bases passent par podman ou docker.

## Ce que ce n'est pas
Pas un outil d'analyse de données : c'est de la couche de persistance applicative en Java. Les commandes du README servent à compiler le projet, pas à l'utiliser.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : ORM Java, hors de ta pile Python ; l'équivalent utile côté data serait un ORM Python.

