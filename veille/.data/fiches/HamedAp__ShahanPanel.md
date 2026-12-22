---
schema: 1
depot: HamedAp/ShahanPanel
source_readme_sha: fc2ef3dcf01dfcce
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# HamedAp/ShahanPanel

> **Panneau web** pour gérer des comptes SSH et leur trafic sur un serveur Ubuntu.

## Le problème
Créer, limiter et expirer des comptes SSH ou de tunnel à la main est laborieux.
Le suivi de la consommation par utilisateur manque.

## Ce que ça fait vraiment
Il ajoute, renouvelle et supprime des utilisateurs avec quota de trafic, durée et nombre d'appareils.
Il affiche l'état du serveur, sauvegarde la base, envoie des messages Telegram et expose une API à jetons.
Il configure aussi des protocoles comme TUIC ou OpenVPN, certains réservés à la version Pro.

## Comment c'est branché
```mermaid
flowchart TD
  INS["install.sh"] --> UI["user/index.php"]
  LOG["user/login.php"] --> UI
  UI --> ADD["New-Server/adduser"]
  UI --> DEL["New-Server/delete"]
  UI --> ONL["New-Server/online.php"]
  ONL --> SYNC["New-Server/syncdb.php"]
  INS --> XR["xray-install.sh"]
```

## Essayer
```bash
bash <(curl -Ls https://raw.githubusercontent.com/HamedAp/Ssh-User-management/master/install.sh --ipv4)
```

## Coût et pièges
Version gratuite limitée, version Pro payante. Le script distant s'exécute directement sur le serveur : le lire avant, et l'interface affiche les mots de passe des utilisateurs.

## Ce que ce n'est pas
Pas un outil d'administration système général. Il vise surtout la revente d'accès de tunnel.
Le tableau des protocoles montre des fonctions incomplètes.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car il sert à gérer des accès de tunnel et installe tout par un script distant, sans intérêt pour un travail MLOps.

