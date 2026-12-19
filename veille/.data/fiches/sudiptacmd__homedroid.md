---
schema: 1
depot: sudiptacmd/homedroid
source_readme_sha: 50f2a521b5fb44e9
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# sudiptacmd/homedroid

> Transforme un vieux téléphone Android en serveur domestique : Jellyfin, NAS, Immich, IA locale, sans root.

## Le problème
Un vieux téléphone dort dans un tiroir pendant qu'on paie un PC allumé en continu pour héberger fichiers, médias ou sauvegardes photos.

## Ce que ça fait vraiment
Un APK qui lance dans un Alpine Linux (PRoot) des services : tableau de bord web (port 8800), SSH/SFTP, Caddy, Jellyfin, Immich, qBittorrent, Home Assistant, llama.cpp avec API compatible OpenAI, AdGuard, Syncthing, Vaultwarden, n8n, Minecraft et des dizaines d'autres modules. Accès distant par Tailscale ou Cloudflare Tunnel. Les fonctions root sont optionnelles. Un compagnon de bureau en Rust sert de webcam sans fil et de pavé de boutons.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[APK Homedroid] --> B[Alpine PRoot]
  B --> C[Tableau de bord 8800]
  B --> D[Modules Jellyfin Immich etc.]
  A --> E[Tailscale ou Cloudflare Tunnel]
  A --> F[Homedroid Desktop Rust]
  C --> G[MCP désactivé par défaut]
```

## Essayer
```bash
adb install homedroid-1.3.0-arm64-v8a.apk
ssh -p 8022 <phone-ip>
sftp -P 8022 <phone-ip>
```

## Coût et pièges
Gratuit. Android 8+, 64 bits pour Immich, Home Assistant, Jellyfin et llama.cpp ; compter 6 Go de RAM pour Immich ou un modèle local. L'adresse LAN est en HTTP. Chaleur et batterie à surveiller. Le README cite à la fois 1.3.0 et 2.0.1.

## Ce que ce n'est pas
Pas une plateforme de production : un téléphone est limité en RAM, en refroidissement et en stockage flash. L'IA locale reste cantonnée à de petits modèles.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer pour ton métier : c'est un projet de bricolage domestique, utile seulement si tu veux un homelab sur un vieux téléphone.

