---
schema: 1
depot: ProtonVPN/android-app
source_readme_sha: 09491985cd2ff080
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# ProtonVPN/android-app

> **Code de l'application Android ProtonVPN**, pour utilisateurs du service et auditeurs du code.

## Le problème
Faire confiance à un client VPN suppose de pouvoir examiner son code.

## Ce que ça fait vraiment
Contient l'application, ses schémas de base de données et des modules de test, de qualité et de build.
Se compile avec Gradle ou Android Studio.
Publie l'empreinte SHA256 du certificat de signature.

## Comment c'est branché
```mermaid
flowchart TD
  BL["build-logic"] --> APP["app/src"]
  APP --> SCH["app/schemas"]
  APP --> OBS["observability/domain"]
  REL["release_tests/src"] --> APP
  UIA["ui_automator_test_util"] --> REL
```

## Essayer
```bash
./gradlew assembleProductionVanillaOpenSourceDebug
```

## Coût et pièges
SDK, NDK, cmake et swig requis ; la version release demande ses propres clés de signature.
L'usage passe par le service ProtonVPN, avec un compte.

## Ce que ce n'est pas
Pas le serveur VPN ni un client VPN générique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : client mobile d'un service VPN, sans lien avec la data ou l'IA.

