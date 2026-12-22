---
schema: 1
depot: openSUSE/obs-build
source_readme_sha: 48e70b0baccbcff5
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# openSUSE/obs-build

> **Outil de construction** de paquets Linux et d'images, de façon isolée et reproductible.

## Le problème
Construire des paquets sur sa machine dépend de ce qui y est installé.
Le résultat n'est pas reproductible.

## Ce que ça fait vraiment
Prépare un système propre à partir d'une configuration, puis construit dans un environnement isolé.
Produit rpm, deb, paquets Arch, images kiwi, conteneurs, AppImage, Flatpak.
Fonctionne seul ou dans Open Build Service.

## Comment c'est branché
```mermaid
flowchart TD
  PB["pbuild"] --> B["build"]
  B --> INIT["init_buildsystem"]
  CONF["configs/tumbleweed.conf"] --> INIT
  B --> REC["build-recipe"]
  B --> PKG["build-pkg"]
  B --> VM["build-vm"]
  VM --> KVM["build-vm-kvm"]
```

## Essayer
Aucune commande documentée ; `--help` liste les options.

## Coût et pièges
`chroot` et LXC ne sont pas sûrs ; la reproductibilité complète demande KVM ou Xen.
GPL-2.0.

## Ce que ce n'est pas
Pas un gestionnaire de paquets ni un service de CI.
Pas un outil pour paquets Python seuls.

## Alternatives
- mock : construction de `rpm` à partir de fichiers spec, aussi utilisable comme moteur.

## Pour toi
Surveiller : utile si tu dois livrer des paquets système multi-distributions, rarement nécessaire quand un conteneur suffit.

