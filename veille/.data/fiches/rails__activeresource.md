---
schema: 1
depot: rails/activeresource
source_readme_sha: 463b6608c7abb858
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# rails/activeresource

> **Bibliothèque Ruby** qui mappe des services REST sur des objets, à la manière d'Active Record.

## Le problème
Consommer une API REST impose d'écrire requêtes, sérialisation et gestion d'erreurs à la main.

## Ce que ça fait vraiment
Une classe héritant de `ActiveResource::Base` avec un `site` expose find, create, update et destroy en HTTP.
Elle gère JSON ou XML, validations, associations, authentification Basic, Bearer ou par en-tête.
Les réglages de connexion sont propres à chaque thread.

## Comment c'est branché
```mermaid
flowchart TD
  entry["active_resource.rb"] --> base["base.rb"]
  base --> conn["connection.rb"]
  conn --> json["json_format.rb"]
  conn --> xml["xml_format.rb"]
  base --> val["validations.rb"]
  base --> coll["collection.rb"]
  mock["http_mock.rb"] --> conn
```

## Essayer
```bash
gem install activeresource
```

## Coût et pièges
Gratuit ; besoin de Ruby. Le serveur doit suivre les conventions REST de Rails.
`lazy_collections` est un réglage transitoire appelé à disparaître.

## Ce que ce n'est pas
Ce n'est pas un ORM de base de données.
Ce n'est pas un client HTTP générique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf à maintenir une application Ruby ; en Python le besoin se traite avec d'autres outils.

