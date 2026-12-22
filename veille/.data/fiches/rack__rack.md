---
schema: 1
depot: rack/rack
source_readme_sha: 961026e6d859d147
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

# rack/rack

> **Interface minimale** entre serveurs web et applications Ruby, socle des cadres web Ruby.

## Le problème
Sans convention commune, chaque cadre web Ruby devrait s'adapter à chaque serveur.

## Ce que ça fait vraiment
Ramène une requête HTTP à un appel unique avec une réponse statut, en-têtes et corps.
Livre des middlewares : journalisation, compression, fichiers statiques, ETag, vérification de conformité.
Fournit `Rack::Request`, `Rack::Response` et des limites sur les paramètres et fichiers envoyés.

## Comment c'est branché
```mermaid
flowchart TD
  RACK["lib/rack.rb"] --> B["builder.rb"]
  B --> STAT["static.rb"]
  B --> DEF["deflater.rb"]
  B --> REQ["request.rb"]
  REQ --> QP["query_parser.rb"]
  SPEC["SPEC.rdoc"] --> LINT["lint.rb"]
```

## Essayer
```bash
gem install rack
gem install rackup
rackup
curl http://localhost:9292
```

## Coût et pièges
Il faut Ruby. Créer d'abord un `config.ru`. Les versions 3.0 et antérieures ne sont plus ou peu maintenues, et `base64` doit être ajouté en dépendance à partir de Ruby 3.4.

## Ce que ce n'est pas
Ce n'est pas un cadre web complet ni un serveur. Les sessions et `rackup` sont des gems séparées.

## Alternatives
Aucune alternative nommée dans le README, seulement des gems complémentaires.

## Pour toi
À ignorer pour un profil data ou IA, qui travaille en Python ; l'idée équivalente y existe sans passer par Ruby.

