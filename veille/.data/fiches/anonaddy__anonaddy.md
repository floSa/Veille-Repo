---
schema: 1
depot: anonaddy/anonaddy
source_readme_sha: da689c943f2f4af3
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# anonaddy/anonaddy

> **Redirection d'e-mails par alias**, hébergée ou auto-hébergée, pour protéger son adresse réelle.

## Le problème
Donner la même adresse partout expose au spam, aux fuites et au recoupement de comptes.

## Ce que ça fait vraiment
Crée des alias redirigés vers tes destinataires, permet de répondre sans révéler l'adresse, chiffre en option avec GPG. Application Laravel branchée sur Postfix, avec interface et API.

## Comment c'est branché
```mermaid
flowchart TD
  PF["postfix/AccessPolicy.php"] --> M["app/Models"]
  R["routes"] --> H["app/Http"]
  H --> M
  M --> N["app/Notifications"]
  CO["app/Console"] --> M
  M --> DB["database/migrations"]
```

## Essayer
Aucune commande documentée dans l'extrait ; le README renvoie à une section d'auto-hébergement.

## Coût et pièges
L'auto-hébergement demande serveur, DNS (MX, SPF, DKIM, DMARC) et PHP. L'offre hébergée est limitée en bande passante et en alias en gratuit.

## Ce que ce n'est pas
Pas une boîte mail : les messages sont relayés et stockés seulement en cas d'échec, si l'option est activée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : pratique pour compartimenter les inscriptions aux services IA, mais l'auto-hébergement d'un serveur mail est lourd.

