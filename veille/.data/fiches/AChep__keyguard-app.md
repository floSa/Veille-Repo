---
schema: 1
depot: AChep/keyguard-app
source_readme_sha: 98c3d48297c0e265
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# AChep/keyguard-app

> **Client non officiel pour coffres Bitwarden et KeePass**, sur Android et ordinateur.

## Le problème
Le client officiel ne couvre pas tous les besoins de recherche, d'audit ou de multi-comptes.

## Ce que ça fait vraiment
Remplissage automatique, clés d'accès, travail hors ligne, détection de mots de passe fuités ou réutilisés.
Agents SSH et GPG, variables d'environnement sur ordinateur, CLI et serveur MCP intégrés.

## Comment c'est branché
```mermaid
flowchart TD
  AA["androidApp"] --> CO["common/src"]
  DA["desktopApp"] --> CO
  CO --> UT["util/ crypto, kdbx"]
  CO --> FE["feature/"]
  UT --> TR["thirdParty/rust"]
  DA --> CA["commonAgent"]
```

## Essayer
```bash
brew install --cask keyguard
yay -S keyguard-bin
winget install --id ArtemChepurnyi.Keyguard
```

## Coût et pièges
Certaines fonctions, dont l'ajout et la modification, exigent une licence premium, unique ou par abonnement. Licence du code à vérifier.

## Ce que ce n'est pas
Pas un produit de Bitwarden Inc. ; pas d'extension navigateur ni d'application iOS publiées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Intéressant pour les agents SSH et les secrets de développement, mais confier un coffre à un client tiers se décide après examen.

