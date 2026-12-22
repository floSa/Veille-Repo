---
schema: 1
depot: codedge-llc/pigeon
source_readme_sha: 8bd82b9d302860bd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# codedge-llc/pigeon

> **Bibliothèque Elixir** d'envoi de notifications push vers Apple, Google et Amazon.

## Le problème
Chaque fournisseur de push a son protocole et ses identifiants.
Gérer connexions et files à la main est fastidieux.

## Ce que ça fait vraiment
Elle envoie des notifications vers APNS, FCM v1 et ADM.
Un dispatcher répartit les envois entre workers utilisant un adaptateur par service.
On peut créer des dispatchers à l'exécution ou écrire son propre adaptateur.

## Comment c'est branché
```mermaid
flowchart TD
  P["lib/pigeon.ex"] --> DIS["dispatcher.ex"]
  DIS --> WK["dispatcher_worker.ex"]
  WK --> ADP["adapter.ex"]
  ADP --> APNS["apns.ex"]
  ADP --> FCM["fcm.ex"]
  APNS --> CON["http/connection.ex"]
  FCM --> CON
```

## Essayer
```bash
mix test
mix coveralls.html
```
La dépendance à ajouter dans `mix.exs` est `{:pigeon, "~> 2.1"}`.

## Coût et pièges
Gratuit, MIT, Elixir 1.16 ou plus. Il faut les identifiants de chaque service.
Les tests exigent des variables d'environnement.

## Ce que ce n'est pas
Ce n'est pas un service de push hébergé.
Ce n'est pas un SDK côté appareil.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : notifications mobiles en Elixir, hors de la pile data habituelle.

