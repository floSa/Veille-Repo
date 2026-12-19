---
schema: 1
depot: matthart1983/netwatch
source_readme_sha: 6457475238017836
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# matthart1983/netwatch

> Terminal de diagnostic réseau : connexions par processus, latence par saut, paquets décodés, pour admins et développeurs.

## Le problème
Savoir quel processus parle à quelle machine, et pourquoi le réseau rame, oblige à jongler entre ss, traceroute, tcpdump et Wireshark.

## Ce que ça fait vraiment
Un binaire unique sans configuration. Dix onglets : tableau de bord, connexions avec processus, interfaces, paquets décodés avec déchiffrement TLS par SSLKEYLOGFILE, topologie, chronologie, processus, diagnostic classé par causes, sortie du trafic. Un mode démon expose des métriques Prometheus sur 127.0.0.1:9464.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Collecteurs] --> B[Interface terminal]
  A --> C[Mode daemon]
  C --> D[Métriques Prometheus]
  A --> E[Diagnose 30 règles]
  E --> F[report.md]
```

## Essayer
```bash
brew install netwatch
cargo install netwatch-tui
netwatch --demo
netwatch doctor
netwatch diagnose run --budget 30s
```

## Coût et pièges
Gratuit. La capture de paquets exige des droits élevés (capacités Linux ou root, Npcap sous Windows) ; le sandbox en root est limité. Rust nécessaire seulement pour compiler. Le mode distant et AI Insights sont expérimentaux.

## Ce que ce n'est pas
Pas un système de supervision centralisé : c'est un outil par machine. L'export vers un backend distant a un format instable.

## Alternatives
Aucune alternative citée dans le README (syswatch, diskwatch, kernwatch et essh sont des outils voisins du même auteur).

## Pour toi
À surveiller : utile pour déboguer un nœud d'entraînement ou un pod qui parle trop, et l'export Prometheus s'intègre à du MLOps, mais l'outil est maintenu par une seule personne et date de février 2026.

