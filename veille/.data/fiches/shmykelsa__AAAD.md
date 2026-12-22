---
schema: 1
depot: shmykelsa/AAAD
source_readme_sha: 659673dd0d5a5a28
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# shmykelsa/AAAD

> **Application Android qui installe des apps tierces dans Android Auto sans root.**

## Le problème
Depuis 2018, Google bloque les applications non officielles dans Android Auto.

## Ce que ça fait vraiment
L'utilisateur choisit une app, AAAD la télécharge depuis sa source officielle puis l'installe pour la rendre visible dans la voiture.
Une version PRO payante lève la limite d'un téléchargement par 30 jours.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> A["Flux AAAD"]
  A --> SEL["Choix de l'app"]
  SEL --> DL["Téléchargement et installation"]
  DL --> AA["Android Auto"]
  A --> PAY["AboutPaymentActivity.kt"]
  PAY --> ST["Stripe"]
  PAY --> FB["Firebase"]
```

## Essayer
Aucune commande documentée. Téléchargement uniquement sur GitHub.

## Coût et pièges
Gratuit limité puis achat PRO ; compatibilité Android 14 et plus incertaine.
Le README conseille de désactiver Play Protect, ce qui affaiblit la sécurité du téléphone.

## Ce que ce n'est pas
Pas un support des apps installées ni une garantie qu'elles fonctionnent. Regarder des vidéos au volant est dangereux.

## Alternatives
- AA AIO TWEAKER : option gratuite pour téléphone rooté.

## Pour toi
À ignorer, à cause du risque de sécurité et de l'absence totale de lien avec ton métier.

