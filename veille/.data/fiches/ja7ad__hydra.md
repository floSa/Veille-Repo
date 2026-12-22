---
schema: 1
depot: ja7ad/hydra
source_readme_sha: 7250ab5d38989642
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# ja7ad/hydra

> **Gestionnaire de téléchargement** multi-sources en Rust, en ligne de commande et avec interface graphique.

## Le problème
Un téléchargement sur une seule connexion reste lent et se bloque sur un serveur paresseux.
Les gros fichiers demandent reprise et vérification d'intégrité.

## Ce que ça fait vraiment
Il découpe les fichiers en intervalles répartis sur plusieurs connexions et miroirs, et réaffecte le travail des sources lentes.
La CLI accepte les options de wget et curl, et gère HTTP, FTP, SOCKS et CONNECT.
Des plugins Wasm ou natifs ajoutent des sources (YouTube, torrent), et des extensions de navigateur lui transmettent les téléchargements.

## Comment c'est branché
```mermaid
flowchart TD
  cli["hydra-cli/src/main.rs"] --> sched["hydra-core/src/sched.rs"]
  gui["hydra-gui/src/main.rs"] --> sched
  sched --> transfer["hydra-net/src/transfer.rs"]
  ext["extensions/chrome/background.js"] --> host["hydra-host/src/main.rs"]
  host --> gui
  cli --> mgr["hydra-plugin/src/manager.rs"]
  mgr --> yt["hydra-youtube/src/lib.rs"]
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/ja7ad/hydra/main/install.sh | bash -s -- --cli
brew install ja7ad/tap/hydra
hydra https://example.com/archive.tar.gz
```

## Coût et pièges
Les plugins natifs s'exécutent hors bac à sable avec les droits de Hydra. Sur Ubuntu, `apt install hydra` installe un autre logiciel : le paquet est `hydra-download-manager`.
Application macOS non notariée. Projet créé en août 2026, donc jeune.

## Ce que ce n'est pas
Les mesures de vitesse sont celles de l'auteur, sur sa propre machine.
La version CLI statique musl ne charge pas les plugins natifs.

## Alternatives
Aucun dépôt alternatif nommé dans le README hormis aria2c, wget et curl cités en comparaison.

## Pour toi
À essayer pour récupérer de gros jeux de données avec somme de contrôle, mais attendre qu'il mûrisse avant de l'automatiser.

