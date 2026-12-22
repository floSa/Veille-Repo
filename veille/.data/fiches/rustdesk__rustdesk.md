---
schema: 1
depot: rustdesk/rustdesk
source_readme_sha: 70b057d59dbd52c1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# rustdesk/rustdesk

> **Bureau à distance** écrit en Rust, avec serveur auto-hébergeable, pour garder la main sur ses données.

## Le problème
Les solutions de prise de contrôle à distance font transiter les sessions par le serveur d'un éditeur qu'on ne maîtrise pas.

## Ce que ça fait vraiment
Il établit une session entre pairs via un serveur de rendez-vous ou de relais, public ou le sien.
La session transporte affichage, audio, clavier et souris, presse-papiers, fichiers, terminal et redirection de ports.
L'interface est en Flutter (Sciter obsolète) sur bureau et mobile.

## Comment c'est branché
```mermaid
flowchart TD
  user(("User")) --> ui["Flutter UI"]
  ui --> core["core_main.rs"]
  core --> client["client.rs"]
  client --> relay{{"Rendezvous Relay"}}
  client --> conn["connection.rs"]
  server["server.rs"] --> conn
  server --> display["display_service.rs"]
```

## Essayer
```bash
git clone https://github.com/rustdesk/rustdesk
cd rustdesk
git submodule update --init --recursive
docker build -t "rustdesk-builder" .
```
Des binaires prêts à l'emploi sont aussi proposés.

## Coût et pièges
Gratuit. Compiler demande Rust, vcpkg et des bibliothèques C++, ou Docker. AGPL-3.0 : une version modifiée offerte en service doit être publiée.

## Ce que ce n'est pas
Le serveur n'est pas dans ce dépôt. Les procédures de compilation du README visent l'interface Sciter obsolète, pas la version Flutter.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Une option pour accéder à une machine de calcul avec interface graphique sans dépendre d'un tiers ; si SSH suffit, inutile.

