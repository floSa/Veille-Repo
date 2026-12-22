---
schema: 1
depot: istoreos/istoreos
source_readme_sha: 287b552e6f93e6c6
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# istoreos/istoreos

> **Système routeur et NAS d'entrée de gamme dérivé d'OpenWrt, pour matériel embarqué.**

## Le problème
Les micrologiciels de constructeur limitent les paquets, et OpenWrt brut reste rude à transformer en petit NAS.

## Ce que ça fait vraiment
Fork d'OpenWrt adapté à plusieurs plateformes après des itérations sur ARS2. Le système de construction compile la chaîne croisée, les paquets et les cibles Linux pour produire des images, avec paquets gérés par `opkg` et interface LuCI.

## Comment c'est branché
```mermaid
flowchart TD
  mk["Makefile"] --> cfg["Config.in"]
  cfg --> tools["tools"]
  tools --> tc["toolchain"]
  tc --> pkg["package"]
  tc --> tgt["target/linux"]
  pkg --> img["target/imagebuilder"]
  tgt --> img
```

## Essayer
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Coût et pièges
Système Linux, BSD ou macOS sensible à la casse et nombreux outils de compilation. Matériel à fournir. Licence à vérifier ; le README est surtout celui d'OpenWrt.

## Ce que ce n'est pas
Pas un logiciel à installer sur un poste, et peu documenté dans ce dépôt au-delà d'OpenWrt. 773 issues ouvertes.

## Alternatives
- OpenWrt : la base d'origine, mieux documentée.

## Pour toi
À ignorer : c'est de l'infrastructure domestique, sans rapport avec le déploiement de modèles.

