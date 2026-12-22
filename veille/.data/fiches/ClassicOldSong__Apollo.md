---
schema: 1
depot: ClassicOldSong/Apollo
source_readme_sha: 74e3f3e6490c8302
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ClassicOldSong/Apollo

> **Serveur de streaming de bureau** auto-hébergé, fork de Sunshine, pour les clients Artemis et Moonlight.

## Le problème
Jouer ou travailler à distance sur son PC bute sur la résolution de l'écran hôte, qui ne correspond pas à celle du client.
Il faut alors des bidouilles ou un faux écran.

## Ce que ça fait vraiment
Il diffuse le bureau avec encodage matériel AMD, Intel ou Nvidia, ou logiciel à défaut.
Sous Windows, il crée un écran virtuel à la résolution du client, avec une identité fixe par appareil.
Une interface web gère la configuration, l'appairage et les permissions par client.
Il synchronise le presse-papiers et exécute des commandes à la connexion.

## Comment c'est branché
```mermaid
flowchart TD
  client["Artemis/Moonlight Client"] --> http["HTTP/REST API Layer"]
  web["Frontend Web UI"] --> http
  http --> conf["Configuration & Permission Manager"]
  http --> vd["Virtual Display Manager"]
  http --> cap["Capture & Buffer"]
  cap --> enc["Encoder/Decoder Module"]
  vd --> enc
  enc --> net["Network Transport"]
```

## Essayer
```bash
winget install ClassicOldSong.Apollo
choco upgrade apollo -y
```

## Coût et pièges
GPU avec encodage matériel conseillé, réseau 5 GHz ou câblé. Seul le premier client appairé reçoit tous les droits.
L'écran virtuel n'existe que sous Windows ; il faut retirer les autres solutions d'écran virtuel. HDR déconseillé par l'auteur.

## Ce que ce n'est pas
Ce n'est pas le Sunshine d'origine : l'auteur annonce que la compatibilité avec Sunshine et Moonlight finira par se perdre.
La documentation d'usage renvoie encore à celle de LizardByte.

## Alternatives
- LizardByte/Sunshine : le projet d'origine, si la compatibilité avec Moonlight standard compte plus que les ajouts.

## Pour toi
À ignorer : outil de streaming de jeu, utile à titre personnel pour piloter une machine à GPU, mais sans apport au travail data ou MLOps.

