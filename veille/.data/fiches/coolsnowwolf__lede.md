---
schema: 1
depot: coolsnowwolf/lede
source_readme_sha: 2e2f1f6353e3eb4f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# coolsnowwolf/lede

> **Sources** de firmware pour routeurs, dérivées d'OpenWrt, avec paquets supplémentaires.

## Le problème
Construire un firmware de routeur avec des paquets et des puces précis demande un arbre de sources préparé.

## Ce que ça fait vraiment
Le Makefile pilote feeds, configuration, outils, chaîne de compilation, noyau et paquets.
Ajoute des paquets dans `package/lean` et la prise en charge d'architectures chinoises (loongarch64, Phytium).
Les images sortent dans `bin/targets`.
Le README décrit Linux, WSL et macOS et contient de la publicité matérielle.

## Comment c'est branché
```mermaid
flowchart TD
  M["Makefile"] --> C["config"]
  F["feeds.conf.default"] --> P["package"]
  M --> T["tools"]
  T --> TC["toolchain"]
  TC --> TG["target/linux"]
  TG --> P
```

## Essayer
```bash
git clone https://github.com/coolsnowwolf/lede
cd lede
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make download -j8
make V=s -j1
```

## Coût et pièges
Gratuit. Compilation longue avec de nombreuses dépendances ; ne pas compiler en root.
Mot de passe par défaut `password` à changer. Licence à vérifier.

## Ce que ce n'est pas
Pas une image prête à flasher.
Pas le dépôt officiel d'OpenWrt ; la documentation est surtout en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Domaine réseau embarqué sans lien avec la data : à ignorer sauf projet de routeur personnel.

