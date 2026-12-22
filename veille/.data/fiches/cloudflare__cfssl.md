---
schema: 1
depot: cloudflare/cfssl
source_readme_sha: 52a8df17ae371f0e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# cloudflare/cfssl

> **Boîte à outils PKI** pour créer, signer et assembler des certificats TLS.

## Le problème
Gérer une autorité de certification interne avec openssl à la main est source d'erreurs.

## Ce que ça fait vraiment
Génère clés et CSR, signe des certificats et construit des chaînes.
S'utilise en ligne de commande ou comme serveur HTTP (port 8888 par défaut).
multirootca gère plusieurs clés ; cfssljson écrit les fichiers ; OCSP pour la révocation.

## Comment c'est branché
```mermaid
flowchart TD
  CF["cmd/cfssl"] --> CLI["cli/cli.go"]
  CLI --> SRV["cli/serve"]
  SRV --> API["api"]
  API --> SIG["signer/local"]
  SIG --> CFG["config/config.go"]
  SIG --> DB["certdb"]
```

## Essayer
```bash
go install github.com/cloudflare/cfssl/cmd/...@latest
cfssl genkey -initca csr.json | cfssljson -bare ca
```

## Coût et pièges
Besoin réel : Go 1.20 ou plus pour compiler, ou des binaires précompilés.
La clé de l'autorité reste à protéger par tes soins.

## Ce que ce n'est pas
Pas un service de certificats publics. Le Go des dépôts RHEL ne convient pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : utile le jour où tu dois mettre en TLS mutuel des services internes d'une plateforme ML.

