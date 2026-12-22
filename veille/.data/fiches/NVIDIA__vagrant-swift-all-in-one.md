---
schema: 1
depot: NVIDIA/vagrant-swift-all-in-one
source_readme_sha: 5b45f7ae28198fbd
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# NVIDIA/vagrant-swift-all-in-one

> **Outillage Vagrant** qui monte une VM OpenStack Swift complète, pour ses développeurs.

## Le problème
Installer un Swift complet à la main pour développer et tester est long et difficile à reproduire.

## Ce que ça fait vraiment
Le Vagrantfile lance des recettes Cinc qui installent le code, construisent les rings et génèrent les configurations. Des scripts (`rebuildswift`, `resetswift`, `vtox`) réappliquent, nettoient ou testent. Un exporteur statsd vers Prometheus est optionnel.

## Comment c'est branché
```mermaid
flowchart TD
  LOC["localrc-template"] --> VF["Vagrantfile"]
  VF --> DEF["recipes/default.rb"]
  DEF --> SRC["source.rb"]
  DEF --> RINGS["rings.rb"]
  DEF --> CONF["configs.rb"]
  RB["bin/rebuildswift"] --> RINGS
```

## Essayer
```bash
cp localrc-template localrc
source localrc
vagrant up
vagrant ssh
rebuildswift
```

## Coût et pièges
Gratuit, mais il faut Vagrant et un fournisseur de virtualisation (VirtualBox, libvirt, VMware ou Parallels) selon l'OS et l'architecture.

## Ce que ce n'est pas
Ce n'est pas un déploiement de production : c'est un environnement de développement sur une seule machine.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu développes sur Swift : pour un besoin de stockage objet en projet data, cet environnement de contribution est hors sujet.

