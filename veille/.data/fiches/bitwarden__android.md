---
schema: 1
depot: bitwarden/android
source_readme_sha: 106538975d3d4058
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# bitwarden/android

> **Code source** de l'application Android du gestionnaire de mots de passe Bitwarden.

## Le problème
Retenir des mots de passe uniques sur mobile est impraticable sans coffre ni remplissage automatique.

## Ce que ça fait vraiment
Authentification, remplissage automatique Android, y compris par accessibilité, et intégration navigateur.
Gère la facturation premium.
Le README documente surtout la mise en place de développement et les dépendances.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Utilisateur")) --> MA["MainActivity.kt"]
  AS["BitwardenAutofillService"] --> AP["AutofillProcessor"]
  AP --> PA["AutofillParser"]
  AP --> FB["FillResponseBuilder"]
  AC["AccessibilityService"] --> ACP["AccessibilityProcessor"]
  RQ["AuthRequestManager"] --> API["NewAuthRequestService"]
```

## Essayer
```bash
git clone https://github.com/bitwarden/android
```

## Coût et pièges
Compiler exige Android Studio, JDK 21 et un jeton GitHub read:packages. Android 10 minimum.
Les variantes hors F-Droid embarquent Firebase, dont Crashlytics.

## Ce que ce n'est pas
Pas le serveur Bitwarden ni les clients de bureau ou iOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer comme dépôt : tu peux utiliser l'application, le code Android n'apporte rien à un profil data.

