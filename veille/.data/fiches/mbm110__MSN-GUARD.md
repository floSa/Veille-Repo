---
schema: 1
depot: mbm110/MSN-GUARD
source_readme_sha: 45f24245fd9c7c0c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# mbm110/MSN-GUARD

> **Tunnel VPN Android** à sept transports pour réseaux filtrés et difficiles.

## Le problème
Sur un réseau restreint, une seule méthode de connexion finit par tomber.

## Ce que ça fait vraiment
L'application possède le VPN et le TUN Android et propose WireGuard, MASQUE, WoW, Psiphon, Tor, Foxy et SHARD, avec choix du MTU, vérification du passage réel des données, repli, profils et split tunneling. Cœur en Rust.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src - VpnService"] --> CORE["core - noyau Rust"]
  APP --> LIBS["psiphon.aar"]
  APP --> REM["remote/policy.json"]
  CORE --> Q["core/quiche"]
  CORE --> A["core/aether"]
  APP --> ANY["anytls"]
```

## Essayer
Aucune commande documentée : APK des releases ; la construction passe par GitHub Actions.

## Coût et pièges
Gratuit, Android 8 minimum. Certaines méthodes demandent un compte ou dépendent de relais et de listes distantes. Dons en cryptomonnaies sollicités.

## Ce que ce n'est pas
Ce n'est pas un guide de contournement ni un service audité. Projet d'août 2026, paramètres de connexion volontairement non publiés.

## Alternatives
Aucune citée comme concurrente dans le README.

## Pour toi
À ignorer : outil de confidentialité jeune et non audité, sans utilité pour un projet data.

