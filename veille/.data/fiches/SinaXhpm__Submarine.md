---
schema: 1
depot: SinaXhpm/Submarine
source_readme_sha: 875409a8fb4f0fb3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# SinaXhpm/Submarine

> **Client SSH et SFTP** multiplateforme réunissant terminal, fichiers, tunnels et Docker par serveur.

## Le problème
Jongler entre PuTTY, WinSCP et un gestionnaire de tunnels fragmente le travail sur serveurs distants.

## Ce que ça fait vraiment
Onglets par serveur : terminal, navigateur SFTP, redirections de ports, miroir de dossier, gestion Docker, infos système.
Profils chiffrés (Argon2id, AES-256-GCM) avec synchronisation facultative.

## Comment c'est branché
```mermaid
flowchart TD
  APPT["App.tsx"] --> COMP["components"]
  COMP --> UTIL["util"]
  UTIL --> SSH["ssh_manager.rs"]
  SSH --> SFTP["shell_sftp.rs"]
  SSH --> TUN["tunnel.rs et mirror.rs"]
  VAULT["vault_backup.rs"] --> SSH
```

## Essayer
```bash
git clone https://github.com/sinaxhpm/submarine
cd submarine
npm install
npm run tauri dev
```

## Coût et pièges
Gratuit ; binaires non signés. Node 20+ et Rust 1.90+ pour compiler. La synchronisation passe par le serveur de l'auteur.

## Ce que ce n'est pas
Pas un outil audité : le README décrit le chiffrement sans revue externe. Code écrit avec Claude selon l'auteur.
Pas de miroir de dossier sur Android.

## Alternatives
- Aucun dépôt concurrent nommé avec un lien ; le README se compare à PuTTY, WinSCP et MobaXterm.

## Pour toi
À surveiller : pratique pour piloter des machines GPU distantes et leurs conteneurs, mais tu y confies des clés à un projet jeune.

