---
schema: 1
depot: pdobsan/oama
source_readme_sha: 310187408b1af946
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# pdobsan/oama

> **Gestionnaire de jetons OAuth2** pour clients mail en ligne de commande sous Unix.

## Le problème
msmtp, isync ou mutt savent utiliser un jeton OAuth2, mais pas l'obtenir ni le renouveler.

## Ce que ça fait vraiment
Autorise les comptes avec PKCE ou le flux par code d'appareil, puis renouvelle les jetons automatiquement.
Stocke les identifiants chiffrés par GnuPG ou dans un trousseau compatible Secret Service.
Google et Microsoft sont préconfigurés ; d'autres services se déclarent en YAML.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/Main.hs"] --> B["OAMa/CommandLine.hs"]
  B --> C["OAMa/Authorization.hs"]
  C --> D["OAMa/PKCE.hs"]
  C --> E["Crypto/Manager.hs"]
  F["OAMa/Environment.hs"] --> C
  E --> G["msmtp et fdm"]
```

## Essayer
```bash
git clone https://github.com/pdobsan/oama
cd oama
cabal update
just build
just install
oama authorize microsoft --device
```

## Coût et pièges
Il faut un `client_id` (parfois un secret) obtenu chez le fournisseur.
La compilation demande Haskell, ghc 9.12.1 ou plus ; des binaires précompilés existent.

## Ce que ce n'est pas
Ce n'est pas un client mail ni un proxy.
Il ne fonctionne pas sous Windows d'après les plateformes listées.

## Alternatives
- mutt_oauth2.py : script lié à mutt.
- email-oauth2-proxy : approche par proxy.
- pizauth : autre gestionnaire de jetons.

## Pour toi
À ignorer sauf si tu relèves ton courrier en terminal, car le besoin est très ciblé.

