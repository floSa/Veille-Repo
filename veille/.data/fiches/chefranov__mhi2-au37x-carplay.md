---
schema: 1
depot: chefranov/mhi2-au37x-carplay
source_readme_sha: b50365acbd1b1a9d
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# chefranov/mhi2-au37x-carplay

> **Correctifs CarPlay** pour autoradios Audi MHI2, affichant carte et guidage au combiné numérique.

## Le problème
Sur ces Audi, CarPlay ne s'affiche pas sur le Virtual Cockpit.

## Ce que ça fait vraiment
Ajoute carte, guidage, pochette, onglet téléphone, pavé tactile et capteurs de stationnement.
Installe des binaires préconstruits par carte SD ou câble réseau.
Vérifie la version du firmware avant toute modification.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["command.sh"] --> IN["install.sh"]
  IN --> RG["rgd_hook.jar"]
  IN --> LC["libcarplay_hook.so"]
  IN --> AR["altscreen_render"]
  IN --> MR["maneuver_render"]
  AR --> SH["shaders"]
  UN["uninstall.sh"] --> IN
```

## Essayer
```sh
ssh root@172.16.250.248 'mount -uw /mnt/app; mkdir -p /mnt/app/root/carplay'
scp -O -r mod/carplay/* root@172.16.250.248:/mnt/app/root/carplay/
ssh root@172.16.250.248 'sh /mnt/app/root/carplay/install.sh'
```

## Coût et pièges
À vos risques ; testé sur un seul firmware AU37x et confirmé sur un Q2. Un autre train peut noircir l'écran.
La carte au combiné demande un iPhone par câble dans la plupart des cas.

## Ce que ce n'est pas
Pas un produit Audi.
Pas compatible avec un autre mod CarPlay installé.

## Alternatives
- luka-dev/mib2q-carplay-rgi : le projet dont les patchs sont portés ici.

## Pour toi
Ignorer : modification de véhicule avec binaires opaques, sans lien avec ton métier.

