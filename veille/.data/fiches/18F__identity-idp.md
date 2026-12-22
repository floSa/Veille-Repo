---
schema: 1
depot: 18F/identity-idp
source_readme_sha: f279984f21eeba83
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# 18F/identity-idp

> Fournisseur d'identité de Login.gov, pour l'accès unique aux services administratifs américains participants.

## Le problème
Chaque agence gérerait ses propres comptes. Le public aurait autant de mots de passe et de niveaux de sécurité différents.

## Ce que ça fait vraiment
Application Rails : les contrôleurs appellent des services métier et rendent des vues faites de composants et de JavaScript.
Persiste en base, envoie des codes par SMS ou voix via `lib/telephony`.
Traductions dans `config/locales`, tests RSpec et images Docker.

## Comment c'est branché
```mermaid
flowchart TD
  CT["app/controllers"] --> SV["app/services"]
  CT --> VW["app/views"]
  VW --> CP["app/components"]
  VW --> JS["app/javascript"]
  SV --> DB["db/primary_migrate"]
  SV --> LB["lib/telephony"]
  SP["spec - RSpec"] --> CT
```

## Essayer
```bash
make README.md
```
Cette commande régénère seulement le README ; l'installation locale renvoie à la documentation « Local Development ».

## Coût et pièges
Ruby on Rails, base de données et services de téléphonie à fournir. La licence n'est pas identifiée par GitHub : à lire avant réutilisation.

## Ce que ce n'est pas
Ce n'est pas un IdP générique prêt à déployer : il est taillé pour Login.gov. Le README ne documente ni protocoles ni configuration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : intéressant à lire comme exemple d'identité à grande échelle, mais hors de ton périmètre data et IA.

