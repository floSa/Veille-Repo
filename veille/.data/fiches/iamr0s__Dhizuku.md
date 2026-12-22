---
schema: 1
depot: iamr0s/Dhizuku
source_readme_sha: e9fabffd19fd31ee
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# iamr0s/Dhizuku

> Application Android qui partage les droits Device Owner avec d'autres applications.

## Le problème
Android n'autorise qu'un seul Device Owner, donc les autres applications ne peuvent pas obtenir ces droits.

## Ce que ça fait vraiment
Détient le rôle Device Owner et le met à disposition d'applications tierces via une API.
Le module `app` s'appuie sur `hidden-api` pour appeler des API système masquées.
Activation possible via Shizuku sur Android 12 et plus, à titre expérimental.

## Comment c'est branché
```mermaid
flowchart TD
  B1["settings.gradle.kts"] --> A1["app"]
  B1 --> A2["hidden-api"]
  B3["version.properties"] --> A3["buildSrc"]
  B2["libs.versions.toml"] --> A1
  A1 --> A2
  A1 --> C3["app/schemas"]
```

## Essayer
Aucune commande documentée : l'activation est décrite dans les discussions GitHub.

## Coût et pièges
Gratuit, GPL-3.0. Il faut idéalement un appareil sans aucun compte configuré.

## Ce que ce n'est pas
Pas un root.
Pas une activation en un clic, et le support est limité si des comptes existent.

## Alternatives
- Shizuku : cité comme moyen d'activation, en complément.

## Pour toi
À ignorer : administration de téléphone Android, hors de ton métier.

