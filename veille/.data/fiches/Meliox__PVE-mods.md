---
schema: 1
depot: Meliox/PVE-mods
source_readme_sha: d769b3e2654b85b7
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Meliox/PVE-mods

> **Modifications de l'interface** web Proxmox VE, pour propriétaires de serveurs, surtout domestiques.

## Le problème
L'interface Proxmox n'affiche pas les températures, ventilateurs ou onduleurs, et rappelle l'absence d'abonnement.

## Ce que ça fait vraiment
Un paquet Debian applique des correctifs à l'interface : lecture des capteurs CPU, disques, GPU et onduleur dans le résumé du nœud, et suppression de l'écran d'abonnement. Un assistant choisit les modules ; les correctifs sont annulés avant mise à jour.

## Comment c'est branché
```mermaid
flowchart TD
  A["install.sh"] --> B["pve-mods.postinst"]
  B --> C["pve-mods-configure"]
  C --> D["apply-patches.sh"]
  D --> E["node_info"]
  D --> F["nag_screen"]
  E --> G["pvemanagerlib.js"]
  H["revert-patches.sh"] --> G
```

## Essayer
```bash
curl -sL https://raw.githubusercontent.com/Meliox/PVE-mods/refs/heads/main/install.sh | bash
pve-mods-configure
apt-get remove pve-mods
```

## Coût et pièges
PVE 9.0 ou plus, exécution en `root` d'un script tiré d'internet : lis-le avant. Une mise à jour Proxmox peut écraser les fichiers, et un proxy inverse peut servir l'ancien cache. La version 2 est en bêta.

## Ce que ce n'est pas
Pas une extension officielle ni un système de supervision avec historique. Le multinœud n'est pas testé.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : confort pour un serveur maison, au prix de patchs sur des fichiers système.

