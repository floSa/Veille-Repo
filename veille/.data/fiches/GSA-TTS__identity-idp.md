---
schema: 1
depot: GSA-TTS/identity-idp
source_readme_sha: f279984f21eeba83
ecrite_le: 2026-12-19
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# GSA-TTS/identity-idp

> Code du fournisseur d'identité Login.gov, compte unique pour accéder aux services du gouvernement américain.

## Le problème
Chaque agence fédérale gérait ses comptes ; Login.gov offre un compte et un mot de passe uniques.

## Ce que ça fait vraiment
Dépôt de l'IdP de secure.login.gov. Le README n'en dit presque rien : liens vers l'installation locale, les tests A/B, l'architecture back et front, la sécurité. Le détail du fonctionnement n'est pas documenté ici.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    U["Utilisateur"] --> I["Login.gov IdP"]
    I --> A["Agences partenaires"]
```

## Essayer
Aucune commande documentée dans le README. Il renvoie à la documentation « Local Development » et indique `make README.md` pour le régénérer.

## Coût et pièges
Déploiement réel complexe : le README ne l'explique pas. La licence est présente mais non identifiée.

## Ce que ce n'est pas
Pas une bibliothèque d'authentification réutilisable : c'est le code d'un service d'État précis.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : code d'un service gouvernemental, à lire seulement pour étudier une architecture d'identité à grande échelle.

