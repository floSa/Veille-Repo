---
schema: 1
depot: eamonxg/luci-theme-aurora
source_readme_sha: 76618635361a9bf4
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# eamonxg/luci-theme-aurora

> **Thème moderne** pour LuCI, l'interface d'administration des routeurs OpenWrt.

## Le problème
L'interface LuCI d'origine est datée et peu pratique sur mobile.

## Ce que ça fait vraiment
Offre un affichage adaptatif, les modes clair et sombre, une palette de commandes et une installation en PWA.
Change de page sans rechargement complet sur les navigateurs compatibles, environ 67 % plus vite en médiane selon les mesures de l'auteur.
Un paquet compagnon règle couleurs et navigation.

## Comment c'est branché
```mermaid
flowchart TD
  CSS["main.css"] --> VC["vite.config.ts"]
  VC --> OUT["luci-static/aurora"]
  MJS["menu-aurora.js"] --> RT["router-aurora.js"]
  OUT --> HD["header.ut"]
  RT --> HD
  MK["Makefile"] --> UCI["uci-defaults"]
```

## Essayer
```sh
wget -qO- https://openwrt.eamonxg.fun/install.sh | sh
```

## Coût et pièges
OpenWrt 23.05.0 minimum. Le script distant s'exécute sur le routeur et ajoute un flux tiers. La voie `apk` utilise `--allow-untrusted`.

## Ce que ce n'est pas
Pas un firmware ni une fonction réseau : seulement l'apparence. Les vieux navigateurs ne sont pas pris en charge.

## Alternatives
- luci-theme-footstrap : source d'inspiration de la navigation sans rechargement.

## Pour toi
Ignorer : confort pour routeur personnel, sans lien avec la data.

