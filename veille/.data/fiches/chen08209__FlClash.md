---
schema: 1
depot: chen08209/FlClash
source_readme_sha: 0618d270d6fd02ab
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# chen08209/FlClash

> **Un client proxy multiplateforme fondé sur mihomo (Clash.Meta), pour ordinateur et Android.**

## Le problème
Configurer un cœur proxy à la main demande d'éditer des fichiers de règles.
Suivre connexions et requêtes DNS sans interface est pénible.

## Ce que ça fait vraiment
Il importe des profils depuis un lien d'abonnement ou un fichier, avec éditeur, scripts et règles personnalisées.
Il offre proxy système, mode TUN, tests de latence et vues en direct des connexions, requêtes et journaux.
La sauvegarde passe par WebDAV ou un fichier local, et Android accepte des actions d'automatisation.

## Comment c'est branché
```mermaid
flowchart TD
  UI["lib/ (Flutter)"] --> FFI["clash_ffi.dart"]
  FFI --> BR["core/dart-bridge"]
  BR --> GO["core/ (Go)"]
  UI --> PROXY["plugins/proxy"]
  UI --> HELP["services/helper (Rust)"]
  UI --> DAV["WebDAV"]
```

## Essayer
```bash
brew tap chen08209/tap
brew install --cask flclash
```

## Coût et pièges
Gratuit, mais il faut fournir son propre serveur ou abonnement proxy.
Compiler demande Flutter, Go et Rust, plus les outils de chaque plateforme.

## Ce que ce n'est pas
Ce n'est pas un VPN clé en main : aucun serveur n'est fourni.
L'usage d'un proxy peut être encadré par la loi ou par la politique de votre réseau.

## Alternatives
Aucun client alternatif nommé dans le README.

## Pour toi
À ignorer : outil réseau personnel, sans lien avec la data ou le MLOps, et à éviter sur un poste professionnel sans accord.

