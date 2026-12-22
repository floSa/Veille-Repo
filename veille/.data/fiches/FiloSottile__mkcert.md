---
schema: 1
depot: FiloSottile/mkcert
source_readme_sha: 29562e3e4a331254
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: adopter
---

# FiloSottile/mkcert

> **Crée des certificats TLS reconnus localement, pour les développeurs, sans configuration.**

## Le problème
Les certificats auto-signés déclenchent des erreurs de confiance dans les navigateurs et les clients.
Gérer sa propre autorité à la main demande des commandes obscures.

## Ce que ça fait vraiment
`mkcert -install` crée une autorité locale et l'ajoute aux magasins du système, de Firefox ou de Java.
Ensuite, il produit certificats et clés pour des noms, des jokers ou des adresses IP.
Il gère aussi les certificats client, ECDSA, PKCS#12, S/MIME et les CSR.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> C["cert.go"]
  M --> L["truststore_linux.go"]
  M --> D["truststore_darwin.go"]
  M --> W["truststore_windows.go"]
  M --> N["truststore_nss.go"]
  M --> J["truststore_java.go"]
```

## Essayer
```bash
brew install mkcert
mkcert -install
mkcert example.com "*.example.com" example.test localhost 127.0.0.1 ::1
```

## Coût et pièges
Le fichier `rootCA-key.pem` permet d'intercepter le trafic sécurisé de la machine : ne jamais le partager.
Node.js exige `NODE_EXTRA_CA_CERTS`, et les mobiles une installation manuelle de la CA.

## Ce que ce n'est pas
Réservé au développement, pas à la production ni aux postes d'utilisateurs finaux.
Il ne configure pas vos serveurs à votre place.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour exposer en HTTPS local une API de modèle ou une interface de démo ; le périmètre est stable malgré l'absence de push depuis 2024.

