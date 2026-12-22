---
schema: 1
depot: yichya/openwrt-xray
source_readme_sha: f5bfdf4cc7208eda
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# yichya/openwrt-xray

> **Paquet OpenWrt** du binaire Xray seul, pour qui configure son proxy sur routeur.

## Le problème
Obtenir un binaire Xray compilé pour l'architecture de son routeur, sans surcouche.

## Ce que ça fait vraiment
Fournit le binaire pour plusieurs plateformes, sans cgo ni script d'initialisation.
`update.sh` met à jour la version dans le Makefile, qui construit ensuite le paquet.
Les données géographiques et l'interface LuCI viennent d'autres paquets.

## Comment c'est branché
```mermaid
flowchart TD
  A["update.sh"] --> B["Makefile"]
  C["README.md"] --> B
  B --> D["Binaire Xray par plateforme"]
  D --> E["Paquet opkg"]
```

## Essayer
```bash
opkg install xray-geodata
```
Aucune autre commande documentée.

## Coût et pièges
Gratuit. Sans script de démarrage, le service est à configurer soi-même.
Aucune licence déclarée sur le paquet.

## Ce que ce n'est pas
Ce n'est pas un proxy clé en main : ni service, ni interface, ni configuration.
L'interface LuCI est dans un dépôt distinct.

## Alternatives
- yichya/luci-app-xray : ajoute l'interface LuCI.
- yichya/openwrt-xray-geodata-cut : données géographiques réduites.

## Pour toi
Hors sujet pour la data et l'IA, c'est de l'administration réseau domestique ; à ignorer.

