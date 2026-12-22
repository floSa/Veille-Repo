---
schema: 1
depot: iijlab/dnsext
source_readme_sha: 7c2bd3d644b880bc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# iijlab/dnsext

> **Bibliothèques DNS en Haskell** avec résolveur récursif, serveur autoritaire et outils de requête.

## Le problème
Écrire ou étudier un serveur DNS demande de couvrir transports, DNSSEC et résolution.

## Ce que ça fait vraiment
Le serveur bowline s'appuie sur la résolution itérative et le serveur autoritaire.
Transports UDP, TCP, DoH et DoQ ; validation DNSSEC ; enregistrements SVCB.
Outil de requête `dug`.

## Comment c'est branché
```mermaid
flowchart TD
B["dnsext-bowline"] --> IT["dnsext-iterative"]
B --> AU["dnsext-auth"]
IT --> DO["dnsext-do53"]
IT --> SEC["dnsext-dnssec"]
DOX["dnsext-dox"] --> DO
DO --> TY["dnsext-types"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Chaîne Haskell à prévoir.
Le README ne contient qu'un lien vers le site du projet.

## Ce que ce n'est pas
Pas un produit documenté depuis le dépôt.
Aucune licence déclarée au catalogue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car l'infrastructure DNS en Haskell est loin de ton métier.

