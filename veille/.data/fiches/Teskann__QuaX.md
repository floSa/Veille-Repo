---
schema: 1
depot: Teskann/QuaX
source_readme_sha: 5bb8e8784e0d1963
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Teskann/QuaX

> Client Android libre et sans traceurs pour consulter X, forké de Fritter.

## Le problème
L'application officielle piste l'utilisateur et impose son fil.

## Ce que ça fait vraiment
Suit des comptes, regroupe les abonnements en fils, cherche et lit les articles.
Enregistre les posts hors ligne et télécharge les médias.
Abonnements et réglages restent en local.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> HM["home_screen.dart"]
  HM --> TW["tweet.dart"]
  TW --> CL["client/client.dart"]
  CL --> AC["client/accounts.dart"]
  HM --> SB["subscriptions.dart"]
  SB --> DB["database/repository.dart"]
```

## Essayer
```bash
fvm install
fvm use
fvm flutter pub get
fvm flutter build apk --debug
```

## Coût et pièges
Un compte X est obligatoire. Compiler demande Python et FVM.

## Ce que ce n'est pas
Ce n'est pas un client officiel : un changement chez X peut le casser.

## Alternatives
- Squawker : une autre voie du même héritage.
- Fritter : le projet d'origine.
- Quacker : autre base du fork.

## Pour toi
À ignorer : client social mobile, sans usage pour tes travaux.

