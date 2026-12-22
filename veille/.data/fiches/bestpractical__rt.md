---
schema: 1
depot: bestpractical/rt
source_readme_sha: 23dd4009c0dd4bb6
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# bestpractical/rt

> **Système de tickets** en Perl pour les organisations qui suivent demandes, tâches et responsables.

## Le problème
Sans outil de suivi, on ne sait plus qui traite quoi ni ce qui est terminé.
Les demandes reçues par e-mail se perdent.

## Ce que ça fait vraiment
Il suit des tickets par files, avec droits d'accès, automatisations et passerelle e-mail.
Une interface web en Mason et des scripts d'administration complètent le noyau Perl.
Il s'appuie sur MySQL, MariaDB, Postgres ou Oracle, SQLite servant aux tests.

## Comment c'est branché
```mermaid
flowchart TD
  ETC["etc/RT_Config.pm.in"] --> RT["lib/RT.pm"]
  RT --> LIB["lib/RT"]
  LIB --> HTML["share/html"]
  MAIL["bin/rt-mailgate"] --> LIB
  SBIN["sbin/"] --> LIB
  TAPI["t/api"] --> LIB
```

## Essayer
```bash
./configure
make testdeps
make fixdeps
make install
/opt/rt6/sbin/rt-server
```

## Coût et pièges
Gratuit, support et hébergement payants chez Best Practical. Il faut Perl 5.26.3, une base SQL, un serveur web et des tâches cron. Changer le compte `root` / `password`.

## Ce que ce n'est pas
Pas une installation en un clic : la mise en service est longue et la configuration des files est obligatoire.
Ce n'est pas un outil de suivi d'expériences ML.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller seulement si ton équipe doit auto-héberger un suivi de demandes, sinon l'exploitation d'une pile Perl est disproportionnée.

