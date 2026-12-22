---
schema: 1
depot: localsend/localsend
source_readme_sha: eb42bdce9fab2d64
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# localsend/localsend

> **Partage de fichiers** et de messages entre appareils proches sur le réseau local, sans Internet.

## Le problème
Passer un fichier d'un téléphone à un ordinateur oblige souvent à passer par un cloud, un câble ou sa propre messagerie.

## Ce que ça fait vraiment
Les appareils se découvrent sur le réseau local puis échangent via une API REST en HTTPS, avec un certificat généré sur chaque appareil.
Applications pour Windows, macOS, Linux, Android et iOS, plus un client en ligne de commande pour envoyer fichiers, dossiers ou texte.
Aucun serveur tiers.

## Comment c'est branché
```mermaid
flowchart TD
  cli["cli/main.rs"] --> app["app/mod.rs"]
  app --> discovery["discovery/mod.rs"]
  discovery --> multicast["multicast/mod.rs"]
  app --> send["sending.rs"]
  send --> client["http/client"]
  client --> server["http/server"]
  server --> cert["cert.rs"]
```

## Essayer
```bash
localsend-cli send report.pdf photo.jpg ./project-backup
localsend-cli send --to 192.168.27.26 report.pdf
echo "Hello" | localsend-cli send --to "Cute Tomato" --text -
```

## Coût et pièges
Gratuit. Ouvrir le port 53317 (TCP et UDP) en entrée et désactiver l'isolation des points d'accès. Pas de mise à jour automatique : préférer un gestionnaire de paquets.

## Ce que ce n'est pas
Ce n'est pas une synchronisation de dossiers ni un partage à distance : les deux appareils doivent être sur le même réseau. Les dossiers vides ne sont pas envoyés.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À installer : la commande d'envoi s'intègre dans un script pour sortir un résultat ou un modèle d'une machine locale sans passer par le cloud.

