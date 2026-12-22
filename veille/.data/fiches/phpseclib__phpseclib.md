---
schema: 1
depot: phpseclib/phpseclib
source_readme_sha: 037754461718195c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# phpseclib/phpseclib

> **Cryptographie, SSH, SFTP et X.509** en PHP pur, pour développeurs PHP.

## Le problème
Parler SSH ou manipuler des certificats en PHP dépend souvent d'extensions absentes du serveur.

## Ce que ça fait vraiment
Implémente SSH-2, SFTP, X.509, grands entiers, courbes elliptiques, RSA, DSA et chiffrements symétriques. Plusieurs branches en support long terme ; la 4.0 exige PHP 8.1.

## Comment c'est branché
```mermaid
flowchart TD
  net["Net/ SSH2 SFTP"] --> crypt["Crypt/"]
  crypt --> math["Math/ BigInteger"]
  file["File/ ASN1 X509"] --> crypt
  crypt --> exc["Exception/"]
  unit["tests/Unit"] --> crypt
  func["tests/Functional"] --> net
```

## Essayer
```bash
composer require phpseclib/phpseclib:~3.0
```

## Coût et pièges
Gratuit, licence MIT ; PHP requis. La branche master est instable, à ne pas utiliser en production.

## Ce que ce n'est pas
Pas un client en ligne de commande ni un serveur SSH. L'API change d'une branche majeure à l'autre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement en PHP, hors de ta pile data.

