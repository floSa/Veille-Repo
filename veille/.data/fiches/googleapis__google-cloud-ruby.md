---
schema: 1
depot: googleapis/google-cloud-ruby
source_readme_sha: f18d81fa1468ab5d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# googleapis/google-cloud-ruby

> **Clients Ruby officiels** des API Google Cloud, pour les applications écrites en Ruby.

## Le problème
Appeler à la main les API Google Cloud impose authentification, sérialisation et gestion des versions.

## Ce que ça fait vraiment
Le dépôt regroupe des gems, une par service, pour la plupart générées par le GAPIC Generator et listées dans `librarian.yaml`.
Quelques-unes sont écrites à la main. Une bibliothèque principale tire les versions spécifiques en dépendance.
L'authentification passe par les identifiants ambiants, `GOOGLE_APPLICATION_CREDENTIALS` ou le code.

## Comment c'est branché
```mermaid
flowchart TD
  lib["librarian.yaml"] --> gen["lib/ client GAPIC"]
  gen --> snip["snippets/"]
  gen --> test["test/"]
  meta[".repo-metadata.json"] --> rel["release-please-config.json"]
  man["google-cloud-firestore lib/"] --> acc["acceptance/"]
```

## Essayer
Aucune commande shell documentée : on ajoute au Gemfile par exemple `gem "google-cloud-translate", "~> 3.2"`.

## Coût et pièges
Projet Google Cloud, API à activer et facturation à fournir ; chaque appel est à ta charge. Besoin de Ruby.
Les gems de version inférieure à 1.0 peuvent casser la compatibilité.

## Ce que ce n'est pas
Ce n'est pas un canal de support officiel.
Ce ne sont pas les anciens clients `google-apis-`, développés ailleurs.

## Alternatives
- google-api-ruby-client (gems `google-apis-`) : pour les services non couverts ici.

## Pour toi
À ignorer pour un profil data, où les clients Python de Google Cloud couvrent le même besoin, sauf code Ruby existant.

