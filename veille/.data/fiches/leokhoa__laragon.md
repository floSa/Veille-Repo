---
schema: 1
depot: leokhoa/laragon
source_readme_sha: 41c73fc16183b426
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# leokhoa/laragon

> **Environnement de développement** portable sous Windows pour PHP, Node.js et Python.

## Le problème
Installer et configurer Apache, Nginx et les bases sur Windows à la main prend du temps et salit le système.

## Ce que ça fait vraiment
`laragon.exe` orchestre les services listés dans un Procfile, sans services Windows.
Génère les configurations Nginx et Apache depuis des modèles et sert les projets avec des URL en `.test`.
Versions de langages et de bases ajoutées en décompressant dans le dossier `bin`.

## Comment c'est branché
```mermaid
flowchart TD
  exe["laragon.exe"] --> proc["usr/Procfile"]
  exe --> ini["usr/laragon.ini"]
  exe --> tpl["bin/laragon/tpl"]
  tpl --> nginx["etc/nginx"]
  tpl --> apache["etc/apache2"]
  tpl --> sites["usr/sites.conf"]
```

## Essayer
Aucune commande documentée : le README indique de télécharger la dernière version et de suivre l'installateur.

## Coût et pièges
Depuis la version 7.x, une licence est requise. Windows seulement.

## Ce que ce n'est pas
Ce n'est pas un projet libre : le dépôt n'affiche aucune licence.
Ce n'est pas non plus un substitut à des conteneurs pour reproduire une production Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil web payant sous Windows, alors que Docker couvre mieux la reproductibilité d'un projet data.

