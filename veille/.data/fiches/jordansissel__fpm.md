---
schema: 1
depot: jordansissel/fpm
source_readme_sha: 8eda2727b68394f6
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# jordansissel/fpm

> **Fabrique de paquets** deb, rpm et autres, sans apprendre chaque format natif.

## Le problème
Créer un paquet pour Debian et pour RHEL impose deux systèmes, deux politiques et deux jeux d'outils.

## Ce que ça fait vraiment
Il lit une source (dossier, gem, module Python, npm, tar, paquet existant) et écrit une cible.
Les cibles vont de deb et rpm à FreeBSD, pacman, Solaris, tar et `.pkg` macOS.
Il permet de retoucher un paquet : fichiers, métadonnées, dépendances, scripts de maintenance.
Les modèles ERB servent à écrire les fichiers de contrôle.

## Comment c'est branché
```mermaid
flowchart TD
  bin["bin/fpm"] --> cmd["lib/fpm/command.rb"]
  cmd --> pkg["lib/fpm/package.rb"]
  dir["package/dir.rb"] --> pkg
  py["package/python.rb"] --> pkg
  pkg --> deb["package/deb.rb"]
  pkg --> rpm["package/rpm.rb"]
  deb --> tpl["templates/*.erb"]
```

## Essayer
Aucune commande dans le README : il renvoie au guide d'installation et à la documentation sur fpm.readthedocs.io.

## Coût et pièges
Gratuit. C'est un outil Ruby distribué en gem : il faut Ruby sur la machine de construction.
La licence n'est pas reconnue par GitHub, et 786 issues sont ouvertes.

## Ce que ce n'est pas
Pas un dépôt de paquets ni un outil de déploiement.
Les paquets produits ne suivent pas forcément les règles d'empaquetage officielles des distributions.

## Alternatives
Aucune citée dans le README.

## Pour toi
À garder en tête : utile pour livrer un agent ou un outil interne en deb ou rpm sur des serveurs sans conteneur ; sinon Docker ou un wheel suffisent.

