---
schema: 1
depot: pfsense/pfsense
source_readme_sha: dfe0ba2f78cb77a8
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# pfsense/pfsense

> **Distribution pare-feu** basée sur FreeBSD, administrée par interface web, pour réseaux d'entreprise ou maison.

## Le problème
Les pare-feu commerciaux coûtent cher et limitent les fonctions ; configurer des règles à la main sous Unix est ardu.

## Ce que ça fait vraiment
Noyau personnalisé et paquets tiers, avec une interface web pour configurer tous les composants sans éditer les règles. Le code contient l'interface PHP, les fichiers de configuration et les scripts de construction d'images.

## Comment c'est branché
```mermaid
flowchart TD
  build["build.sh"] --> common["tools/builder_common.sh"]
  build --> defs["tools/builder_defaults.sh"]
  common --> etc["src/etc"]
  common --> usr["src/usr"]
  common --> tpl["tools/templates"]
  test["tests/ConfigLibTest.php"] --> usr
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Logiciel gratuit ; Netgate vend du matériel préinstallé et du support. Une courbe d'apprentissage existe pour qui ne connaît pas les pare-feu professionnels.

## Ce que ce n'est pas
Pas un paquet à installer sur un Linux existant : c'est un système complet. Le dépôt sert surtout à construire et contribuer.

## Alternatives
Aucune nommée comme substitut dans le README, qui cite m0n0wall (abandonné) comme ancêtre.

## Pour toi
À ignorer côté data et IA ; à noter seulement si tu montes un homelab et veux isoler tes serveurs de calcul.

