---
schema: 1
depot: typelevel/fs2
source_readme_sha: c78395b8605f062a
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# typelevel/fs2

> Bibliothèque Scala de flux fonctionnels, effectuels et polymorphes, pour traiter des flux de données.

## Le problème
Traiter des flux de données avec effets et gestion sûre des ressources, de façon composable, en Scala.

## Ce que ça fait vraiment
`Stream` s'appuie sur `Pull`, `Chunk` et la gestion de portées de ressources. Les modules io (fichiers, sockets, TLS), scodec, reactive-streams et protocols se greffent sur ce noyau. Basée sur Cats et Cats-Effect, utilisable avec d'autres bibliothèques d'effets comme Monix. Cible Scala 2.12, 2.13, 3, Scala.js et Scala Native.

## Comment c'est branché
```mermaid
flowchart TD
  S["fs2/Stream.scala"] --> P["fs2/Pull.scala"]
  P --> C["fs2/Chunk.scala"]
  P --> O["internal/Scope.scala"]
  F["io/file/Files.scala"] --> S
  K["io/net/Socket.scala"] --> S
  K --> T["tls/TLSEngine.scala"]
  D["interop/scodec/StreamDecoder.scala"] --> S
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site fs2.io et au guide officiel.

## Coût et pièges
Gratuit. Scala et Cats-Effect indispensables : courbe d'apprentissage de la programmation fonctionnelle pure. Licence présente mais non identifiée par GitHub.

## Ce que ce n'est pas
Pas un moteur de calcul distribué comme Spark : c'est une bibliothèque de flux dans un seul processus.

## Alternatives
Monix est cité comme autre bibliothèque d'effets compatible, pas comme remplaçant.

## Pour toi
À ignorer : utile seulement si ta pile de données est en Scala avec Cats-Effect ; sinon hors sujet.

