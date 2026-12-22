---
schema: 1
depot: void-linux/void-packages
source_readme_sha: bb1cfdcd5251f3c5
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# void-linux/void-packages

> Recettes et script de compilation des paquets de la distribution Void Linux.

## Le problème
Construire des paquets à la main salit le système hôte et se reproduit mal.
Il faut des recettes et un environnement isolé.

## Ce que ça fait vraiment
Le script `xbps-src` télécharge les sources, les compile dans un chroot et produit des paquets XBPS.
Chaque paquet a son `template` sous `srcpkgs/` ; styles de build et hooks communs évitent la répétition.
Gère la compilation croisée, musl, distcc et la signature de dépôts locaux.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["etc/defaults.conf"] --> XS["xbps-src"]
  XS --> PKG["srcpkgs"]
  PKG --> BS["common/build-style"]
  XS --> HK["common/hooks"]
  XS --> CP["common/cross-profiles"]
```

## Essayer
```bash
git clone https://github.com/void-linux/void-packages.git
cd void-packages
./xbps-src binary-bootstrap
./xbps-src pkg <package_name>
```

## Coût et pièges
Gratuit. Il faut xbps et des espaces de noms Linux ; la compilation en root est refusée.
La méthode de chroot `ethereal` détruit le système hôte : réservée aux conteneurs jetables.

## Ce que ce n'est pas
Pas la distribution elle-même ni un dépôt de binaires.
Utilisable sur une autre distribution, mais les paquets visent Void.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf si tu utilises Void Linux : empaquetage système, loin des besoins MLOps courants.

