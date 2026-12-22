---
schema: 1
depot: CluvexStudio/ZedSecure
source_readme_sha: 14e541c211fd4841
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# CluvexStudio/ZedSecure

> **Un client VPN et proxy multi-moteurs pour réseaux filtrés, sur mobile et bureau.**

## Le problème
Quand un protocole est bloqué, il faut changer d'application et de configuration.

## Ce que ça fait vraiment
Embarque Xray, sing-box, Psiphon, Tor, tunnels DNS, OpenConnect et SSH.
Importe liens, abonnements et fichiers `.ovpn`.
Teste les serveurs, bascule seul et permet de chaîner les moteurs.
Tous les moteurs sur Android ; le bureau en a moins.

## Comment c'est branché
```mermaid
flowchart TD
  C["tools/cores.txt"] --> G["tools/get-cores.sh"]
  G --> A["app/src Android"]
  G --> D["desktop/src"]
  A --> S["shared/src"]
  D --> S
  B["build.gradle.kts"] --> A
```

## Essayer
```bash
./tools/get-cores.sh android     # or linux, linux-arm64, windows, windows-arm64, macos-arm64, macos-x86_64
./gradlew :app:assembleRelease
./gradlew :desktop:packageDeb
```

## Coût et pièges
Gratuit ; hors Psiphon et Tor, il faut ses propres serveurs.
L'application macOS n'est pas notarisée. Projet récent, créé en septembre 2026.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de VPN.
Le contournement de filtrage peut être illégal ou interdit par la politique réseau de ton employeur.

## Alternatives
Aucune nommée comme concurrent dans le README ; SlipNet y est cité comme source d'idées.

## Pour toi
À ignorer au travail, car embarquer des moteurs de contournement sur un poste professionnel pose un problème de conformité.

