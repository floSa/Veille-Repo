---
schema: 1
depot: openmediavault/openmediavault
source_readme_sha: 49c14cfcf50e33e7
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# openmediavault/openmediavault

> **Un système NAS basé sur Debian**, pour la maison ou les petits bureaux.

## Le problème
Monter un serveur de fichiers à la main demande de configurer SMB, FTP, rsync et les droits un par un.

## Ce que ça fait vraiment
Transforme une Debian en NAS avec SSH, (S)FTP, SMB/CIFS, rsync et d'autres services.
S'étend par plugins, chacun un paquet Debian (FTP, antivirus, Podman, K8s).
Des environnements isolés (pbuilder, vagrant) servent à construire les paquets.

## Comment c'est branché
```mermaid
flowchart TD
  inst["install.sh"] --> core["deb/openmediavault"]
  mk["deb/Makefile"] --> core
  mk --> ftp["deb/openmediavault-ftp"]
  mk --> pod["deb/openmediavault-podman"]
  mk --> k8s["deb/openmediavault-k8s"]
  pb["pbuilder/build.sh"] --> mk
```

## Essayer
```bash
wget -O - https://get.openmediavault.io | sh -
```

## Coût et pièges
Gratuit ; la commande s'exécute en root sur une Debian et le NAS prend le contrôle exclusif de la configuration.
Pas de conteneur ni d'interface graphique de bureau en parallèle.

## Ce que ce n'est pas
Ce n'est pas une application à ajouter à un serveur existant déjà configuré.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu veux héberger tes jeux de données chez toi sur une machine dédiée.

