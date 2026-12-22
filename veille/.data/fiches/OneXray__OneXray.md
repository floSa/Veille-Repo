---
schema: 1
depot: OneXray/OneXray
source_readme_sha: 0ced0ac5def20d36
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# OneXray/OneXray

> **Client Xray multiplateforme pour se connecter à ses propres serveurs proxy.**

## Le problème
Configurer Xray sur téléphone et ordinateur à partir de fichiers JSON est fastidieux.

## Ce que ça fait vraiment
Importe liens de partage, JSON Xray et abonnements, et groupe les serveurs.
Propose un routage intelligent, personnalisé ou brut.
Annonce aucun compte, publicité ni pistage.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> service["lib/service"]
  service --> core["lib/core"]
  service --> pigeon["pigeon/message.dart"]
  pigeon --> swift["PacketTunnelProvider.swift"]
  pigeon --> andr["android/app"]
```

## Essayer
Aucune commande documentée : installer depuis le magasin officiel, ajouter un serveur puis démarrer le VPN.

## Coût et pièges
Client gratuit, mais serveur ou abonnement à fournir soi-même. Retire les identifiants des configurations avant de les partager.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun accès ni serveur n'est fourni. La licence comporte une exception pour les fournisseurs VPN.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un client réseau personnel sans apport pour la data ou l'IA.

