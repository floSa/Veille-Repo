---
schema: 1
depot: Rhizomatica/mercury
source_readme_sha: 7d51b8fc1c8ef032
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# Rhizomatica/mercury

> **Modem logiciel HF qui transporte fichiers et messages par radio sans réseau.**

## Le problème
Sans internet, téléphonie ni réseau électrique fiable, échanger des données à longue distance reste difficile avec une radio seule.

## Ce que ça fait vraiment
Transforme une radio SSB en lien de données : forme d'onde, correction d'erreurs, retransmissions et commande d'émission. L'application voit une connexion TCP, avec une interface compatible VARA. La vitesse s'adapte à la qualité du canal ; un mode diffusion existe.

## Comment c'est branché
```mermaid
flowchart TD
  AU["audioio/audioio.c"] --> MD["modem/freedv"]
  MD --> FR["modem/framer.c"]
  FR --> AR["datalink_arq/arq.c"]
  FR --> BC["datalink_broadcast/bcast_carousel.c"]
  AR --> TCP["data_interfaces/tcp_interfaces.c"]
  BC --> TCP
  TCP --> WS["gui_interface/websocket"]
  WS --> UI["gui_interface/fyne-ui"]
```

## Essayer
```bash
git clone https://github.com/Rhizomatica/mercury.git
cd mercury
make
sudo make install
```

## Coût et pièges
Il faut une radio et une interface audio. Les versions 1.9.20 et suivantes ne se connectent pas à la 1.9.19 ni aux antérieures. L'interface graphique demande Go.

## Ce que ce n'est pas
Ce n'est pas un client de messagerie : il faut un logiciel au-dessus. Les versions iOS et Android sont des préversions ; les builds Apple arm64 n'ont pas été testés par les auteurs avec une radio sur matériel réel.

## Alternatives
Aucune comparaison dans le README.

## Pour toi
À ignorer : domaine radio d'urgence très spécialisé, loin d'un profil data ou IA, même si le projet est sérieux.

