---
schema: 1
depot: MercuryTechnologies/mercury-cli
source_readme_sha: e6c4787f45102eab
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# MercuryTechnologies/mercury-cli

> **CLI officielle pour gérer comptes, cartes et paiements Mercury depuis le terminal.**

## Le problème
Automatiser des opérations bancaires Mercury oblige sinon à appeler l'API à la main ou à passer par le site.

## Ce que ça fait vraiment
Commandes par ressource : comptes, paiements, transactions, cartes, factures, relevés, webhooks.
Connexion OAuth ou jeton API ; sorties JSON, YAML ou exploratoire avec filtre GJSON.

## Comment c'est branché
```mermaid
flowchart TD
  A["main.go"] --> B["cmd.go"]
  B --> C["account.go"]
  B --> D["payment.go"]
  B --> G["internal/auth/oauth.go"]
  C --> H["internal/requestflag"]
  D --> H
  B --> J["updatecheck.go"]
```

## Essayer
```bash
curl -sSf https://cli.mercury.com/install.sh | sh
nix run github:MercuryTechnologies/mercury-cli -- accounts list
mercury login
mercury accounts list
```

## Coût et pièges
Gratuit (Apache-2.0), mais exige un compte Mercury ; les paiements sont réels, utiliser `--idempotency-key`.
`--debug` journalise les requêtes HTTP ; vérification de mise à jour désactivable par `MERCURY_NO_UPDATE_CHECK=1`.

## Ce que ce n'est pas
Mercury n'est pas une banque assurée FDIC : les services viennent de partenaires.
Sans compte Mercury, l'outil ne sert à rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf si ton entreprise utilise Mercury ; donner à un agent l'accès à des paiements demanderait des garde-fous stricts.

